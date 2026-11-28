---
title: 通过 Syncthing 同步 Obsidian 笔记
date: 2026-11-28 20:41:37
category:
  - technology
tags:
  - syncthing
  - obsidian
---

Obsidian 作为一款免费的笔记软件，唯一美中不足的就是其同步服务需要收费。当下也有许多免费的同步方案，比如通过 `git` 使用代码仓库进行同步，使用坚果云免费网盘进行同步等，但是使用 `git`需要配置仓库，使用坚果云会受到流量限制，最后我选择了使用开源同步工具 [syncthing](https://syncthing.net/) 进行同步。

下面以 Mac 和 Android 的同步为例。

### 一、在 macOS 上安装 Syncthing

已安装 Homebrew 的话，可以直接安装 syncthing-app。这是 syncthing 的托盘工具。

```zsh
brew install --cask syncthing-app
```

安装完成后打开 app，就可以看到托盘上多了 syncthing 的工具，点击open 打开 syncthing 的 web 管理页面。也可以在浏览器里打开 <http://127.0.0.1:8384>进入。点击右上角 **Actions → Show ID**，可以看到这台 Mac 的设备 ID 和二维码。

### 二、在 Android 上安装 Syncthing-Fork

原版 Syncthing Android 客户端已停止维护。本文使用社区维护的 [Syncthing-Fork](https://f-droid.org/packages/com.github.catfriend1.syncthingfork/)，可以从 [F-Droid](https://f-droid.org/) 安装。首次启动时，按提示授予文件访问权限，并让 Syncthing-Fork 保持运行。

用手机的文件管理器在内部共享存储中建一个空目录，例如 `Documents/Obsidian`。这个目录会同时供 Syncthing-Fork 写入和 Obsidian 读取。首次配对时，可以先让手机和 Mac 在同一个局域网下。

### 三、配对设备并共享仓库

1. **配对设备。** 在 Syncthing-Fork 的设备页面添加 Mac，可以扫描 Mac 管理页面上的设备二维码，也可以手动输入设备 ID。回到 Mac 接受配对请求。若没有出现请求，可以在手机端查看本机设备 ID，再到 Mac 的管理页面点击 **Add Remote Device** 手动添加。等两边显示已连接后再继续。
2. **从 Mac 共享仓库。** 在 Mac 的管理页面点击 **Add Folder**。文件夹名称可以填 `Obsidian`，路径填已有仓库的根目录，例如 `/Users/你的用户名/Obsidian`。选择 **Send Only（仅发送）**，在 Sharing 里勾选 Android 设备并保存。
> 我这里手机只作为查看工具，所以为了避免手机修改影响 mac 的笔记，选择仅发送，也可以按需选择 Send & Recive。

1. **在 Android 接收。** 接受来自 Mac 的文件夹共享邀请，把本地路径指向刚建好的 `Documents/Obsidian`，同步类型选 **仅接收**。直接通过邀请添加会沿用同一个文件夹 ID，两端的本地路径可以不同。首次同步期间让两端保持在线，等文件夹显示 **Up to Date（已是最新）**。

### 四、在 Android 的 Obsidian 中打开仓库

打开 Obsidian，在仓库切换页选择 **打开文件夹作为仓库（Open folder as vault）**，选中 `Documents/Obsidian`。如果系统提示授权文件访问，按提示允许。

### 五、优缺点
使用 syncthing 进行同步非常简单，但是因为同步时需要设备同时在线，所以有时候会出现设备下线了，而无法实时同步的情况，需要手动上线等待同步。但是如果对实时性要求不高的使用场景，还是非常 nice 的。
