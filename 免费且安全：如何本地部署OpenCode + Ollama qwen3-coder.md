首先，下载ollama和qwen3-coder:30b

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPPVwuMxicREssdvE6lwcvOKpEY5J4Craeqia2mueZv7Qfia1CoBCAngAkg/640?wx_fmt=png&from=appmsg#imgIndex=0)

然后，打开Open Code配置目录

```
C:\Users\Administrator\.config\opencode
```

新建配置文件

```
opencode.json
```

输入以下内容，让opencode识别ollama的qwen3-coder模型

```json

{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen3-coder:30b",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen3-coder:30b": {
          "name": "Qwen3 Coder 30B (Local)"
        }
      }
    }
  }
}
```

打开Opencode，输入/models，可以看到我们的本地模型

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPRkeY8BpiaxicbjbSXBTl5wrcqP8vJyrBQ8tODaxhNMTaoQQqB8GqwUlQ/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

测试一下

```
写一个todolist的cmd程序，包含todo，每个todo有等级1 2 3，有开始时间和结束时间，有状态 初始 结束 在做 等，todo可以选择并完成；你自己加一些必要功能。要好看
```

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPyzeOoXy35rp4gj8jqTHDo763zuwqicMCDFLgBHFt6h1x6IYxFOL3icrA/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)

效果还不错

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPKTUpxqGhH2VmdxNfI1chviaqVWR87EnDQzMx9KGV2OtXUKXJ76mkR3A/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

3分钟后

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPJ2OvJKyqvIO9uoNEUJwNKfcy2kDeIFBcNTmhrvubGvCNHo93Kdx4CA/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)

已完成

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPQADmeuVlIYf1j3w3B16QBfSvt1WLucZcibDBdm15rZibIZiaFic4ZxFZew/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)

测试一下，可以直接运行

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/WUj9iakF1e4oqj9cPMPH5NQDeOfN5sedPjibB7dxlwcojuSoqx8BIANEXX5Cap1XFzsial20wx1dvflHn5tOvwRTw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=6)

往期推荐：

[如何安装和使用OpenCode CLI进行Vibe未来编程（有免费额度）](https://mp.weixin.qq.com/s?__biz=MzI3NDQ0MDIwNg==&mid=2247487374&idx=1&sn=03d64553ed630d47f6755b8a91c3e803&scene=21#wechat_redirect)

[如何使用Codex CLI进行未来编程（附赠模拟源码）](https://mp.weixin.qq.com/s?__biz=MzI3NDQ0MDIwNg==&mid=2247487358&idx=1&sn=a2183e83f2d6f63c91962311d818a84e&scene=21#wechat_redirect)

[如何下载和使用地表最强Vibe Coding组合Antigravity+Claude Opus？](https://mp.weixin.qq.com/s?__biz=MzI3NDQ0MDIwNg==&mid=2247487347&idx=1&sn=4f36a84a58238abc96e8ce4453898cf7&scene=21#wechat_redirect)

本文转自 <https://mp.weixin.qq.com/s/mKt0xy9iZuLdouzXipLWgg>，如有侵权，请联系删除。