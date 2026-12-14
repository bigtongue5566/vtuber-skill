# live2D-creator

[English](README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · **日本語**

キャラクターの立ち絵、レイヤー分け済みの PSD、または文章で書いた設定から、**VTube Studio** 用の Live2D モデルを制作・改修するための Agent Skill です。AI アシスタントが、隠れた部分の描き足しからパーツ分け、モデリング、動作確認までをサポートします。個別に動かしたいパーツも指定できます。

## 4 つのモデルを試す

![クジラ娘の Nami · 龍娘の Jade · お嬢様の Aster · 猫娘の Mira](examples/quartet.webp)

| DeepSeek | ChatGPT | Claude | Gemini |
| :---: | :---: | :---: | :---: |
| クジラ娘の Nami | 龍娘の Jade | お嬢様の Aster | 猫娘の Mira |
| [ZIP を入手](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Nami-VTS.zip) | [ZIP を入手](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Jade-VTS.zip) | [ZIP を入手](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Aster-VTS.zip) | [ZIP を入手](https://raw.githubusercontent.com/bigtongue5566/live2D-creator/main/examples/Mira-VTS.zip) |

[ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) の AI 擬人化という発想から生まれた、非公式のオリジナルキャラクターです。下のアニメーションでは、書き出したモデルにスクリプトで追跡値を与え、まばたきや顔の向き、口の動きを再現しています。

ZIP を展開し、キャラクターのフォルダーを `VTube Studio_Data/StreamingAssets/Live2DModels/` の直下に置きます。Nami の場合は `Live2DModels/Nami/Nami.model3.json` があることを確認し、VTube Studio でモデルを選びます。

`1`～`7` で表情を切り替え、`8` で解除します。`9` でうなずき、`0` で首を横に振ります。表情は 4 秒後に自動で解除されます。各モデルは 15 個のメッシュで構成され、Cubism Core での動作と ZIP の内容を確認済みです。VTube Studio でのカメラ追跡とキー入力は未検証です。

## インストール

1. リポジトリの ZIP をダウンロードして展開するか、Git でクローンします。
2. [skills/live2d-creator](skills/live2d-creator) フォルダーを丸ごと、お使いの AI アシスタントのスキルディレクトリにコピーします。フォルダー名と内部構成はそのままにしてください。
3. Codex で個人用に使う場合は、`~/.agents/skills/live2d-creator/SKILL.md` があることを確認します。特定のプロジェクトだけで使う場合は、プロジェクト内の `.agents/skills/live2d-creator/SKILL.md` に配置します。新しいセッションを開き、`$live2d-creator` で呼び出します。

## 依頼の例

> $live2d-creator 添付の立ち絵から標準レベルのモデルを作ってください。眼鏡と元の肌の色はそのまま残してください。

> $live2d-creator ショートヘアのパティシエをオリジナルキャラクターとしてデザインし、Gemini で立ち絵を生成してください。詳細レベルで、特に髪の揺れと手の仕草を作り込んでください。

> $live2d-creator この PSD を使って、セーターの左右が別々に揺れて元に戻るようにしてください。既存の表情は残してください。

## 作り込みのレベル

| レベル | 動きと表現 |
| --- | --- |
| 基本 | まばたき、視線、口の開閉、顔の向き、呼吸 |
| 標準 | 髪束ごとの揺れ、顔の動きに合わせた上半身の動き、アクセサリーの揺れ、表情の切り替えキーを追加 |
| 詳細 | キャラクターに合わせて瞳孔、目のハイライト、歯、舌、毛先、腕の関節、衣装の物理演算を調整 |
| カスタム | ベースのレベルを選び、作り込む部分と現状を維持する部分を指定 |

## 立ち絵と画像生成

素材がそろっていれば、画像生成は省略できます。キャラクターデザインや描き足しが必要な場合は、現在の ChatGPT または Gemini で画像の生成・編集ができるか確認します。必要な機能が使えない場合は、代わりに使いたいツールをお尋ねします。アシスタントが用意したプロンプトを別のツールで使い、生成した画像をアップロードする方法もあります。

通常のチャットでは、繁体字中国語で書かれた[スキルの指示書](skills/live2d-creator/SKILL.md)と[制作ガイド](skills/live2d-creator/references/production.md)を添付して、パーツ分けの計画を日本語で依頼できます。実際にモデルを書き出すには、ファイルにアクセスでき、制作ツールを実行できる環境が必要です。

## 付属ツール

| ツール | 必要な環境 | 用途 |
| --- | --- | --- |
| [split.ps1](skills/live2d-creator/scripts/split.ps1) | PowerShell 7 と PhotoCraft CLI | キャラクターに合わせて指定した多角形の選択範囲で PSD のレイヤーを分割 |
| [Export.java](skills/live2d-creator/scripts/Export.java) | Windows 版 PSD2Live 3.8.3 と互換性のある JDK | ベースモデルを書き出し、編集用プロジェクトで動きを調整 |
| [vts.py](skills/live2d-creator/scripts/vts.py) | Python 3.10 以降の標準ライブラリ | ファイルの参照先を確認し、実行に必要なデータを ZIP にまとめる |

素材、ソフトウェア、必要なサービスのアカウントは各自でご用意ください。パッケージ化した後は、VTube Studio でトラッキング、ホットキー、物理演算の動作を確認してください。