# VTuber Skill ｜ 從立繪製作 Live2D V皮

提供立繪、分層 PSD，或描述想要的角色。這個 Skill 協助 AI 助手規劃拆件、補圖、綁定和驗收，並附上 PhotoCraft 拆件、PSD2Live 初版匯出及 VTube Studio 打包工具。

## 開始使用

下載本儲存庫並解壓，將 [skills/vtuber-skill](skills/vtuber-skill) 整個子資料夾複製到支援 Agent Skills 的工具所指定的技能目錄。保留子資料夾名稱和內部結構。

使用 Codex 時，個人安裝後應看到 `~/.agents/skills/vtuber-skill/SKILL.md`。只給單一專案使用時放在該專案的 `.agents/skills/vtuber-skill/SKILL.md`。開啟新工作階段後可輸入以下任一範例。

> $vtuber-skill 用我上傳的立繪做標準版 V皮，保留眼鏡和原來的膚色。

> $vtuber-skill 幫我設計一個原創短髮甜點師，用 Gemini 生圖，做精細版，重點是頭髮和手勢。

> $vtuber-skill 升級這份 PSD。左右胸前衣片分開做物理回彈，保留既有表情。

在 ChatGPT 或 Gemini 對話中也可提供 [SKILL.md](skills/vtuber-skill/SKILL.md) 和 [製作手冊](skills/vtuber-skill/references/production.md)，請助手照內容執行。優先使用兩者實際可用的生圖能力。缺少生圖或補畫工具時，助手會詢問替代方案，也能交付提示詞讓你在其他工具產圖後回傳。已有完整素材時可以跳過生圖。

## 選擇細緻度

| 選項 | 適合的需求 |
| --- | --- |
| 基礎 | 先能眨眼、說話、轉頭與呼吸 |
| 標準 | 加上分束髮型、身體跟隨、配件與快捷表情 |
| 精細 | 加強瞳孔、眼神光、口腔、髮尾、手臂關節和衣片物理 |
| 自訂 | 指定需要升級的部位，沿用已有綁定 |

## 工具與限制

- [split.ps1](skills/vtuber-skill/scripts/split.ps1) 使用 PowerShell 7 和 PhotoCraft CLI，按每個角色專屬的多邊形計畫拆 PSD。
- [Export.java](skills/vtuber-skill/scripts/Export.java) 適用於已測試的 PSD2Live 3.8.3 Windows 版與相容 JDK，產出基礎模型。精細綁定仍需在可編輯工程中完成。
- [vts.py](skills/vtuber-skill/scripts/vts.py) 只用 Python 3.10+ 標準函式庫，檢查模型引用並打包。它不會驗證攝影機追蹤或物理效果。
- 需要能存取檔案與執行製作工具的環境才能完成模型。純對話可先完成角色設計、圖片、拆件計畫與操作指引。工具、帳號、金鑰與角色素材均由使用者自行準備。

操作範例、補畫提示詞、指令與驗收流程見[製作手冊](skills/vtuber-skill/references/production.md)。
