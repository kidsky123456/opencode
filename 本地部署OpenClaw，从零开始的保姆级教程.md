上周发完那篇《将OpenClaw装进QQ》的文章后，好多人问我：

> "服务器好贵啊，能不能先在本地试试？"  
> "不想装Docker，太占资源了"  
> "有没有更简单的安装方式？"

行吧，今天写一篇**本地部署OpenClaw**的保姆级教程。

啥是OpenClaw？为啥要本地部署？
-------------------

简单说，OpenClaw就是一个**24小时在线的AI分身**——不仅能写代码，还能干一大堆事儿。

### 它都能干啥？

| 
场景

 | 

能力

 |
| --- | --- |
| **写代码** | 

Python、JavaScript、Java、Go...啥都能写

 |
| **写文案** | 

公众号文章、小红书笔记、产品文案

 |
| **做表格** | 

数据分析、报表生成、Excel自动化

 |
| **查资料** | 

网页抓取、信息汇总、竞品分析

 |
| **搞设计** | 

PPT制作、海报设计、Logo生成

 |
| **写脚本** | 

自动化脚本、批处理、工作流

 |
| **聊天对话** | 

日常问答、知识解答、创意脑暴

 |
| **翻译润色** | 

多语言翻译、文章改写、风格调整

 |

之前那篇文章讲的是把它部署到云服务器上，通过QQ随时vibe coding。但如果你：

*   ✅ 想先免费体验一下
    
*   ✅ 不想装Docker（太占资源，启动慢）
    
*   ✅ 数据不想经过第三方服务器
    
*   ✅ 只是偶尔用用，不想花钱买服务器
    

那用npm全局安装就是最佳选择。

第一步：装个Node.js（必须的）
------------------

**系统要求：Node >= 22**

如果你已经有Node.js环境（版本≥22），直接跳到第二步。

### 检查版本

打开终端，输入：

```
node-v
```

如果显示版本号（比如v22.x），那就OK了。

如果提示"命令不存在"或版本太低，那就得先装Node.js。

**快速安装方式**（推荐）：

*   Mac用户：用`nvm`装，一步到位
    
*   Windows用户：去nodejs.org下载LTS版安装包
    

不想折腾的，直接看这篇：[5分钟搞定Node.js安装](https://mp.weixin.qq.com/s?__biz=MzI2MTU5MTk2NA==&mid=2247483703&idx=1&sn=32187d9c1a0a085c1ff3ab00e564ec3c&scene=21#wechat_redirect)

* * *

第二步：全局安装OpenClaw
----------------

这是最简单的方式，一条命令搞定：

```
npminstall-g openclaw@latest
```

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

**国内用户必看：加速配置**

如果下载太慢，换个镜像源：

```
# npm换淘宝源npm config set registry https://registry.npmmirror.com
```

换完后重新执行安装命令，速度直接起飞。

**安装完成后验证一下：**

```
openclaw -v
```

显示版本号就OK了。

第三步：新手引导并安装服务
-------------

装完后，运行新手引导：

```
openclaw onboard --install-daemon
```

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

配置模型，这一块一定要配置，后面的可以全部跳过

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

  

我还是要智普的coding plan, 现在涨价了，也多了一些限制，就不强烈推荐大家了，大家自己选一个性价比高的吧。

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

新手引导完成后， 设置中文交流：  
  

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

配置身份

![图片](data:image/svg+xml,%3C%3Fxml version='1.0' encoding='UTF-8'%3F%3E%3Csvg width='1px' height='1px' viewBox='0 0 1 1' version='1.1' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink'%3E%3Ctitle%3E%3C/title%3E%3Cg stroke='none' stroke-width='1' fill='none' fill-rule='evenodd' fill-opacity='0'%3E%3Cg transform='translate(-249.000000, -126.000000)' fill='%23FFFFFF'%3E%3Crect x='249' y='126' width='1' height='1'%3E%3C/rect%3E%3C/g%3E%3C/g%3E%3C/svg%3E)

启动UI网关：

```
openclaw gateway --port18789
```

打开浏览器访问 `http://127.0.0.1:18789`，就能看到OpenClaw的控制界面了。

现在你可以开始使用了！在控制界面中试试让它写个代码：

```
写一个Python脚本，批量重命名文件夹里的图片，按日期命名
```

几秒钟就能生成可用代码，还能直接下载运行。

* * *

更多使用场景
------

OpenClaw不只是能写代码，它是一个24小时在线的AI分身，能帮你搞定各种事情：

### 写代码

**批量处理文件**

```
写一个Python脚本，批量重命名文件夹里的图片，按日期命名
```

**开发Chrome插件**

```
制作一个微信公众号排版插件，默认几种比较好的适合技术文章的排版，还可以编辑html，使用时直接注入在公众号文章页进行排版，插件是谷歌的插件，能上架到应用市场
```

**数据分析**

```
写一个四川麻将概率计算训练的程序，单独创建一个目录，GitHub私有项目，写完部署一下
```

### 写文案

**公众号文章**

```
帮我写一篇关于AI工具推荐的文章，风格要幽默风趣，去AI化
```

**产品文案**

```
帮我写一个新产品发布的文案，突出核心卖点，吸引目标用户
```

**小红书笔记**

```
写一篇小红书笔记，分享本地部署OpenClaw的经验，带emoji
```

### 搞设计

**PPT制作**

```
帮我做一个产品介绍PPT，10页左右，简约风格
```

**海报设计**

```
设计一个活动海报，科技感，蓝色调
```

### 查资料

**竞品分析**

```
帮我分析一下市场上同类AI工具的优缺点
```

**信息汇总**

```
搜索并汇总2025年最新的AI编程工具
```

### 做表格

**数据分析**

```
帮我分析这份销售数据，找出增长点和问题
```

**报表生成**

```
生成一份月度运营报表，包含关键指标
```

### 写脚本

**自动化脚本**

```
写一个脚本，自动备份我的重要文件到云盘
```

**工作流自动化**

```
帮我设计一个自动化工作流，从数据采集到报表生成
```

* * *

实际体验怎么样？
--------

**优点：**

*   ✅ 安装超简单（一条npm命令搞定）
    
*   ✅ 全局安装，随处可用
    
*   ✅ 本地运行，数据安全
    
*   ✅ 响应速度快（取决于你的电脑性能）
    
*   ✅ 支持多种AI模型（在新手引导中配置）
    
*   ✅ 完全免费（除了AI模型调用费用）
    
*   ✅ 服务自动开机启动（`--install-daemon`）
    

**缺点：**

*   ❌ 电脑关了就停了（不像服务器24小时跑）
    
*   ❌ 需要Node.js ≥ 22（版本要求不低）
    
*   ❌ 端口可能冲突（改个端口的事儿）
    

* * *

进阶配置：开机自启
---------

如果你在第三步执行了 `openclaw onboard --install-daemon`，服务已经自动配置开机自启了。

**手动控制服务：**

```
# 启动服务openclaw gateway --port18789# 停止服务# Ctrl+C 或 kill 进程# 重启服务# 先停止再启动
```

* * *

一点小建议
-----

1.  **性能优化**：
    

*   关闭不需要的AI模型加载
    
*   调整Gateway并发数（配置文件里改）
    

3.  **数据备份**：
    

*   定期备份 `~/.openclaw/` 目录
    
*   建议用git追踪配置文件
    

5.  **模型选择**：
    

*   简单任务用GLM-4.7（性价比高，速度快）
    
*   复杂任务用GLM-4.7（准确稳定）
    
*   写代码用GLM-4.7（代码能力强）
    

7.  **端口冲突**：
    

*   修改启动命令里的 `--port` 参数
    
*   比如改成 `--port 8080`
    

* * *

踩坑记录
----

**坑1：npm全局安装后找不到openclaw命令**

*   检查Node.js版本（需要≥22）：`node -v`
    
*   确认npm全局路径在PATH里：`echo $PATH`（Mac/Linux）
    
*   如果不在，添加到PATH：
    
    ```
    # macOS / LinuxexportPATH="$(npm prefix -g)/bin:$PATH"
    ```
    

**坑2：启动后访问127.0.0.1:18789没反应**

*   检查防火墙设置
    
*   确认端口没被占用：`lsof -i :18789`（Mac）或`netstat -ano | findstr :18789`（Windows）
    
*   换个端口试试：`openclaw gateway --port 8080`
    

**坑3：AI模型调用失败**

*   检查API Key是否有效（去对应模型控制台看看余额）
    
*   确认网络连接正常
    
*   查看OpenClaw日志：`openclaw status` + `openclaw health`
    

**坑4：sharp安装失败**

如果看到 `sharp: Please add node-gyp to your dependencies` 错误：

```
# 强制使用预构建二进制文件SHARP_IGNORE_GLOBAL_LIBVIPS=1npminstall-g openclaw@latest
```

谁适合用npm全局安装？
------------

✅ **开发者**——熟悉Node.js生态，不想用Docker  
✅ **学生党**——写作业、做项目，电脑性能够就行  
✅ **隐私党**——代码、数据都在本地，不经过第三方  
✅ **体验党**——想先试试水，再决定要不要上服务器  
✅ **懒人**——一条命令搞定，不用管那么多

❌ Node.js版本太低的（需要≥22）  
❌ 需要24小时在线的（服务器版更合适）

OpenClaw常用命令
------------

```
# 检查版本openclaw -v# 新手引导openclaw onboard --install-daemon# 启动网关openclaw gateway --port18789# 检查状态openclaw status# 健康检查openclaw health# 打开控制面板openclaw dashboard# 快速诊断openclaw doctor
```

最后说一句
-----

用npm全局安装OpenClaw，这套组合拳下来，基本就是一个**开箱即用的本地AI分身**。

一条安装命令 + 一个新手引导 + 一个启动命令，搞定。

> **想干什么立马就去干，干砸了再重新干，直到干成为止！**

打工人的时间也是时间啊，能在本地就把创意变成现实，不比花钱买服务器强？

而且，当你熟悉了这套流程，以后想部署到服务器上，也就是换个IP地址的事儿。

[#AI工具](javascript:;) [#OpenClaw](javascript:;) [#本地部署](javascript:;) [#编程教程](javascript:;) [#NodeJS](javascript:;)

我是LSP，一个十八年的老猿，AI效率控，希望我的分享可以帮到你！

**关注我的公众号"LSP做AI"**，第一时间获取更多 AI 工具干货！

* * *

相关阅读
----

*   [将OpenClaw装进QQ，通过QQ聊天随时进行vibe coding](https://mp.weixin.qq.com/s?__biz=MzI2MTU5MTk2NA==&mid=2247484235&idx=1&sn=2e16c64af82bcf036ecfd140ee0c4603&scene=21#wechat_redirect)
    
*   [用openClaw加一顿火锅钱，拥有24小时干活的AI分身｜贾维斯真来了](https://mp.weixin.qq.com/s?__biz=MzI2MTU5MTk2NA==&mid=2247484205&idx=1&sn=36d0c2f5aa20336a1645b528d17aa4aa&scene=21#wechat_redirect)
    
*   [新手必看：5分钟搞定Node.js安装，AI编程第一步](https://mp.weixin.qq.com/s?__biz=MzI2MTU5MTk2NA==&mid=2247483703&idx=1&sn=32187d9c1a0a085c1ff3ab00e564ec3c&scene=21#wechat_redirect)
    

* * *

本文转自 <https://mp.weixin.qq.com/s/M3hJvJoNXHZ0soShA6MqqA>，如有侵权，请联系删除。