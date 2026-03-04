 

OpenCode 是一款开源的 AI编程 Agent，可通过基于命令行终端、桌面应用或IDE扩展插件的方式使用。OpenCode基本可以算Claude Code的开源版平替，相对于ClaudeCode可以提供更灵活的模型选择。

#### 1、安装Alacritty终端模拟器

OpenCode命令行方式建议在[WezTerm](https://wezterm.org/ "WezTerm")、[Alacritty](https://alacritty.org/ "Alacritty")等终端模拟器上运行使用，可以提供更好的屏幕渲染效果和流式响应体验。Windows平台上可以安装Alacritty。

```haskell
# 安装Alacrittywinget install -e --id Alacritty.Alacritty# 验证安装版本alacritty --version
```

Alacritty常用快捷键：Ctrl+Shift+C 进行复制，Ctrl+Shift+V 进行粘贴。

#### 2、配置alacritty (可选)

在C:\\Users\[你的用户名\]\\AppData\\Roaming\\alacritty\\目录下新建 alacritty.toml文件，添加基础配置示例（如字体、颜色）：

```cobol
[font]normal = { family = "FiraCode Nerd Font", style = "Regular" }bold = { family = "FiraCode Nerd Font", style = "Bold" }italic = { family = "FiraCode Nerd Font", style = "Italic" }size = 12.0
```

保存后重启 Alacritty，配置自动生效。如提示缺少FiraCode Nerd Font字体，可以在[Nerd Fonts - Iconic font aggregator, glyphs/icons collection, & fonts patcher](https://www.nerdfonts.com/font-downloads "Nerd Fonts - Iconic font aggregator, glyphs/icons collection, & fonts patcher")上下载安装。

#### 3、安装opencode

```coffeescript
# npm方式安装npm install -g opencode-ai
```

#### 4、使用opencode

1）配置LLM MinMax2.1

*   在MiniMax官网创建api key
*   运行'/connect'命令搜索MiniMax

```perl
/connect
```

![](https://i-blog.csdnimg.cn/img_convert/cc324b62514ad8ae822abf0bf6ef472e.png)

*   输入MiniMax API key

![](https://i-blog.csdnimg.cn/img_convert/7b1a36ec34021f5afa1ef97089df5649.png)

*   选择model，国内选择MiniMax-M2.1(China)

![](https://i-blog.csdnimg.cn/img_convert/db6fb46c3f1b1620acaf6a50f68329fa.png)

2）在 项目 中使用

![](https://i-blog.csdnimg.cn/img_convert/74a6a6777806d09577439a4a18745eba.png)

*   启动并初始化

```bash
#切换到项目目录cd /path/to/project#启动opencode#初始化分析/init
```

*   引用具体文件

```typescript
`@`引用文件后，可针对文件进行问答处理
```

*   使用plan mode进行分析设计

如果要使用opencode为项目添加新功能，建议首先创建plan。

opencode包括plan mode和build mode两种模式，通过tab键进行切换。

plan mode状态下不会进行具体改动，主要是提供实现建议。

*   使用build mode进行修改

当确认plan无误后，可通过tab切换为build mode，并进行实际修改操作。

*   回滚修改

如果发现修改不符合预期，可通过undo命令进行回滚。

```bash
/undo
```

本文转自 <https://blog.csdn.net/zsslineage2/article/details/156655761>，如有侵权，请联系删除。