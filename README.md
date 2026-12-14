# live2D-creator

**English** · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

Create or upgrade a Live2D avatar for **VTube Studio** from a character illustration, a layered PSD, or a written concept. This Agent Skill guides an assistant through drawing missing details, separating parts, rigging, and testing. You choose which parts should move independently.

## Try the four avatars

![Nami the whale girl · Jade the dragon girl · Lady Aster · Mira the catgirl](examples/quartet.webp)

| DeepSeek | ChatGPT | Claude | Gemini |
| :---: | :---: | :---: | :---: |
| Nami the whale girl | Jade the dragon girl | Lady Aster | Mira the catgirl |
| [Download ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Nami-VTS.zip) | [Download ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Jade-VTS.zip) | [Download ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Aster-VTS.zip) | [Download ZIP](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Mira-VTS.zip) |

Four original, unofficial designs inspired by the AI personification theme of [ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets). The animation uses the exported models with scripted tracking inputs.

Extract one ZIP and place the character folder directly under `VTube Studio_Data/StreamingAssets/Live2DModels/`. For example, Nami’s model file should be at `Live2DModels/Nami/Nami.model3.json`. Select the character in VTube Studio.

Use `1`–`7` for expressions, `8` to clear them, `9` to nod, and `0` to shake the head. Expressions clear after four seconds. These sample rigs have 15 meshes each. We checked them with Cubism Core and verified the package contents. Live camera tracking and keyboard input still need testing in VTube Studio.

## Install

1. Download and extract the repository ZIP, or clone the repository.
2. Copy the entire [skills/live2d-creator](skills/live2d-creator) folder into your agent’s skills directory. Keep the folder name and its contents together.
3. In Codex, check that the file is at `~/.agents/skills/live2d-creator/SKILL.md` for personal use or `.agents/skills/live2d-creator/SKILL.md` inside a single project. Start a new session and invoke `$live2d-creator`.

## Try a request

> $live2d-creator Build a standard avatar from my illustration. Keep the glasses and the original skin tone.

> $live2d-creator Design an original pastry chef with short hair. Use Gemini to generate the artwork and focus the detailed rig on hair and hand gestures.

> $live2d-creator Upgrade this PSD. Let the left and right sweater panels move independently and keep my existing expressions.

## Choose a detail level

| Level | What moves |
| --- | --- |
| Basic | Blinking, gaze, speech, head turns, and breathing |
| Standard | Adds separate hair locks, torso movement, accessory physics, and expression hotkeys |
| Detailed | Adds pupils, catchlights, teeth, tongue, hair tips, arm joints, and clothing physics where applicable |
| Custom | Choose a starting level and specify which parts to refine or keep |

## Artwork and image generation

If your artwork is complete, skip image generation. For a new design or missing details, the assistant checks whether ChatGPT or Gemini can generate or edit images in your session. If the required tool is unavailable, it asks which alternative you prefer. You can also take a prompt to another image tool and return the result.

In a regular chat, attach the [skill instructions](skills/live2d-creator/SKILL.md) and [production guide](skills/live2d-creator/references/production.md), both written in Traditional Chinese, and ask the assistant to work in English. A chat can help plan the layers. Exporting a working model requires file access and the relevant production tools.

## Included tools

| Tool | Requirements | Purpose |
| --- | --- | --- |
| [split.ps1](skills/live2d-creator/scripts/split.ps1) | PowerShell 7 and PhotoCraft CLI | Split PSD layers using polygons drawn for your character |
| [Export.java](skills/live2d-creator/scripts/Export.java) | PSD2Live 3.8.3 on Windows and a compatible JDK | Export a base model for further rigging in the editable project |
| [vts.py](skills/live2d-creator/scripts/vts.py) | Python 3.10+ standard library | Check file references and package the runtime assets as a ZIP |

Bring your own artwork, software, and any required service accounts. Test tracking, hotkeys, and physics in VTube Studio after packaging.