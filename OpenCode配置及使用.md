参考资料
----

*   官方网站
    
    [https://opencode.ai/zh](https://opencode.ai/zh)
    

安装方法
----

### Linux

1.  安装Node.js - 开源、跨平台的 JavaScript 运行时环境

```Bash
# Download and install nvm:curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash# in lieu of restarting the shell\. "$HOME/.nvm/nvm.sh"# Download and install Node.js:nvm install 24# Verify the Node.js version:node -v # Should print "v24.13.1".# Verify npm version:npm -v # Should print "11.8.0".
```

2.  命令行执行

```Bash
npm i -g opencode-ai
```

### Windows

> 如果通过本地Docker部署了OpenCode,则可以通过命令 opencode web --hostname "0.0.0.0" --port 30000 在容器内启动web服务端(注意容器需要放通端口),然后在主机上通过浏览器[http://localhost:30000/](http://localhost:30000/)来访问,不需要安装下面的桌面客户端,功能是完全一样的

*   安装桌面版
    
    [OpenCode | 下载](https://opencode.ai/zh/download)
    

基本配置
----

*   在OpenCode工作目录下创建文件opencode.json写入

```JSON
{  "$schema": "https://opencode.ai/config.json",  "provider": {    "myprovider": {      "npm": "@ai-sdk/openai-compatible",      "name": "volcengine",      "options": {        "baseURL": "https://ark.cn-beijing.volces.com/api/v3",        "apiKey": "个人api密钥"      },      "models": {        "模型接入端点名(在opencode中的命名,即显示的模型名称)": {          "name": "模型接入端点名(实际名称)"        }      }    }  }}
```

使用方式
----

### web

1.  在安装了opencode的环境中执行

```Markdown
opencode web --hostname "0.0.0.0" --port 访问端口
```

2.  在浏览器中访问http://安装了opencode的环境的ip:访问端口

*   opencode web启动时存在两个进程,这是正常现象
    
    ![](https://secure2.wostatic.cn/static/gq2cu7ckTHaZD7D2cAUu2s/image.png?auth_key=1772088436-22dGovs1VZAACu5N4CGf7T-0-36aeba571786e3707b7eb10431ff51e1)
    

```Markdown
启动命令：opencode web --hostname 0.0.0.0 --port 30000         │         ▼┌─────────────────────────────────────────────────────────┐│ 进程 1 (PID 89846) - Node.js 包装器                      ││ node /root/.nvm/.../bin/opencode                        ││ 作用：CLI 入口、参数解析、环境检查                        │└────────────────────┬────────────────────────────────────┘                     │ fork/spawn                     ▼┌─────────────────────────────────────────────────────────┐│ 进程 2 (PID 89854) - 实际服务进程                        ││ .../opencode-linux-x64/bin/opencode                     ││ 作用：运行 Web 服务器、处理请求、核心业务逻辑              │└─────────────────────────────────────────────────────────┘ 
```

### 命令行

*   直接在安装了opencode的环境的控制台中执行opencode
    
    注意首次使用需要选择自己配置的model,如ep-20260212220417-ltpnt
    

辅助插件
----

### VSCode

*   OpenCode Beta - 管理session历史记录

### 任务流管理

> 此插件可以强化agent的计划生成和执行能力,包含自动编排agent,将任务划分为多子agent执行,深度分析代码仓等功能.  
> 注意:由于此插件加入了大量提示词,相对于使用原版opencode,使用后会话响应会慢一些以及消耗更多的token.

*   GITHUB主页
    
    [oh-my-opencode/README.zh-cn.md at dev · code-yeongyu/oh-my-opencode · GitHub](https://github.com/code-yeongyu/oh-my-opencode/blob/dev/README.zh-cn.md)
    
*   额外支持的能力  
    ![image](https://img2024.cnblogs.com/blog/3745549/202602/3745549-20260228165100247-553850456.png)
    
*   安装命令,在opencode中输入(此为其官方推荐安装方式)
    

```Markdown
按照以下说明安装和配置 oh-my-opencode：https://raw.githubusercontent.com/code-yeongyu/oh-my-opencode/refs/heads/master/docs/guide/installation.md
```

*   注意
    *   如果安装时长时间卡住,则用npx oh-my-opencode install 命令手动安装
        
    *   需要配置额外的模型,可以让ai配置成和opencode一样的(提示词:修改oh-my-opencode中所有模型配置使其使用和/mnt/workspace/opencode.json中的配置一致;将oh-my-opencode的sisyphus模式所使用模型也切换为和/mnt/workspace/opencode.json中配置的一致)
        
        模型定义文件中的格式为 "model": "myprovider/ep-20260212220417-ltpnt", 其中myprovider时opencode配置中provider中的key,以及ep-20260212220417-ltpnt为models中的key
        
    *   不同模式间按TAB切换
        
    *   此插件开启后,如果使用了opencode web,则需要重启opencode web,才能看到新模式生效
        

基本命令
----

> 以安装了 oh-my-opencode 插件之后为例

### 命令

| 命令 | 功能 |
| --- | --- |
| /init | 初始化项目，生成 AGENTS.md |
| /connect | 连接或切换 AI 模型 |
| /model | 选择模型 |
| /new | 创建新会话 |
| /undo | 撤销修改 |
| /redo | 重做操作 |
| /terminal | 显示或隐藏终端 |
| /agent | 选择智能体 |
| /mcp | 开启或关闭 MCP（Model Context Protocol） |

### 快捷键

| 快捷键 | 功能 |
| --- | --- |
| Tab | 切换模式 |
| Ctrl + P | 打开命令面板 |
| Ctrl + C | 退出 OpenCode |

本文转自 <https://www.cnblogs.com/jaydenChu/p/19641974>，如有侵权，请联系删除。