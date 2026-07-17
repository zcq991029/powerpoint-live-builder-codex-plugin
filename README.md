# PowerPoint Live Builder for Codex

一个面向通用备课与课堂教学的 Codex Plugin。它可以规划教学结构、生成可编辑 PowerPoint、制作教学插图、融合图片背景、添加逐元素课堂动画，并在用户明确要求时展示从空白页到成品的现场搭建过程。

## 主要能力

- 教学目标、学情、重难点、例题、练习与课堂小结设计
- 适用于数学、工科、语言、计算机、职业教育和专业培训等课程
- 生成可继续编辑的 `.pptx`，避免整页截图式输出
- 生成并检查教学插图，支持真实像素取色和透明羽化融合
- 添加 PowerPoint 原生“单击淡入”逐元素动画
- 按需进行 PowerPoint 前端空白页到成品展示
- macOS Microsoft PowerPoint AppleScript 自动化
- Windows Microsoft PowerPoint COM/PowerShell 自动化

默认只生成和校验文件。只有用户明确要求“展示制作过程”时，才控制 PowerPoint 前端。

## 从 GitHub 安装

```bash
codex plugin marketplace add zcq991029/powerpoint-live-builder-codex-plugin
codex plugin add powerpoint-live-builder@ppt-live-tools
```

安装完成后新建一个 Codex 任务，通过 `$powerpoint-live-builder` 调用。

## 从本地目录安装

```bash
codex plugin marketplace add "/path/to/powerpoint-live-builder-codex-plugin"
codex plugin add powerpoint-live-builder@ppt-live-tools
```

## 使用示例

```text
使用 $powerpoint-live-builder，根据这份教材制作一套面向零基础学生的课堂PPT。
```

```text
使用 $powerpoint-live-builder 生成10页试讲课件，加入逐步讲解动画；只输出文件，不要现场展示。
```

```text
使用 $powerpoint-live-builder 制作课件，并在完成后展示全部页面从空白到成品的搭建过程。
```

## 环境说明

- 推荐使用 Microsoft PowerPoint 查看和编辑动画。
- WPS 可以打开输出文件，但不保证完整支持 PowerPoint 动画对象模型。
- 图片边缘融合脚本需要 ImageMagick。
- AI 插图能力取决于当前 Codex 环境是否提供图像生成工具。

## 隐私与安全

- 仓库不包含 API Key、OAuth Token、登录凭据或本机绝对路径。
- 插件不会默认上传教学材料或自动控制桌面应用。
- 前端展示必须由用户明确请求。
