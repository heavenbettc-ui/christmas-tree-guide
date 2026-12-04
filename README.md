# 手势圣诞树桌面部署指南

适用于 Windows 和 macOS。有摄像头可以开启手势控制，也可以用鼠标拖动旋转、滚轮缩放。

## 一句话交给 AI

```text
帮我按这个 GitHub 指南 https://github.com/heavenbettc-ui/christmas-tree-guide 把手势圣诞树部署到我的电脑桌面，做成双击就能直接使用的形式。
```

请先识别当前系统。能操作电脑时，按下面的对应步骤下载项目、配置运行环境、创建桌面启动入口，并验证双击能启动本地服务且自动打开圣诞树网页。如果只能聊天，先问用户用的是 Windows 还是 Mac，再一次指导一个步骤。

## 下载与准备

1. 打开[项目下载页](https://github.com/guoshanshan520/christmas-tree)，点击 **Code → Download ZIP**，然后解压到一个准备长期保留的文件夹。
2. 项目需要 Node.js 18 或更高版本。可在终端用 `node -v` 检查。需要安装时，从 [Node.js 官网](https://nodejs.org/) 下载适合当前系统的 LTS 版。

## Windows

1. 双击解压目录里的 `启动极光圣诞.bat`。脚本会启动本地服务并打开浏览器。
2. 右击启动脚本，选择 **显示更多选项 → 发送到 → 桌面快捷方式**，可将快捷方式改名为「打开极光圣诞树」。
3. 下次直接双击桌面快捷方式。使用期间保留启动窗口。

## macOS

1. 在终端输入 `cd `（末尾留空格），把解压后的项目文件夹拖到终端，再按回车。
2. 执行 `node serve.mjs --no-open`，然后在浏览器打开 [圣诞树页面](http://127.0.0.1:8083/)。使用期间保留终端窗口。
3. 如需双击启动，请让能操作电脑的 AI 在桌面建立「打开极光圣诞树.command」或同等启动入口。启动入口须以已解压的项目目录为工作目录，调用可用的 Node.js 执行 `serve.mjs --no-open`，等本地服务可访问后，再用 macOS 的 `open` 打开 `http://127.0.0.1:8083/`。使用 `.command` 时，给它执行权限。若端口已被别的应用占用，给服务和打开的地址同时换成同一个空闲端口。

## 打开手势控制

点击网页里的 **手势控制**，允许浏览器使用摄像头。把整只手放进镜头，张开手掌试试星光效果。若直接双击 `index.html` 导致白屏，请用对应系统的启动入口。

## 项目来源

安装文件来自 [guoshanshan520/christmas-tree](https://github.com/guoshanshan520/christmas-tree)，该仓库整理自 Aurora Noël。代码、画面和音乐的版权说明见[上游项目](https://github.com/guoshanshan520/christmas-tree#版权)。
