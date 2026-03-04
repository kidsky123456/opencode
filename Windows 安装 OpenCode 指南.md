 

#### 一、OpenCode 能干什么？

![](https://i-blog.csdnimg.cn/direct/2859c78b0b044321abe4f4e8ec14b553.png)

二、我们为什么要用OpenCode

    能够免费使用很多的大模型。

![](https://i-blog.csdnimg.cn/direct/ebe6bc4e3e784b5bbdbd5e81b4739f33.png)

三、环境说明

*   **操作系统**：Windows 10 / Windows 11
    
*   **终端示例**：PowerShell / CMD / VSCode Terminal
    
*   **Node.js 要求**：**≥ 18（强烈推荐 20 LTS）**
    

三、安装列表

1.git

官方网站  
**[https://git-scm.com/](https://git-scm.com/ "https://git-scm.com/")**

点击首页的 **Download for Windows** 即可自动下载

git --version

![](https://i-blog.csdnimg.cn/direct/95ddb1a5b4e8402ba99e2b8bc2f805ed.png)

2.安装 Node.js（必须）

##### Node.js 下载地址

👉 官网  
**[https://nodejs.org/](https://nodejs.org/ "https://nodejs.org/")**

确保 Node 版本 **≥ 20**

**如果机器有安装node的情况下用**

**通过where node命令查看安装路径**

![](https://i-blog.csdnimg.cn/direct/55b489352c63434696bbbe357d5694af.png)

安装路径的时候选择覆盖安装到这里

![](https://i-blog.csdnimg.cn/direct/74ac6acb46d04380b53d6b1a9496cb67.png)

确认以下命令行可用

![](https://i-blog.csdnimg.cn/direct/a39349182084450e9633f9959645d566.png)

OpenCode的安装

推荐Chocolatey 一键 部署 ，npm部署方式容易失败

管理员权限打开power shell 执行一下指令

1)安装Chocolatey 

Set-ExecutionPolicy Bypass \-Scope Process -Force; \[System.Net.ServicePointManager\]::SecurityProtocol = \[System.Net.ServicePointManager\]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

2)利用choco安装opencode

choco install opencode -y

3.验证安装是否成功

opencode -v

![](https://i-blog.csdnimg.cn/direct/db3d6ee7fadf43f7bbbc9cda99dc679d.png)

四、vscode 中使用opencode

1）安装opencode 插件

![](https://i-blog.csdnimg.cn/direct/beec51e6ea44418ab9cf5f0b2eac2829.png)

2.打开项目后点击如下图标后即可使用。

![](https://i-blog.csdnimg.cn/direct/5c2aba92f09140629099a178ca62421f.png)

五.opencode大模型切换

###### 1：Opencode切换模型

按住ctrl+P，选择Switch model可以进行模型切换(cmd模式)

![](https://i-blog.csdnimg.cn/direct/7fbd95e46a7c4a17abfbdc118b857897.png)

可以看到后面有Free的就是免费模型

![](https://i-blog.csdnimg.cn/direct/bb3b392d245a44fda5d057b74a5b0575.png)

###### Plan和Build模式的切换

在交互页面，按住tab键就可以切换Plan和Build模式

Plan模式不会修改你的文件和代码，只能阅读你的文件以及给你建议构思等等

Build模式可以进行文件和代码的修改，建议先用Plan模式构思好，再用Build模式执行

本文转自 <https://blog.csdn.net/ludao1984/article/details/157802584>，如有侵权，请联系删除。