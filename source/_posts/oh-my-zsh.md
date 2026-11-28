---
title: Oh My Zsh
date: 2026-11-28 20:18:30
category:
  - beautify
tags:
  - zsh
  - oh-my-zsh
---

> Oh My Zsh is a delightful, open source, community-driven framework for managing your Zsh configuration. It comes bundled with thousands of helpful functions, helpers, plugins, themes, and a few things that make you shout...

[Oh My ZSH!](https://ohmyz.sh/)

### 一、安装

下面以 macOS 为例。运行官方安装命令：

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

默认安装目录是 `~/.oh-my-zsh`，日常配置放在 `~/.zshrc`。

### 二、配置 Powerlevel10k 主题

Powerlevel10k 是我自己使用的 Zsh 提示符主题，可以按需显示当前目录、Git 分支和命令退出状态。先把主题克隆到 Oh My Zsh 的自定义主题目录。[Powerlevel10k 安装说明](https://github.com/romkatv/powerlevel10k#oh-my-zsh)

```zsh
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k"
```

安装项目推荐的 `MesloLGS NF` 字体，然后在终端的字体设置里选用它，确保提示符的图标和分隔符能正常显示。[字体下载和终端设置说明](https://github.com/romkatv/powerlevel10k#manual-font-installation)

编辑 `~/.zshrc`，把现有的 `ZSH_THEME` 改成下面这样。

```zsh
ZSH_THEME="powerlevel10k/powerlevel10k"
```

保存后重新启动当前 Shell。首次加载通常会自动打开配置向导，用来选择提示符样式、行数和图标。如果向导没有出现，或之后想换样式，可以运行 `p10k configure`。向导生成的配置保存在 `~/.p10k.zsh`。[Powerlevel10k 配置说明](https://github.com/romkatv/powerlevel10k#configuration)

### 三、安装插件

在 `~/.zshrc` 里找到现有的 `plugins=(...)`，把插件名加进括号，中间用空格分隔。

#### git

`git` 是内置插件，可以通过别名运行 `git` 命令。例如，`gst` 对应 `git status`，`ga` 对应 `git add`。可以用 `alias gst` 查看别名是否生效。

#### extract

`extract` 是 Oh My Zsh 内置的解压插件。它会根据文件扩展名调用相应的工具，所以 `.zip` 和 `.tar.gz` 等压缩包都可以用 `extract` 来解压。[extract 插件文档](https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/extract/README.md)

```zsh
extract archive.zip
extract archive.tar.gz
```

#### web-search

`web-search` 是 Oh My Zsh 内置的搜索插件。输入站点名和关键词后，它会在默认浏览器里打开搜索结果。比如 `google oh my zsh` 等同于 `web_search google oh my zsh`。[web-search 插件文档](https://github.com/ohmyzsh/ohmyzsh/blob/master/plugins/web-search/README.md)

```zsh
google oh my zsh
baidu Oh My Zsh 配置
github powerlevel10k
```

#### zsh -autosuggestions

[zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) 会在输入时根据命令历史显示建议，按右方向键可以接受建议。
```zsh
git clone https://github.com/zsh-users/zsh-autosuggestions \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-autosuggestions"
```

#### zsh -autosuggestions

[zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) 会为正在输入的命令着色，方便发现命令名拼写错误。

```zsh
git clone https://github.com/zsh-users/zsh-syntax-highlighting \
  "${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting"
```

然后修改原来的插件列表:

```zsh
plugins=(git extract web-search zsh-autosuggestions zsh-syntax-highlighting)
```

保存后重新打开终端。

### 四、更新与卸载

在已加载 Oh My Zsh 的终端里，运行 `omz update` 可以手动更新框架。

需要卸载时，先备份当前的 `~/.zshrc` 和想保留的自定义配置，再运行 `uninstall_oh_my_zsh`，按提示操作。

<br>

- 参考文章：https://www.haoyep.com/posts/zsh-config-oh-my-zsh/