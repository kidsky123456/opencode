**OpenCode** 是一个**开源的 AI 编码 Agent（Agent）**，旨在帮助开发者在终端、IDE 或桌面环境中更高效地编写代码。**官网**：https://opencode.ai/

**核心定位**：

*   100% 开源的 AI 编码助手
    
*   模型无关（Provider-agnostic）
    
*   隐私优先的设计
    
*   终端优先的用户界面
    

![图片](https://mmbiz.qpic.cn/mmbiz_png/8Tq8wy9Hl1OkiaT8Px7003ard2yaekCbcuWQdKRW38XqicxYYrCLZbNdKiaWQKy3mK0LkFxiaBjjb5QzLreFlQ0ic3A/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=0)

同时它现在又推出了桌面应用-Beta版，让即便不是技术相关人员也可以快速上手使用。同时我们也可以看到包括MiniMax M2.1和GLM4.7在内的多个模型可以免费使用。

![图片](https://mmbiz.qpic.cn/mmbiz_png/8Tq8wy9Hl1OkiaT8Px7003ard2yaekCbciayfywHbj9c8x8macI3UicmCtKUe8dTEY9kxbPicRvcGAo6EMbTxLiaB4Q/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

#### 快速安装

```
curl-fsSL https://opencode.ai/install |bash
```

#### 包管理器

| 系统                       | 命令                                             |
| -------------------------- | ------------------------------------------------ |
| **npm/bun/pnpm/yarn**      | `npm install -g opencode-ai`                     |
| **Homebrew (macOS/Linux)** | `brew install anomalyco/tap/opencode`            |
| **Chocolatey (Windows)**   | `choco install opencode`                         |
| **Scoop (Windows)**        | `scoop install extras/opencode`                  |
| **Paru (Arch Linux)**      | `paru -S opencode-bin`                           |
| **Docker**                 | `docker run -it --rm ghcr.io/anomalyco/opencode` |



### 模型提供商选择

**选项 1：OpenCode Zen（推荐新手）**

*   官方精选和测试的模型
    
*   针对编码 Agent 优化
    
*   性能和质量有保障
    
*   访问：https://opencode.ai/auth
    

**选项 2：其他提供商**

*   Claude Pro / Max
    
*   ChatGPT Plus / Pro
    
*   任何支持 OpenAI API 的提供商
    
*   本地模型（Ollama、LM Studio 等）
    

#### 配置流程

```
# 启动 OpenCode 
```

技术架构

![图片](https://mmbiz.qpic.cn/mmbiz_png/8Tq8wy9Hl1OkiaT8Px7003ard2yaekCbc1CVg85A69vLlibDhJ0EoYOpZFbC5KM0pP204ywxPE3tHX7AdicSIL8eQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)

1.  **客户端/服务端分离**
    

*   服务端可在远程服务器运行
    
*   客户端可从任何地方连接（包括移动设备）
    
*   支持多客户端同时连接
    

3.  **LSP 自动加载**
    

*   自动检测项目类型
    
*   加载对应的 Language Server
    
*   为 LLM 提供准确的代码上下文
    

5.  **模型无关架构**
    

*   通过 Models.dev 集成 75+ LLM 提供商
    
*   可轻松切换不同模型
    
*   支持本地模型（隐私敏感场景）
    

两种模式

![图片](https://mmbiz.qpic.cn/mmbiz_png/8Tq8wy9Hl1OkiaT8Px7003ard2yaekCbcIX3c0uuj1eVeT7ZjJ0qP0dib8pF8ag4YeG4VvRQCpcF0GuW2J44WZ2g/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)

#### **Build Agent（构建模式）**

*   **权限：完全访问**
*   **功能：读写文件、执行命令、修改代码**
*   **用途：实际开发工作、功能实现**

#### **Plan Agent（规划模式）**

*   **权限：只读**
*   **功能：分析代码、探索项目、制定计划**
*   **特点：**

*   默认拒绝文件编辑
    
*   执行 bash 命令前询问权限
    
*   适合探索不熟悉的代码库
    

常用场景

### 场景 1：代码理解

```
# 提问示例
```

### 场景 2：功能开发

```
# 1. 切换到 Plan 模式（Tab 键）
```

### 场景 3：代码修改

```
# 直接修改"我们需要为 /settings 路由添加认证。请查看 @packages/functions/src/notes.ts 中如何处理，并在 @packages/functions/src/settings.ts 中实现相同逻辑。"
```

### 场景 4：撤销和重做

```
/undo  # 撤销更改
```

### 场景 5：会话分享

```
/share  # 生成可分享链接并复制到剪贴板
```

  

关注本公众号，获取更多AI最新技术与最佳实践案例！！！

本文转自 <https://mp.weixin.qq.com/s/ymRX5ByOut8Xa_zpql0uhw>，如有侵权，请联系删除。