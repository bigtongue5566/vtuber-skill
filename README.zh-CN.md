# live2D-creator

[English](README.md) · [繁體中文](README.zh-TW.md) · **简体中文** · [日本語](README.ja.md)

从角色立绘、分层 PSD 或文字设定开始，制作或升级适用于 **VTube Studio** 的 Live2D 虚拟形象（V 皮）。这个 Agent Skill 会引导 AI 助手补画被遮挡的区域、拆分部件、绑定并验收。你可以指定哪些部位要独立活动。

## 试用四款虚拟形象

![Nami 鲸鱼娘 · Jade 龙娘 · Aster 大小姐 · Mira 猫娘](examples/quartet.webp)

| DeepSeek | ChatGPT | Claude | Gemini |
| :---: | :---: | :---: | :---: |
| Nami 鲸鱼娘 | Jade 龙娘 | Aster 大小姐 | Mira 猫娘 |
| [下载 ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Nami-VTS.zip) | [下载 ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Jade-VTS.zip) | [下载 ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Aster-VTS.zip) | [下载 ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Mira-VTS.zip) |

这四款非官方原创角色的 AI 拟人化主题灵感来自 [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets)。下图用预设的跟踪参数驱动导出的模型，展示眨眼、转头和说话的效果。

解压后，将角色文件夹直接放入 `VTube Studio_Data/StreamingAssets/Live2DModels/`。以 Nami 为例，确认文件位于 `Live2DModels/Nami/Nami.model3.json`，然后在 VTube Studio 中选择角色。

按 `1`–`7` 切换表情，`8` 清除表情，`9` 点头，`0` 摇头。表情会在 4 秒后自动解除。每个示例模型都有 15 个网格，已用 Cubism Core 检查并核对压缩包内容。摄像头跟踪和实际按键响应仍需在 VTube Studio 中测试。

## 安装

1. 下载并解压仓库 ZIP，或用 Git 克隆仓库。
2. 将 [skills/live2d-creator](skills/live2d-creator) 整个文件夹复制到 AI 助手的技能目录，保留文件夹名称和内部结构。
3. 使用 Codex 时，个人安装后的文件路径应为 `~/.agents/skills/live2d-creator/SKILL.md`。如果只在单个项目中使用，请放在该项目的 `.agents/skills/live2d-creator/SKILL.md`。打开新会话后，使用 `$live2d-creator` 调用。

## 使用示例

> $live2d-creator 用我上传的立绘做标准版 V 皮，保留眼镜和原来的肤色。

> $live2d-creator 帮我设计一个原创的短发甜点师，用 Gemini 生成立绘，做精细版，重点是头发和手势。

> $live2d-creator 升级这份 PSD，让毛衣左右两侧的衣片独立回弹，保留现有表情。

## 选择精细程度

| 等级 | 动作与效果 |
| --- | --- |
| 基础 | 眨眼、视线、说话、转头和呼吸 |
| 标准 | 增加独立发束、身体跟随、配饰摆动和表情快捷键 |
| 精细 | 根据角色特点细化瞳孔、眼神光、牙齿、舌头、发梢、手臂关节和衣物物理效果 |
| 自定义 | 选择起始等级，再指定要加强或保留的部位 |

## 立绘与图片生成

素材齐全时可以跳过图片生成。需要设计角色或补画时，助手会先确认当前的 ChatGPT 或 Gemini 能否生成或编辑图片。如果缺少必要功能，助手会询问你想改用哪个工具，也可以提供提示词，方便你在其他工具中生成图片后传回来。

在普通聊天界面中，也可以附上繁体中文的 [Skill 指令](skills/live2d-creator/SKILL.md) 和[制作手册](skills/live2d-creator/references/production.md)，请助手用简体中文规划拆件。要导出可加载的模型，运行环境还需要文件访问权限和相应的制作工具。

## 配套工具

| 工具 | 运行环境 | 用途 |
| --- | --- | --- |
| [split.ps1](skills/live2d-creator/scripts/split.ps1) | PowerShell 7 和 PhotoCraft CLI | 根据为角色绘制的多边形选区拆分 PSD 图层 |
| [Export.java](skills/live2d-creator/scripts/Export.java) | Windows 版 PSD2Live 3.8.3 和兼容的 JDK | 导出基础模型，后续可在可编辑的工程中细化绑定 |
| [vts.py](skills/live2d-creator/scripts/vts.py) | Python 3.10 及以上版本的标准库 | 检查文件引用，将运行所需的资源打包成 ZIP |

请自行准备角色素材、软件和所需的服务账号。打包后请在 VTube Studio 中测试跟踪、快捷键和物理效果。