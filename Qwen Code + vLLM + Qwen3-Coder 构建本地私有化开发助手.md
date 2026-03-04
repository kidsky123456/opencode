一、Qwen Code
-----------

`Qwen Code`  是一款类似于 `Claude Code`的`AI`编程助手，由阿里通义千问团队推出，一定程度上可以作为 `Claude Code`的平替工具，本文通过 `Qwen Code` + `vLLM` + `Qwen3-Coder-30B-A3B-Instruct` 构建纯内网下私服级开发辅助引擎，主要流程如下所示：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq4gdnpjtiawLGQpicVA8RmOES1zl7UfjL318A1CxztJ3e57nCwVCoib1vA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0 "null")

  

实验主要依赖的版本如下：

`torch==2.6.0   transformers==4.51.3   modelscope==1.23.1   vllm==0.8.4`

二、vLLM 部署 Qwen3-Coder-30B-A3B-Instruct
--------------------------------------

使用 `modelscope`  下载 `Qwen3-Coder-30B-A3B-Instruct` 模型到本地：

~~~sh
modelscope download --model="Qwen3-Coder-30B-A3B-Instruct" --local_dir Qwen3-Coder-30B-A3B-Instruct
~~~

然后使用 `vLLM` 读取模型启动`API`服务。

~~~sh
export CUDA_VISIBLE_DEVICES=0,1

vllm serve "Qwen3-Coder-30B-A3B-Instruct" \
  --host 0.0.0.0 \
  --port 8060 \
  --dtype bfloat16 \
  --tensor-parallel-size 2 \
  --cpu-offload-gb 0 \
  --gpu-memory-utilization 0.8 \
  --max-model-len 65536 \
  --api-key token-abc123 \
  --enable-prefix-caching \
  --enable-auto-tool-choice \
  --tool-call-parser hermes \
  --trust-remote-code
~~~

关键参数说明：

*   • `export CUDA_VISIBLE_DEVICES=0,1` ：指定所使用的`GPU`。
    
*   • `dtype`: 数据类型，其中 `bfloat16`，`16`位浮点数，适合 `NVIDIA A100` 等设备。
    
*   • `tensor-parallel-size`：`Tensor` 并行的数量，当多 `GPU` 分布式推理时使用，建议和`GPU`的数量一致。
    
*   • `cpu-offload-gb`：允许将部分模型权重或中间结果卸载到 `CPU` 的内存中，单位为 `GB`，模拟 `GPU` 内存扩展，如果部署的模型大于了显存大小可以设置该参数，但是推理速度会大大下降。
    
*   • `gpu-memory-utilization`：设置 `GPU` 内存利用率的上限。
    
*   • `max-model-len`：允许模型最大处理的`Token`数，该参数越大占用显存越大。
    
*   • `enable-prefix-caching`：启用前缀缓存减少重复计算。
    
*   • `enable-auto-tool-choice`：启用 function call 模式。
    
*   • `tool-call-parser hermes`：设置 function call 的解析器。
    

  ![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqia82N8x1X5FlXqDpyXicpl8IMoZqddT9FrP69yFMa5xFRj7obqoGvTrw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

显存占用情况：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqTaqNbdb6JAmmXnYOz04HLmyTLH0G5fiaiahgLPibvVg768jmDFRramaGQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)

如果启动显存不足，可适当调整 `gpu-memory-utilization` 和 `max-model-len` 参数，或通过 `cpu-offload-gb` 将部分模型权重卸载到内存中（速度会大大折扣）。

启动成功后，可通过 `/v1/models` 接口可查看模型列表：

`curl http://127.0.0.1:8060/v1/models -H "Authorization: Bearer token-abc123"`

  ![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqe1LSLJjaNDsPIHat6LoS8Pr5L953PEaVANBav1SnokuzHJ7HRusiaIQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

测试`API`交互：

~~~sh
curl http://127.0.0.1:8060/v1/chat/completions \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer token-abc123" \
    -d '{
        "model": "Qwen3-Coder-30B-A3B-Instruct",
        "messages": [
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "你是谁"}
        ]
    }'
~~~

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq81I5cPRz3SZu5gJv6nk4Hhk1tV9MQaRzzOl14MohBE3dtViaROdpHwg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

三、安装和配置 Qwen Code
-----------------

首先安装 Qwen Code  组件，这里采用 npm：

`npm install -g @qwen-code/qwen-code@latest`

安装好后，可以输入 `qwen`  进入窗口：

 ![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqXW8DNFlgAKJosxZkHSHBYNEoLe4c8Ly1rYD5OeiabCSCGTj4Zn2FicbQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=6)

配置上面部署的私有模型：

在项目目录下创建 `.env` 文件， 内容如下所示：

~~~sh
OPENAI_BASE_URL=http://127.0.0.1:8060/v1/
OPENAI_API_KEY=token-abc123
OPENAI_MODEL=Qwen3-Coder-30B-A3B-Instruct
~~~

然后在 `.env` 文件同级的目录下唤醒 `qwen`:

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqYJL9WzDc1DMlIrmwSqcsQDUibOmnsG2X314qYB9p9dqteoibhFBicjkicQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=7)

按 `i` 进入插入模式，然后输入 `/auth` 切换认证方式，选择 `OpenAI` ，确认信息后即配置成功：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqic0nPJ32MMJIhnuEOVIMiaUgrYSYiaM7MMhUpY93iaftKgWulCrUfCVibuQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=8)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq4J1kwOGic7oUFUeXQriaJF9IYA6afqvLGeIPap5sKkj3EKFiaf4vscqPw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=9)



 

四、 Vibe Coding 测试
-----------------

这里简单测试下 Vibe Coding  ，开发一个H5小游戏和一个前端页面。

### 4.1 测试 h5 小游戏开发

> 输入指令：**创建一个H5五子棋小游戏**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq6OwtfEWRyKBb5eNtMEg2icWNTDnyEiccz93tXkoKTVWc4j29WJgMOWDg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=10)

默认情况下，对文件的修改都要用户授权，这里可以先选择 `是，总是允许`：

  ![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqBUhM2qSATGTkNgTzjOPLkI2icKGAH2bic2Pl53Dk8KlzaIaGniasqQEoQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=11)



![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq9lNZ21KiaUXjcOWsOqibq6xDoTnqGicXK1ojspDVZhLIZxUH33gFKBQew/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=12)

最终运行使用效果：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqoibTLFsdynAwOYML7ujHxmcxg3LWdw2Cwk3vqiakW3cXvkHnvibPUunag/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=13)

### 4.2 测试 前端页面开发

> 输入指令：**实现一个科技感十足的数据分析洞察的前端展示页面，使用H5绘制，需要包含炫酷的图表和动画**

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaqjsZS9pTo8GKEHFcQteBdONzZwZp0F76w6zAujAbgyG2jsqU8J1s4Vg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=14)

最终运行使用效果：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/uD20nkQSPIKTkWS1cJkSSWf3ibMlHOZiaq3Seoj32cRtEYfeqVUS6XGp3h5iaZ0WHHe4FgP21UYcgHtzvWE2EnTmA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16)

本文转自 <https://mp.weixin.qq.com/s/ZuVYm5bM01qJ6yNDmHxT4Q>，如有侵权，请联系删除。