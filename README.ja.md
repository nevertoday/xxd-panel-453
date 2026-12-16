<div align="center">

# XXD Panel 453｜六コマ溶解

**写真の主体を単色の横帯に白抜きのシルエットで収め、コマごとに崩して幾何の面へ溶かします。**

<a href="README.md">简体中文</a> · <a href="README.en.md">English</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.ar.md">العربية</a>

</div>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 453 · 01 · 空き地の歩行者"><br><sub>01 · 空き地の歩行者</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 453 · 02 · 橋の上の後ろ姿"><br><sub>02 · 橋の上の後ろ姿</sub></td>
  </tr>
</table>

<p align="center"><sub>上が元の写真、下がこのスタイルで描き直したものです。</sub></p>

## これは何か

Claude Code や Codex などの AI エージェント向け Skill です。写真を 1 枚渡すと、Panel 453 の原文プロンプトに沿って PNG の完成作品を描きます。

- **どんな絵になるか：** 上半分は元の写真のまま、主体の正体と輪郭、姿勢、その場の光を残し、新しい文字は足しません。下半分はハイキーの冷たい灰白を地にし、左右対称に、ほぼ端まで届く鮮やかな単色の横帯を中線へ載せ、色は写真で最も目立つ色相だけを高い彩度で取り、地と強く対比させ、主体はその帯の中で白抜きの硬い平面シルエットになり、コマごとに画素が崩れて砕け、幾何学的な面へ溶けていき、画面は冷たく、距離があり、どこか不穏です。帯の左右は糸ほどの余白だけで、帯の上は空けたまま、余白は図と文字より明らかに多く、ほかの要素は縁に触れず、空いたところに飾りは置きません。帯の上下には両端揃えの小さな文字と番号が一行ずつ入り、下端中央でははみ出す交差線の枠が題を囲み、題は写真の中の具体的な物か場所から取り、その下に記録のような説明を一行添え、展示ラベルのように書き、感想は書かず、言語は問わず、中国語なら簡体字だけにします。
- **キーワード：** 単色帯の白抜きシルエット · コマごとの画素分解 · ハイキーの冷たい灰白地 · 左右対称と広い余白 · はみ出す交差線の題枠
- **作れるもの：** 上下比較（上に写真、下にデザイン）、左右比較、デザインのみ、またはスマホ／タブレット／PC／ウォッチの壁紙セット。複数選択でき、比率やピクセル数も自由です。
- **これは違う：** フィルターでもテンプレートでもありません。毎回あなたの写真から描き直し、写真 1 枚ごとに独立したタスクです。

## 3 ステップで始める

**1. インストール。** Claude Code、Codex など Skills 対応のエージェントで使えます：

```bash
npx skills add https://github.com/nevertoday/xxd-panel-453 --skill xxd-panel-453
```

インストール後、エージェントのセッションを開き直してください。このリポジトリを `git clone` して `~/.claude/skills/xxd-panel-453` または `~/.codex/skills/xxd-panel-453` にリンクしても使えます。

**2. エージェントが画像を生成できるか確認。** この Skill 自体は画像モデルを持たず、エージェントの画像生成（GPT Image 2 推奨）を使います。

- Codex は内蔵の画像生成が有効ならそのまま使えます。
- Claude Code など内蔵の画像生成がないエージェントは、OpenAI 互換の画像 API が必要です。5 分ほどで設定できます：[画像生成の設定](#画像生成の設定)。

わからなければそのまま試してください。生成できない場合は、作業を始める前に Skill が止まって知らせます。

**3. 写真を送って、ひとこと：**

> xxd-panel-453 でこの写真を 3:4 の上下比較ポスターにして、日本語のタイトルを付けて。

指示がそろっていればすぐ生成し、足りない点（レイアウト、比率、文字）は 1〜2 問ほど質問します。完成した PNG は `~/Desktop/xxd/xxd-panel-453/` の新しいフォルダに保存されます。

## 向いている写真

**向いている**

- 輪郭がはっきりしてシルエットにできる単体：人、猫、木、花瓶
- 目立つ一色がある静物や場所：果汁の瓶、一枚の葉、通路
- 主体が一つで背景を外せばよい写真：窓辺の横顔、丘の上の木

**あまり向いていない**

- 群衆、通り全体、同じ強さのものがいくつも並ぶ写真
- 細部を全部残したい、何色も使いたい、下半分も写真のままにしたい場合
- 余白に飾りを足したい、感想の一文を書きたい、中国語を繁体字にしたい場合

## サンプル

下の画像はすべて、この Skill が写真 1 枚から作った完成作品です。上下比較と左右比較では別の写真を使っています。

### 上下比較：上が写真、下がデザイン

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-01.png" alt="XXD Panel 453 · 01 · 空き地の歩行者"><br><sub>01 · 空き地の歩行者</sub></td>
    <td width="50%"><img src="./assets/examples/sample-02.png" alt="XXD Panel 453 · 02 · 橋の上の後ろ姿"><br><sub>02 · 橋の上の後ろ姿</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-03.png" alt="XXD Panel 453 · 03 · 岸辺の鷺"><br><sub>03 · 岸辺の鷺</sub></td>
    <td width="50%"><img src="./assets/examples/sample-04.png" alt="XXD Panel 453 · 04 · 雪原の狐"><br><sub>04 · 雪原の狐</sub></td>
  </tr>
</table>

<details>
<summary>さらに 16 枚を見る</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-05.png" alt="XXD Panel 453 · 05 · 丘の頂の孤木"><br><sub>05 · 丘の頂の孤木</sub></td>
    <td width="50%"><img src="./assets/examples/sample-06.png" alt="XXD Panel 453 · 06 · 湖畔の孤柳"><br><sub>06 · 湖畔の孤柳</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-07.png" alt="XXD Panel 453 · 07 · オレンジジュースのグラス"><br><sub>07 · オレンジジュースのグラス</sub></td>
    <td width="50%"><img src="./assets/examples/sample-08.png" alt="XXD Panel 453 · 08 · 木皿のレモン"><br><sub>08 · 木皿のレモン</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-09.png" alt="XXD Panel 453 · 09 · 陶製の花瓶"><br><sub>09 · 陶製の花瓶</sub></td>
    <td width="50%"><img src="./assets/examples/sample-10.png" alt="XXD Panel 453 · 10 · 空き部屋の木椅子"><br><sub>10 · 空き部屋の木椅子</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-11.png" alt="XXD Panel 453 · 11 · 真鍮の卓上灯"><br><sub>11 · 真鍮の卓上灯</sub></td>
    <td width="50%"><img src="./assets/examples/sample-12.png" alt="XXD Panel 453 · 12 · 地下の廊下"><br><sub>12 · 地下の廊下</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-13.png" alt="XXD Panel 453 · 13 · 海辺の小屋"><br><sub>13 · 海辺の小屋</sub></td>
    <td width="50%"><img src="./assets/examples/sample-14.png" alt="XXD Panel 453 · 14 · 橋の下の暗渠"><br><sub>14 · 橋の下の暗渠</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-15.png" alt="XXD Panel 453 · 15 · 赤い壁の自転車"><br><sub>15 · 赤い壁の自転車</sub></td>
    <td width="50%"><img src="./assets/examples/sample-16.png" alt="XXD Panel 453 · 16 · 霧の中の小舟"><br><sub>16 · 霧の中の小舟</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-17.png" alt="XXD Panel 453 · 17 · 雨の街灯"><br><sub>17 · 雨の街灯</sub></td>
    <td width="50%"><img src="./assets/examples/sample-18.png" alt="XXD Panel 453 · 18 · 雪原の孤木"><br><sub>18 · 雪原の孤木</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-19.png" alt="XXD Panel 453 · 19 · モンステラ"><br><sub>19 · モンステラ</sub></td>
    <td width="50%"><img src="./assets/examples/sample-20.png" alt="XXD Panel 453 · 20 · 戸棚の上のサビ猫"><br><sub>20 · 戸棚の上のサビ猫</sub></td>
  </tr>
</table>

</details>

### 左右比較：左が写真、右がデザイン

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-21.png" alt="XXD Panel 453 · 21 · 窓辺の横顔"><br><sub>21 · 窓辺の横顔</sub></td>
    <td width="50%"><img src="./assets/examples/sample-22.png" alt="XXD Panel 453 · 22 · 青い服の通行人"><br><sub>22 · 青い服の通行人</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-23.png" alt="XXD Panel 453 · 23 · 見つめる黒猫"><br><sub>23 · 見つめる黒猫</sub></td>
    <td width="50%"><img src="./assets/examples/sample-24.png" alt="XXD Panel 453 · 24 · 枝のカワセミ"><br><sub>24 · 枝のカワセミ</sub></td>
  </tr>
</table>

<details>
<summary>さらに 16 枚を見る</summary>

<table>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-25.png" alt="XXD Panel 453 · 25 · アマリリスの花"><br><sub>25 · アマリリスの花</sub></td>
    <td width="50%"><img src="./assets/examples/sample-26.png" alt="XXD Panel 453 · 26 · 窓台のサボテン"><br><sub>26 · 窓台のサボテン</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-27.png" alt="XXD Panel 453 · 27 · 脚付きのグラス"><br><sub>27 · 脚付きのグラス</sub></td>
    <td width="50%"><img src="./assets/examples/sample-28.png" alt="XXD Panel 453 · 28 · 切ったザクロ"><br><sub>28 · 切ったザクロ</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-29.png" alt="XXD Panel 453 · 29 · 鋼の蓋のやかん"><br><sub>29 · 鋼の蓋のやかん</sub></td>
    <td width="50%"><img src="./assets/examples/sample-30.png" alt="XXD Panel 453 · 30 · 壁に立てかけた箒"><br><sub>30 · 壁に立てかけた箒</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-31.png" alt="XXD Panel 453 · 31 · コンクリートの階段"><br><sub>31 · コンクリートの階段</sub></td>
    <td width="50%"><img src="./assets/examples/sample-32.png" alt="XXD Panel 453 · 32 · 石のアーチ"><br><sub>32 · 石のアーチ</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-33.png" alt="XXD Panel 453 · 33 · 青いオートバイ"><br><sub>33 · 青いオートバイ</sub></td>
    <td width="50%"><img src="./assets/examples/sample-34.png" alt="XXD Panel 453 · 34 · 路上のスケートボード"><br><sub>34 · 路上のスケートボード</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-35.png" alt="XXD Panel 453 · 35 · 霧の灯台"><br><sub>35 · 霧の灯台</sub></td>
    <td width="50%"><img src="./assets/examples/sample-36.png" alt="XXD Panel 453 · 36 · 雨の窓ガラス"><br><sub>36 · 雨の窓ガラス</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-37.png" alt="XXD Panel 453 · 37 · 真鍮のドアノブ"><br><sub>37 · 真鍮のドアノブ</sub></td>
    <td width="50%"><img src="./assets/examples/sample-38.png" alt="XXD Panel 453 · 38 · 立つ白馬"><br><sub>38 · 立つ白馬</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="./assets/examples/sample-39.png" alt="XXD Panel 453 · 39 · 黄色いカヤック"><br><sub>39 · 黄色いカヤック</sub></td>
    <td width="50%"><img src="./assets/examples/sample-40.png" alt="XXD Panel 453 · 40 · 藤かごの静物"><br><sub>40 · 藤かごの静物</sub></td>
  </tr>
</table>

</details>

## こう言えば OK

パラメータを覚える必要はありません。そのまま伝えてください：

| やりたいこと | こう言う |
|---|---|
| 上下比較 | 3:4 の上下比較にして |
| 左右比較 | 16:9 の左右比較で、左に写真 |
| デザインのみ | 写真なしでデザインだけ、9:16 縦長 |
| 壁紙セット | スマホ、タブレット、PC、ウォッチの壁紙を統一感のあるセットで |
| 複数の比率 | 同じ写真で 1:1、3:4、16:9 を 1 枚ずつ |
| 自分の文字 | タイトルは「風の通り道」、一字も変えないで |
| 文字なし | 文字は一切入れないで |
| 文字の言語 | 文字は英語で |
| フォルダごと | このフォルダの写真を全部上下比較にして |
| 前回と同じ | 前回の設定で |

コマンドラインが好みなら、パラメータは上と一対一で対応します：

```text
/xxd-panel-453 photo.jpg --mode top-bottom --size 3:4 --text prompt --locale ja-JP
/xxd-panel-453 photo.jpg --mode design-only --size 9:16 --text none
/xxd-panel-453 ./photos --mode left-right --size 16:9 --text prompt --locale en-US
```

すべてのパラメータは[パラメータ一覧](#パラメータ一覧)にあります。

## よくある質問

**元の写真は必ず入りますか？** いいえ。「デザインだけ」や壁紙なら、画面全体がデザインになります。

**文字は誰が書くのですか？** 既定では画像モデルが写真を見て書き、あなたは言語だけを選びます。自分の文字を指定すれば一字も変えずに使い、文字なしにもできます。事実に見える情報（地名、日付、数字）は、あなたが渡したものか写真に写っているものだけを使い、作りません。

**気に入らなかったら？** 「もう 1 枚」と言ってください。前の結果を直すのではなく元の写真から描き直すので、毎回違う結果になります。

**まとめて処理すると混ざりませんか？** 混ざりません。写真ごとに個別に生成し、ほかの写真の色、文字、構図を借りません。設定は一括で 1 回だけ聞きます。

**写真はどこに送られますか？** エージェントが使う画像モデルにだけ送られます。Skill はほかへアップロードせず、接続先やキーも表示しません。

**ほかの Panel との関係は？** XXD Panel は番号ごとに 1 つのスタイルで、互いに独立しています。好きなものだけ入れてかまいません。写真に合うスタイルを AI に選ばせたい、複数を比べたいときは、カタログ [xxd-panel-all](https://github.com/nevertoday/xxd-panel-all) を使ってください。

## 原文プロンプト

このスタイルは小小東が書いた[原文プロンプト](references/original-prompt/zh-CN.md)（中国語）だけで決まります。Skill はあなたが選んだレイアウト、サイズ、文字の設定を末尾に足すだけで、要約・翻訳・書き換えはしません。

参考訳（読むためのもので、画像生成には使いません）：[English](references/original-prompt/en.md) · [日本語](references/original-prompt/ja.md) · [한국어](references/original-prompt/ko.md) · [العربية](references/original-prompt/ar.md)

## 画像生成の設定

`gpt-image-2`（または互換モデル）を提供する OpenAI 互換 API とその API キーが必要です。次の手順は別の設定ファイルを作るので、Codex 本体の設定には影響しません：

```bash
mkdir -p ~/.xxd-imagegen
cat > ~/.xxd-imagegen/config.toml <<'EOF'
model_provider = "image"

[model_providers.image]
base_url = "https://api.openai.com/v1"   # または互換エンドポイント
env_key = "XXD_IMAGE_API_KEY"
EOF

# ~/.zshrc か ~/.bashrc に書き、エージェントからも読めるようにする
echo 'export XXD_IMAGEGEN_CODEX_DIR=~/.xxd-imagegen' >> ~/.zshrc
echo 'export XXD_IMAGE_API_KEY=あなたのキー' >> ~/.zshrc
```

ターミナルとエージェントを開き直してから、この Skill のフォルダで一度確認します：

```bash
python3 scripts/configured_imagegen.py probe
```

`"ok":true` なら成功です。結果は使えるかどうかだけで、接続先やキーは表示されません。Codex がすでに互換 API で画像を生成できるなら、この手順は不要です。

## パラメータ一覧

| パラメータ | 値 |
|---|---|
| `--mode` | `top-bottom` 上下比較 · `left-right` 左右比較 · `design-only` デザインのみ · `wallpaper-pack` 4 端末の壁紙；複数選択可 |
| `--size` | `auto` おすすめ · `source` 写真に合わせる · `1:1` `3:4` `4:3` `4:5` `5:4` `2:3` `3:2` `9:16` `16:9` `21:9` `5:7` `7:5` · ピクセル指定（例 `2160x3840`）；複数選択可 |
| `--text` | `prompt` 写真から書く · `exact` あなたの文字（`--copy "…"` と併用） · `none` 文字なし |
| `--locale` | 文字の言語。例：`zh-CN` `en-US` `ja-JP` `ko-KR` `ar` |
| `--wallpaper` | `linked` 統一感のあるセット · `independent` 4 枚それぞれ独立 |
| `--wallpaper-size` | 端末ごとのピクセル。例：`phone=1440x3200,desktop=3840x2160` |
| `--out` | 出力先のルートを変更（既定は `~/Desktop/xxd/xxd-panel-453/`） |
| `--prefs` | `last` 前回どおり · `edit` 前回から変更 · `new` 選び直す · `off` 今回は記録しない · `clear` 記録を消す |

- 値がそろっていれば質問せず、足りないものだけを聞きます。`photo.jpg` の代わりにフォルダを渡すと一括処理になります。
- 組み合わせは 1 枚ずつ生成します。2 モード × 3 サイズ = 6 枚で、どれも切り抜きではなくキャンバスごとに構図を組み直します。
- 比較画像は正確に 50:50 です。通常はモデルがデザイン側だけを描き、スクリプトが元の写真をそのまま隣に並べるので、境目は中央で写真も変わりません。
- ファイル名は `source-001-street-top-bottom-3x4-1152x1536.png` のような形式で、すべて 1 つのタスクフォルダに平置きされます。
- 記録するのはレイアウト、サイズ、文字の方式と言語だけで、写真、文字、キーは残しません。

<!-- xxd-readme-ads:start -->
## XXD について

XXD は Xiaoxiaodong のブランド名略称です。本プロジェクトの作成・管理：[@xiaoxiaodong01](https://x.com/xiaoxiaodong01)。

## Xiaoxiaodong マルチプラットフォーム会員 · 年額 CNY 699

> **広告表示：** 以下のQRコード、会員および有料サービスのリンクはXXDの広告情報です。スキャンや購入は任意であり、本プロジェクトの利用には影響しません。

年額会員ひとつで、**Knowledge Planet＋XXD会員プロンプトライブラリ＋すべてのGeneral Skills会員**の3つを利用できます。別々に購入する必要はありません。

<!-- xxd-panel-command-system:start -->

### Skills の連携方法

| 区分 | 含まれるもの | 役割 |
|---|---|---|
| **General** | [`xxd-panel-all`](https://github.com/xiaoxiaodong-ai/xxd-panel-all) | 利用可能な番号付きSkillsを検出し、画像・テーマ・用途から推薦し、複数スタイルや一括タスクを整理します。 |
| **Soldier** | `xxd-panel-NNN` | 各番号が固有の原文プロンプトと美学に従い、Generalから割り当てられた具体的な作業を完成させます。 |

<!-- xxd-panel-command-system:end -->

### 会員の内容

1. **WeChatでの一対一AI学習・プロジェクト相談**
   下のQRコードからXiaoxiaodongのWeChatを追加し、AI学習、ツール、実際のプロジェクトについて一対一で相談できます。代表的な質問は会員向けコンテンツに整理されます。
2. **継続更新する会員プロンプトライブラリ**
   [XXD会員プロンプトライブラリ](https://vip.xiaoxiaodong.ai/)には現在約14万件のプロンプトがあり、継続して整理・拡充しています。
3. **すべてのGeneral Skillsと利用サポート**
   ひとつの会員で全General Skillsを利用でき、使い方に困ったときは案内やQ&Aを受けられます。
4. **必要性の高い要望を優先**
   会員から寄せられた頻度と必要性の高いプロンプトやSkillsは、優先して検討・開発します。

### 開設方法

- [会員サイトから自分で開設](https://vip.xiaoxiaodong.ai/)できます。
- または下のQRコードからXiaoxiaodongのWeChatを追加し、一対一で開設サポートを受けられます。

<p align="center"><a href="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png"><img src="https://xiaoxiaodong.pages.dev/assets/wechat-qr.png" alt="Xiaoxiaodongへの連絡" width="280"></a></p>
<!-- xxd-readme-ads:end -->

## ライセンス

**非商用は無料、商用には個別の許可が必要です。** 本プロジェクト（Skill、オリジナルプロンプト、スクリプト、ドキュメント）は [PolyForm Noncommercial 1.0.0](LICENSE) で提供しています。ソースは公開していますが、OSI の定義するオープンソースではありません。

- **無料：** 個人の学習や趣味の制作。自分の写真から画像を作り、手元に残したり個人アカウントで共有したりすること（広告、案件投稿、商品紹介を除く）。LICENSE を添えた非商用の改変と再配布。
- **個人の商用には許可が必要：** 依頼を受けた有償制作、広告や商品紹介のコンテンツ、少量のグッズ販売、有料講座やコミュニティでの利用。通常は相談に応じ、作者の書面での確認を基準とします。
- **組織での利用は契約が必須：** 企業、スタジオ、MCN、ブランドなどによる商用利用すべて。社内利用や、アプリ・ウェブサイト・SaaS・API への組み込みも含みます。
- **許可しないもの：** Skill、プロンプト、サンプルの転売、改名、再パッケージしての公開。
- Xiaoxiaodong の会員には商用ライセンスは含まれません。サンプルの元写真の権利は各撮影者にあり、効果の紹介のためだけに掲載しています。

申請は Xiaoxiaodong の WeChat を追加し、「商用ライセンス」とお書きください。詳しい条件と QR コードは [商用ライセンスについて](COMMERCIAL.md)（中国語・英語）にあります。
