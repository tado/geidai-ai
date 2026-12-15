---
marp: true
theme: tadokoro
paginate: true
---

# 最終課題制作のヒント3<br>MCPでAIとデザインツールをつなぐ
東京藝術大学芸術情報センター
田所 淳

---

## 今日の内容

- 最終課題の制作のヒントの3回目: **MCP (Model Context Protocol)**
  - AIを外部のアプリケーションやデータにつなぐための共通の規格
- MCP とは何か
- Figma MCP でできること
- 準備: Claude Code と Figma をつなぐ
- 実習: 自分のオンラインポートフォリオをデザインする
- 発展: 実装して公開する

---

## AIが道具を直接操作する

![bg right:50% contain](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-portfolio-page.png)

- 第7回: AIが書いたコードを、人間がエディターにコピーして実行した
- 今回: AIがデザインツールの **Figma** を直接操作する
- Figma の公式 MCP サーバーと Claude Code のデスクトップアプリを使って、ポートフォリオをデザインする

<!-- _footer: '画像: 今回の実習の作例。Claude Code から Figma MCP を使って作成' -->

---

<!-- _class: bigtxt -->

# MCP とは何か

---

## 対話型AIの限界

- **知識が学習した時点で止まっている**
  - 自分のパソコンのファイルや、Figma のデザインの中身は知らない
- **ほかのアプリケーションを操作できない**
  - AIが書いたコードや提案を、人間がコピーして運ぶ必要がある
- これまでも、AIとアプリケーションをつなぐ試みはあった
  - しかし、AIのサービスごと、アプリケーションごとに、別々のつなぎ方が必要
  - AIのサービスが M 種類、アプリケーションが N 種類なら、M × N 通り

---

## AIアプリケーションのための USB-C

![width:1000](https://mintcdn.com/mcp/bEUxYpZqie0DsluH/images/mcp-simple-diagram.png?fit=max&auto=format&n=bEUxYpZqie0DsluH&q=85&s=35268aa0ad50b8c385913810e7604550)

- 規格に合わせて作られていれば、組み合わせを問わずにつながる

<!-- _footer: '画像出典: [Model Context Protocol「What is the Model Context Protocol (MCP)?」](https://modelcontextprotocol.io/docs/getting-started/intro)' -->

---

## MCP の歩み

- 2024年11月: Anthropic (Claude の開発元) が発表
- その後、ChatGPT、Gemini、VS Code など、多くのAIアプリケーションが対応
- 2025年12月: Linux Foundation のもとの **Agentic AI Foundation** に寄贈
  - 特定の企業のものではない、中立な規格として運営される
  - 寄贈の時点で、公開されている MCP サーバーは1万を超えていた

<!-- _footer: '[Anthropic「Introducing the Model Context Protocol」(2024)](https://www.anthropic.com/news/model-context-protocol) / [Linux Foundation (2025)](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)' -->

---

## ホスト、クライアント、サーバー

![height:440](https://raw.githubusercontent.com/tado/geidai-ai/main/img/fig11-1_mcp_architecture.svg)

---

## 3つの登場人物

- **MCP ホスト**: 人間が使うAIアプリケーション
  - 今回は Claude Code のデスクトップアプリ
- **MCP クライアント**: ホストのなかで、サーバーとの通信を受け持つ部分
  - つなぐサーバーごとに1つ作られる
- **MCP サーバー**: AIに道具やデータを提供するプログラム
  - 今回は Figma の MCP サーバー
- 人間は言葉で依頼するだけ
  - どの道具を使うかはAIが考え、クライアントを通してサーバーに命令を送る

---

## サーバーが提供するもの

| 種類 | 内容 | Figma MCP の例 |
| :--- | :--- | :--- |
| **ツール (Tools)** | AIが呼び出して実行する機能 | フレームを作る、スクリーンショットを撮る |
| **リソース (Resources)** | AIが読み取る情報 | ファイルの内容、使い方の説明 |
| **プロンプト (Prompts)** | 用意された指示のテンプレート | デザインシステムのルールを作る指示 |

- 重要なのは **ツール**
  - サーバーがツールの一覧を伝え、AIが必要なツールを選んで呼び出す

---

## ローカルとリモート

- **ローカル**: 自分のパソコンの上で動く
  - 同じパソコンの上で、標準入出力 (stdio) を使って通信する
- **リモート**: インターネットの向こうで動く
  - HTTP で通信する。サービスを提供する会社が運営する
- 今回使う Figma の MCP サーバーは **リモート**
  - アドレス: `https://mcp.figma.com/mcp`
  - **OAuth** で認証: ブラウザで Figma にサインインして「アクセスを許可」
  - パスワードをAIに渡さずに、AIが自分の Figma のファイルを扱える

---

## 安全に使うために

- **AIの操作を確認する**
  - 慣れるまでは、AIがツールを使う前に毎回確認する設定で使う
- **信頼できるサーバーだけを使う**
  - 公式のサーバーなど、提供元がはっきりしているものを選ぶ
- **大事なファイルで試さない**
  - 最初は、新しく作ったファイルや、複製したファイルで試す
- **外から来た文章に注意する**
  - Web ページやファイルに、AIへの指示を紛れ込ませる攻撃 (プロンプトインジェクション) がある

---

<!-- _class: bigtxt -->

# Figma MCP でできること

---

## Figma の公式 MCP サーバー

![height:340](https://cdn.sanity.io/images/599r6htc/regionalized/e0ba3dc919974436fcf5a83c920ebccbf45ca743-1920x1080.png?w=1200&q=70&fit=max&auto=format)

- はじめは「読む」機能が中心 → 2026年3月、キャンバスに描き込む「書く」機能が加わった

<!-- _footer: '画像出典: [Figma Blog「The Figma canvas is now open to agents」(2026)](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/)' -->

---

## リモート版とデスクトップ版

| | リモート版 (推奨) | デスクトップ版 |
| :--- | :--- | :--- |
| アドレス | `https://mcp.figma.com/mcp` | `http://127.0.0.1:3845/mcp` |
| 動く場所 | Figma のサーバー | 自分のパソコンの Figma アプリ |
| キャンバスへの書き込み | **できる** | できない (読み取りのみ) |
| 必要なもの | Figma のアカウント | Figma アプリと有料の席 |

- 今回は、Figma が推奨しているリモート版を使う

<!-- _footer: '[Figma Developer Docs「Figma MCP Server」](https://developers.figma.com/docs/figma-mcp-server/)' -->

---

## 読む、書く、往復する

- **読む (Figma → AI)**
  - `get_design_context`: レイアウト、色、文字の情報をコードの形で読み取る
  - `get_screenshot`: フレームの画像を撮る
- **書く (AI → Figma)**
  - `use_figma`: フレーム、テキスト、コンポーネント、変数などを作る・直す
  - `create_new_file`、`generate_diagram` (FigJam の図)、`upload_assets` (画像)
- **往復する (デザイン ⇄ コード)**
  - デザインからコードへ: `get_design_context` で読み取って書き起こす
  - コードからデザインへ: `generate_figma_design` でブラウザの画面をレイヤーにする

<!-- _footer: '[Figma Developer Docs「Tools and prompts」](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/)' -->

---

## スキル: ツールの使い方の説明書

- Figma は、MCP のツールとあわせて **スキル** も提供している
  - AIに「ツールをどう組み合わせて使えばよいか」を教える説明書
  - 例: `figma-use` = キャンバスに正しく描き込むための注意点
- スキルは新しい機能を追加するものではない
  - しかし、スキルを読んだAIのほうが、失敗の少ない操作をする
- Claude Code は、Figma に描き込む前に、自分でスキルを読み込む

<!-- _footer: '[Figma Help Center「Figma skills for MCP」](https://help.figma.com/hc/en-us/articles/39166810751895)' -->

---

## 画像生成との違い

- 第4回、第9回の画像生成AI: **ピクセル** でできた画像を出力する
  - 一部だけを直すには、生成し直すか、描き直すしかない
- Figma MCP: **編集できるレイヤー** として残る
  - 文字はテキストのまま、色は変数、ボタンやカードはコンポーネント
  - オートレイアウトの設定も含めて、Figma のなかに作られる
- AIが作ったものに、**人間があとから自由に手を入れられる**
  - これが、今回の方法のいちばん大きな特徴

---

<!-- _class: bigtxt -->

# 準備<br>Claude Code と Figma をつなぐ

---

## 必要なもの

- **Claude のアカウント**: Claude Code を使うには、有料のプラン (Pro 以上) が必要
- **Claude のデスクトップアプリ**: [claude.com/download](https://claude.com/download) からダウンロード
- **Figma のアカウント**: 学生は、無料の Education プランを申請できる
- **作業用のフォルダ**: たとえば `portfolio` という名前のフォルダ
- **素材**
  - 作品の画像を3〜5点
  - プロフィールの文章、作品のタイトルと説明文 (あらかじめ自分で書いておく)

---

## Claude Code のデスクトップアプリ

- デスクトップアプリの **Code** タブ = Claude Code
  - 第7回で紹介したコーディングエージェントのひとつ
  - 指定したフォルダのなかで、ファイルを作る、コマンドを実行する、MCP のツールを使う
- 使い始める手順
  1. デスクトップアプリを開き、サインインして、**Code** タブを選ぶ
  2. 作業用のフォルダ (`portfolio`) を選んで、新しいセッションを始める
  3. 入力欄の下で **権限モード** を選ぶ
     - 最初は、AIが操作する前に毎回確認を求める設定にしておく

<!-- _footer: '[Claude Code Docs「Claude Code on desktop」](https://code.claude.com/docs/en/desktop)' -->

---

## Figma MCP を追加する

- **方法1: Claude の設定からコネクターとして追加する**
  - 設定の「コネクター」から Figma を探して追加し、Figma にサインイン
  - 追加したコネクターは、Claude Code のデスクトップアプリでも使える
- **方法2: ターミナルからコマンドで追加する**

```bash
claude mcp add --transport http --scope user figma https://mcp.figma.com/mcp
```

- 入力欄で `/mcp` → `figma` → 認証 (Authenticate) → ブラウザで「アクセスを許可」
  - 「Authentication successful. Connected to figma.」と出れば完了

<!-- _footer: '[Claude Code Docs「Connect Claude Code to tools via MCP」](https://code.claude.com/docs/en/mcp) / [Figma Developer Docs「Remote server installation」](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)' -->

---

## つながったか確かめる

- Claude Code に、次のように頼む

```
Figma MCP の whoami ツールで、私のアカウントとプランを確認してください。
```

- 自分の名前、プラン (チーム)、**席の種類** が返ってくれば成功
- 席の種類によって、使える回数が変わる (次のスライド)

---

## プランと回数の上限

| 席の種類 | 使える回数 |
| :--- | :--- |
| 閲覧 (View)・コラボ (Collab) の席 | **1か月に20回まで** |
| フル (Full)・Dev の席 (Professional、Education) | 1日に200回まで (1分に10回まで) |

- ツールを1回呼び出すごとに数えられる (`create_new_file`、`whoami` などは数えない)
- キャンバスへの書き込みは、無料の Starter プランでは使えない
- 回数を節約するには
  - 1回の依頼で、1つの工程をまとめて頼む
  - 細かい修正は、AIに頼まずに Figma で自分で直す

<!-- _footer: '[Figma Developer Docs「Rate limits and access」](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)' -->

---

<!-- _class: bigtxt -->

# 実習<br>ポートフォリオをデザインする

---

## 実習の流れ

![height:450](https://raw.githubusercontent.com/tado/geidai-ai/main/img/fig11-2_portfolio_workflow.svg)

---

## 作例について

- 架空のメディアアーティスト「木村 花 (Hana Kimura)」のポートフォリオ
  - 作品の画像のかわりに、グラデーションの仮の画像を使っている
- 実習では、自分の名前、文章、作品の画像に置き換えて進める
- どのステップにも、**AIに頼むこと** と **人間が決めること** がある

---

## ステップ1: サイト構成を決める

![height:400](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figjam-sitemap.png)

- `generate_diagram` で、FigJam にサイトマップを描く

---

## ステップ1: 依頼の例

```
ポートフォリオのサイトマップを FigJam に作ってください。
ページは、トップ、作品一覧、作品詳細 (Tidal Memory、Small Weather、Listening Stones の3つ)、
About (略歴・展示歴、ステートメント)、Contact (SNS・メール) です。
```

- 描かれた図は、ふつうの FigJam の図形
  - あとから手で動かしたり、付箋を足したりできる
- 人間が決めるのは **何を見せるか**
  - 作品をいくつ載せるか、展示歴は必要か、ブログのページは要るか

---

## ステップ2: 方向性を決める (スタイルタイル)

![height:400](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-style-tiles.png)

- **スタイルタイル**: 色、書体、余白、ボタンの形などを1枚にまとめた見本

---

## ステップ2: 依頼の例

```
新しい Figma のデザインファイルを作って、ポートフォリオのスタイルタイルを3案作ってください。
案A は余白を大きく使った静かな案、案B は大胆なタイポグラフィの案、
案C は作品の画像を主役にした案にしてください。
名前は Hana Kimura、肩書きはメディアアーティストです。
```

- ポイント: **わざと異なる方向性を頼む**
  - 「おしゃれなポートフォリオを」だけでは、テンプレートのような案になりがち (第2回: 平均への引力)
- 人間が決めるのは **どれを選ぶか、どう組み替えるか**
  - 作例: 案A の静かな雰囲気 + 案B のオレンジのアクセント色

---

## ステップ3: 部品を作る

![height:400](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-variables.png)

- 色と余白を **変数 (Variables)** にする (画像は Figma の変数の画面)

---

## ステップ3: 依頼の例

```
案A をもとに、アクセント色を案B のオレンジ (#FF4D2E) に変えて、
新しいページに部品を作ってください。
- 色と余白を変数にする
- 見出し、本文、キャプションなどをテキストスタイルにする
- ナビゲーション、ボタン、作品カードをコンポーネントにする
```

- **変数**: 背景色、文字の色、アクセント色、小・中・大の余白
- **テキストスタイル**: Display、Heading、Body、Label、Caption
- **コンポーネント**: Nav、Button、Work card
- 部品にしておくと、変更が楽になる (変数の色を変えると、全ページのボタンが変わる)

---

## ステップ4: 画面をデザインする

![height:430](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_portfolio-top-desktop.png)

---

## ステップ4: 依頼の例

![bg right:22% contain](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_portfolio-top-mobile.png)

```
作った変数とコンポーネントだけを使って、
トップページを作ってください。
幅 1440px のデスクトップ版と、
幅 390px のスマートフォン版の
2つのフレームにしてください。
```

- どちらも、ステップ3の部品の組み合わせでできている
- 作品の画像は `use_figma` では入れられない
  - `upload_assets` を使うか、Figma に直接ドラッグ&ドロップ
- 文章は、AIに書かせずに自分で用意したものを入れる

---

## オートレイアウト

![height:400](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-autolayout.png)

- 並ぶ向き、間隔、余白が設定されている → 文章や作品が増えても自動で調整される

---

## ステップ5: 人間が直す

- AIが作ったデザインは、あくまで **たたき台**
- 作例で気になった点
  - スマートフォン版で、肩書きが「メディアアー / ティスト」と変なところで改行
  - 薄い灰色の文字 (#7D7A72) と背景 (#F4F1EA) のコントラスト比が約 3.8 : 1
    - 小さな文字の読みやすさの目安 (4.5 : 1) に届かない
  - オレンジのボタンと白い文字のコントラスト比も、約 3.3 : 1
  - 作品の画像が、まだ仮のグラデーションのまま
- こうした修正は、**Figma の上で自分の手で** 直す
  - 手で直したほうが早いことも多く、回数の節約にもなる

<!-- _footer: '[W3C「Understanding Success Criterion 1.4.3: Contrast (Minimum)」](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)' -->

---

## ステップ5: AIに読んでもらう

```
この Figma のフレームを読み取って、デザインの問題点を指摘してください。
文字の読みやすさ、余白、情報の優先順位の観点で見てください。ファイルは変更しないでください。
[フレームのリンク]
```

- フレームのリンク: フレームを右クリック →「選択範囲へのリンクをコピー」
- AIの指摘を、そのまま受け入れる必要はない
  - 指摘を参考に、もう一度自分で考えて直す
- 直したところから、またAIに次の作業を頼める
  - 人間とAIのあいだを何度も往復しながら、デザインを仕上げる

---

<!-- _class: bigtxt -->

# 発展<br>実装して公開する

---

## デザインをコードにする

![bg right:45% contain](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_html-desktop.png)

```
この Figma のフレームを、HTML と CSS で
実装してください。Figma の変数は CSS の
変数にして、幅 767px 以下ではスマートフォン版
のレイアウトにしてください。
[フレームのリンク]
```

- `get_design_context` で、構造、変数、テキストスタイル、コンポーネントの説明を読み取る
- 作業用のフォルダに HTML と CSS を書き出す

---

## Figma の変数が CSS の変数になる

<style scoped>pre { font-size: 0.8em; }</style>

![bg right:22% contain](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_html-mobile.png)

```css
:root {
  --color-background: #f4f1ea;
  --color-text: #22211f;
  --color-text-sub: #7d7a72;
  --color-accent: #ff4d2e;
  --space-s: 8px;
  --space-m: 24px;
  --space-l: 64px;
}
```

- Claude Code のプレビューで、幅を狭くしてスマートフォン版も確かめる
- 作例では、実装のときに肩書きの改行の問題も直した
- p5.js のスケッチを埋め込んで、動きのあるポートフォリオにもできる

---

## コードからデザインへ戻す

```
ローカルサーバーでポートフォリオを表示して、
その画面を新しい Figma のファイルに取り込んでください。
```

- `generate_figma_design`: ブラウザで表示している画面を Figma のレイヤーに変換する
- 実装の途中で変わったところを、Figma のデザインと見比べられる
- デザインとコードのどちらからでも作業を始められ、行き来できる

<!-- _footer: '[Figma Developer Docs「Code to canvas」](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/)' -->

---

## 公開する

- **GitHub Pages** を使うと、無料で公開できる
  1. 第3回で作った GitHub のアカウントで、リポジトリを作る
  2. HTML と CSS をアップロードする
  3. リポジトリの設定の「Pages」で公開する
- この作業も、Claude Code に手順を聞きながら進められる

<!-- _footer: '[GitHub Pages](https://pages.github.com/)' -->

---

## 参考文献

<style scoped>ul { font-size: 0.72em; }</style>

- [Anthropic. "Introducing the Model Context Protocol."](https://www.anthropic.com/news/model-context-protocol) 2024.
- [Anthropic. "Donating the Model Context Protocol and establishing the Agentic AI Foundation."](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) 2025.
- [Linux Foundation. "Linux Foundation Announces the Formation of the Agentic AI Foundation."](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) 2025.
- [Model Context Protocol. "Architecture overview."](https://modelcontextprotocol.io/docs/learn/architecture)
- [Model Context Protocol. "Specification."](https://modelcontextprotocol.io/specification/latest)
- [Figma. "The Figma canvas is now open to agents."](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/) 2026.
- [Figma Developer Docs. "Write to canvas."](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)
- [Figma Developer Docs. "Code to canvas."](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/)
- [Figma Developer Docs. "Rate limits and access."](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
- [Claude Code Docs. "Connect Claude Code to tools via MCP."](https://code.claude.com/docs/en/mcp)
- [W3C. "Web Content Accessibility Guidelines (WCAG) 2.2: Contrast (Minimum)."](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
