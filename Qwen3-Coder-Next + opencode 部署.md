Qwen3-Coder-Next + opencode 部署
==============================

1 模型介绍
------

阿里前几天发布了Qwen3-Coder-Next https://huggingface.co/Qwen/Qwen3-Coder-Next 的模型，是一个编程方面的开源模型。看模型大小，正好可以在服务器上部署一下试试效果。

2 硬件要求
------

这是部署该模型最大的瓶颈。尽管推理只激活 3B 参数，但为了保证响应速度，所有的 80B 参数通常需要全部加载进显存中。

| **量化精度 (Quantization)**  | **显存占用** | **推荐总显存 (含 KV Cache)** | **建议硬件组合**                      |
| :--------------------------- | :----------- | :--------------------------- | :------------------------------------ |
| **BF16 / FP16** (无损)       | ~160 GB      | **>180 GB**                  | 4× A100/H100 (80GB)                   |
| **INT8** (轻微损耗)          | ~85 GB       | **>100 GB**                  | 2× A100 (80GB) 或 3× RTX 6000 Ada     |
| **INT4 (Q4_K_M)** (主流推荐) | ~46 GB       | **>60 GB**                   | 3× RTX 4090 (24GB) 或 1× A100 (80GB)  |
| **INT3** (追求极限)          | ~35 GB       | **>45 GB**                   | 2× RTX 4090 或 Mac Studio (64GB+ RAM) |

无损的模型仅加载模型参数就需要160GB左右，如果显存不够，可以根据上面的表格选择部署量化模型。

无损的模型仅加载模型参数就需要160GB左右，如果显存不够，可以根据上面的表格选择部署量化模型。

### 2.1 运行环境

这里使用了一台服务器测试安装， 配置如下：

服务器：Centos 8

显卡：4 \* RTX 6000 Ada 总共有192GB的显存

内存：512 GB

其他：Docker  + NVIDIA Container Toolkit

3 部署流程
------

### 3.1 安装vllm

为了简单， 这里使用 vllm 的 docker 容器作为运行环境，首先下载镜像到服务器中

`docker pull m.daocloud.io/docker.io/vllm/vllm-openai:v0.15.1   `

### 3.2 下载模型

这里使用huggingface下载模型，首先配置一下镜像站。

`export HF_ENDPOINT=https://hf-mirror.com   `

首次下载需要先下载 huggingface 。

`python3 -m pip install   huggingface_hub -i https://pypi.doubanio.com/simple   `

下载完成后，可以使用 hf 命令进行模型的下载。

`hf download Qwen/Qwen3-Coder-Next   `

文件模型下载到了当前用户的目录中 `~/.cache/huggingface/hub/`

### 3.3 启动

然后就可以使用vllm容器启动服务，**注意启动命令中的 端口号、并行度的设置**

`docker run --runtime nvidia --gpus all \       -v ~/.cache/huggingface:/root/.cache/huggingface \       --env "HF_ENDPOINT=https://hf-mirror.com" \       -p 8000:8000 \       --ipc=host \       m.daocloud.io/docker.io/vllm/vllm-openai:v0.15.1 \       --model Qwen/Qwen3-Coder-Next --port 8000 --tensor-parallel-size 4 --enable-auto-tool-choice --tool-call-parser qwen3_coder      `

可以看到vllm的启动日志，首先会加载模型到显卡中

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/th2mbhGqgT7BAG6r7y3yicndEpfvaSekicOI0GPKyRjwv35sAibyjnVU5UTSI8WBcAndu27IqOzJlOn9RoR5K4mocUJMaPd6GbVDIB7F36Vkiak/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/th2mbhGqgT6VdfUeQGIR5HgU07RK2S8Grcg4VWXOZYDw53FpEncK8tsxxOib8jTMhbGY0GvU0xHmN6bFhichVk0NeAuSia9uFnvvQNLqY8K1iag/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

直到出现 **Application startup complete.**  模型启动成功

![图片](https://mmbiz.qpic.cn/mmbiz_png/th2mbhGqgT5n9Qc75YoX1XniadNS9nsxOtZDiayY0SeCFu4P5R8jsQne0l51DffMTrJhYBzPMTwgia40Cm7CsLBuyKbFupf2Rn7XJ5FEG9UY50/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)

4 使用
----

部署完成后，vllm会暴露一个openai规范的api接口，供客户端连接使用。

### 4.1 使用 opencode 连接

在 opencode 中新增一个提供商

![图片](https://mmbiz.qpic.cn/mmbiz_png/th2mbhGqgT7UDs84psQYWL3hxKPVgxHB4RlEeu9aDABrPbzx1knicOyfV4mu12ic9DTKnRN9DJcuicQFqIRKDkJGTH216FjgNZjh9NFIpvU9ec/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

填写相关信息，确认IP和端口、模型名称正确，因为这里用的是openai的api，所以需要在端口后面添加/v1。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/th2mbhGqgT4m5eqlooiaVXsaIRVo42mk2ibSYYQxWDtEjnQO1GCFkaPEWoR0Hp9hpwJcjdwH7gXWW0jFlYdxAUe2GNG9YPZP45vCFnxw9od9g/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

### 4.2 使用python连接

部署完成后，你可以直接使用 `openai` 库进行调用：

~~~python
from openai import OpenAI

client = OpenAI(
    base_url="http://IP:8000/v1",
)

response = client.chat.completions.create(
    model="Qwen/Qwen3-Coder-Next",
    messages=[
        {"role": "system", "content": "你是一个高级代码专家。"},
        {"role": "user", "content": "请用 Rust 实现一个高性能的 LRU 缓存。"}
    ]
)

print(response.choices[0].message.content)
~~~

