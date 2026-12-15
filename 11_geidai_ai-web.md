---
title: "最終課題制作のヒント3 – MCPでAIとデザインツールをつなぐ"
date: 2026-12-15T12:00:00+09:00
categories: ["geidai-ai26"]
---

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-portfolio-page.png)

<small>今回の実習で作るポートフォリオの作例。Claude Code から Figma MCP を使って作成しました</small>

今回は、最終課題の制作のヒントの3回目として、**MCP (Model Context Protocol)** を取り上げます。MCP は、AIを外部のアプリケーションやデータにつなぐための共通の規格です。MCP を使うと、AIはチャットの画面で答えを返すだけでなく、ほかのアプリケーションを直接操作できるようになります。

第7回では、AIが書いたコードを人間がエディターにコピーして実行しました。今回は一歩進んで、AIがデザインツールの Figma を直接操作します。前半では、MCP とは何か、どのようなしくみで動いているのかを説明します。後半では、Figma の公式 MCP サーバーと Claude Code のデスクトップアプリを使って、**自分のオンラインポートフォリオ** をデザインする手順を、実際の作例とともに紹介します。

* MCP とは何か
* Figma MCP でできること
* 準備: Claude Code と Figma をつなぐ
* 実習: ポートフォリオをデザインする
* 発展: 実装して公開する
* まとめ: ポートフォリオは誰がデザインするのか

## スライド資料

* [スライド資料 (PDF)]()

## MCP とは何か

### 対話型AIの限界

ChatGPT や Claude などの対話型AIは、質問に答えたり、文章やコードを書いたりすることは得意です。しかし、それだけでは2つの限界があります。

* **知識が学習した時点で止まっている**: 自分のパソコンのファイルや、Figma のデザインの中身は知らない
* **ほかのアプリケーションを操作できない**: AIが書いたコードや提案を、人間がコピーして運ぶ必要がある

これまでも、AIをほかのアプリケーションとつなぐ試みはありました。しかし、AIのサービスごと、アプリケーションごとに、別々のつなぎ方を作る必要がありました。AIのサービスが M 種類、アプリケーションが N 種類あれば、M × N 通りのつなぎ方が必要になります。

### AIアプリケーションのための USB-C

![](https://mintcdn.com/mcp/bEUxYpZqie0DsluH/images/mcp-simple-diagram.png?fit=max&auto=format&n=bEUxYpZqie0DsluH&q=85&s=35268aa0ad50b8c385913810e7604550)

<small>画像出典: [Model Context Protocol「What is the Model Context Protocol (MCP)?」](https://modelcontextprotocol.io/docs/getting-started/intro)</small>

**MCP (Model Context Protocol)** は、この問題を解決するために作られた共通の規格です。公式サイトでは、MCP を「AIアプリケーションのための USB-C ポート」にたとえています。USB-C の規格に合わせて作られた機器なら、メーカーが違っても1本のケーブルでつながります。同じように、MCP に対応したAIアプリケーション (図の左側) と、MCP に対応したツールやデータ (図の右側) は、組み合わせを問わずにつながります。

MCP は、2024年11月に Anthropic (Claude の開発元) が発表しました。その後、OpenAI の ChatGPT、Google の Gemini、Microsoft の VS Code など、多くのAIアプリケーションが対応しました。2025年12月には、Linux Foundation のもとに設立された Agentic AI Foundation に寄贈され、特定の企業のものではない、中立な規格として運営されています。寄贈の時点で、公開されている MCP サーバーは1万を超えていました。

### ホスト、クライアント、サーバー

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/fig11-1_mcp_architecture.svg)

MCP には、3つの登場人物がいます。

* **MCP ホスト**: 人間が使うAIアプリケーション。今回は Claude Code のデスクトップアプリ
* **MCP クライアント**: ホストのなかで、サーバーとの通信を受け持つ部分。つなぐサーバーごとに1つ作られる
* **MCP サーバー**: AIに道具やデータを提供するプログラム。今回は Figma の MCP サーバー

人間が「サイトマップを作って」と言葉で依頼すると、ホストのなかのAIモデルが、どのサーバーのどの道具を使うかを考えます。そして、クライアントを通してサーバーに命令を送り、結果を受け取ります。人間は、Figma の操作方法を細かく知らなくても、言葉で依頼するだけで済みます。

### サーバーが提供するもの

MCP サーバーは、主に次の3種類のものを提供します。

| 種類 | 内容 | Figma MCP の例 |
| :--- | :--- | :--- |
| **ツール (Tools)** | AIが呼び出して実行する機能 | フレームを作る、スクリーンショットを撮る |
| **リソース (Resources)** | AIが読み取る情報 | ファイルの内容、使い方の説明 |
| **プロンプト (Prompts)** | あらかじめ用意された指示のテンプレート | デザインシステムのルールを作る指示 |

なかでも重要なのは **ツール** です。サーバーは「自分はこういうツールを持っている」という一覧をホストに伝えます。AIはその一覧を読み、依頼を達成するために必要なツールを選んで呼び出します。

### ローカルとリモート

MCP サーバーには、自分のパソコンの上で動く **ローカル** のものと、インターネットの向こうで動く **リモート** のものがあります。

* **ローカル**: 同じパソコンの上で、標準入出力 (stdio) を使って通信する。自分のファイルを扱うサーバーなど
* **リモート**: インターネットを通して、HTTP で通信する。サービスを提供する会社が運営する

今回使う Figma の MCP サーバーは、リモートのサーバーです。アドレスは `https://mcp.figma.com/mcp` です。リモートのサーバーにつなぐときは、**OAuth** というしくみで認証します。ブラウザで Figma にサインインして「アクセスを許可」を押すと、パスワードをAIに渡さずに、AIが自分の Figma のファイルを扱えるようになります。

### 安全に使うために

MCP は、AIが実際にアプリケーションを操作できるようにするしくみです。便利な反面、注意も必要です。

* **AIの操作を確認する**: Claude Code では、AIがツールを使う前に確認を求めるよう設定できる。慣れるまでは、毎回確認する設定で使う
* **信頼できるサーバーだけを使う**: 公式のサーバーなど、提供元がはっきりしているものを選ぶ
* **大事なファイルで試さない**: 最初は、新しく作ったファイルや、複製したファイルで試す
* **外から来た文章に注意する**: Web ページやファイルのなかに、AIへの指示を紛れ込ませる攻撃 (プロンプトインジェクション) がある

## Figma MCP でできること

### Figma の公式 MCP サーバー

![](https://cdn.sanity.io/images/599r6htc/regionalized/e0ba3dc919974436fcf5a83c920ebccbf45ca743-1920x1080.png?w=1200&q=70&fit=max&auto=format)

<small>画像出典: [Figma Blog「The Figma canvas is now open to agents」(2026)](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/)</small>

Figma は、公式の MCP サーバーを提供しています。はじめは、Figma のデザインを読み取ってコードにする「読む」機能が中心でした。2026年3月には、AIエージェントが Figma のキャンバスに直接デザインを描き込める「書く」機能が加わりました。上の画像は、ターミナルから「button.tsx のファイルをもとに、新しいコンポーネントを作って」と依頼し、72種類のバリエーションを持つボタンが作られた例です。

Figma の MCP サーバーには、2つの種類があります。

| | リモート版 (推奨) | デスクトップ版 |
| :--- | :--- | :--- |
| アドレス | `https://mcp.figma.com/mcp` | `http://127.0.0.1:3845/mcp` |
| 動く場所 | Figma のサーバー | 自分のパソコンの Figma アプリ |
| キャンバスへの書き込み | **できる** | できない (読み取りのみ) |
| 必要なもの | Figma のアカウント | Figma アプリと有料の席 |

今回は、Figma が推奨しているリモート版を使います。

### 読む、書く、往復する

Figma MCP のツールは、30種類以上あります。主なものを、3つの方向に分けて紹介します。

**読む (Figma → AI)**

* `get_design_context`: 選んだフレームのレイアウトや色、文字の情報を、コードの形で読み取る
* `get_screenshot`: 選んだフレームの画像を撮る
* `get_metadata`: ファイルの構造 (レイヤーの階層) を読み取る

**書く (AI → Figma)**

* `use_figma`: フレーム、テキスト、コンポーネント、変数、オートレイアウトなどを作ったり、直したりする
* `create_new_file`: 新しいデザインファイルや FigJam のボードを作る
* `generate_diagram`: FigJam に図 (フローチャートなど) を描く
* `upload_assets`: 画像を Figma のファイルに取り込む

**往復する (デザイン ⇄ コード)**

* デザインからコードへ: `get_design_context` で読み取り、HTML などに書き起こす
* コードからデザインへ: `generate_figma_design` で、ブラウザで表示している画面を Figma のレイヤーに変換する

### スキル: ツールの使い方の説明書

Figma は、MCP のツールとあわせて **スキル** も提供しています。スキルは、AIに「ツールをどう組み合わせて使えばよいか」を教える説明書です。たとえば `figma-use` というスキルには、Figma のキャンバスに正しく描き込むための注意点がまとめられています。スキルは新しい機能を追加するものではありませんが、スキルを読んだAIのほうが、失敗の少ない操作をします。Claude Code の場合、Figma に描き込む前に、AIが自分でスキルを読み込みます。

### 画像生成との違い

第4回や第9回で扱った画像生成AIは、**ピクセル** でできた画像を出力しました。画像の一部だけを直したいときは、もう一度生成し直すか、画像編集ソフトで描き直す必要があります。

Figma MCP で作ったデザインは、**編集できるレイヤー** として残ります。文字はテキストのまま、色は変数として、ボタンやカードはコンポーネントとして、オートレイアウトの設定も含めて、Figma のなかに作られます。AIが作ったものに、人間があとから自由に手を入れられること。これが、今回の方法のいちばん大きな特徴です。

## 準備: Claude Code と Figma をつなぐ

### 必要なもの

* **Claude のアカウント**: Claude Code を使うには、有料のプラン (Pro 以上) が必要
* **Claude のデスクトップアプリ**: [claude.com/download](https://claude.com/download) からダウンロード
* **Figma のアカウント**: 学生は、無料の Education プランを申請できる
* **作業用のフォルダ**: たとえば `portfolio` という名前のフォルダを作っておく
* **素材**: 作品の画像を3〜5点、プロフィールの文章、作品のタイトルと説明文。文章は、あらかじめ自分で書いておく

### Claude Code のデスクトップアプリ

Claude のデスクトップアプリには、チャットのほかに **Code** というタブがあります。これが Claude Code です。第7回で紹介したコーディングエージェントのひとつで、指定したフォルダのなかで、ファイルを作ったり、コマンドを実行したり、MCP のツールを使ったりできます。

1. デスクトップアプリを開き、サインインして、**Code** タブを選ぶ
2. 作業用のフォルダ (`portfolio`) を選んで、新しいセッションを始める
3. 入力欄の下で **権限モード** を選ぶ。最初は、AIが操作する前に毎回確認を求める設定にしておく

### Figma MCP を追加する

Figma MCP をつなぐ方法は、主に2つあります。

**方法1: Claude の設定からコネクターとして追加する**

Claude の設定の「コネクター」から Figma を探して追加し、Figma にサインインします。Claude のアカウントでサインインしていれば、追加したコネクターは Claude Code のデスクトップアプリでも使えます。画面の表示はアプリのバージョンによって変わることがあるので、見つからないときは方法2を使います。

**方法2: ターミナルからコマンドで追加する**

ターミナルで、次のコマンドを実行します。

```bash
claude mcp add --transport http --scope user figma https://mcp.figma.com/mcp
```

Claude Code の入力欄で `/mcp` と入力し、一覧から `figma` を選んで、認証 (Authenticate) を選びます。ブラウザが開くので、Figma にサインインして「アクセスを許可」を押します。「Authentication successful. Connected to figma.」と表示されれば完了です。Figma のスキルもまとめて入れたいときは、Figma のプラグイン (`claude plugin install figma@claude-plugins-official`) として追加する方法もあります。

### つながったか確かめる

つながったかどうかは、Claude Code に次のように頼んで確かめます。

```
Figma MCP の whoami ツールで、私のアカウントとプランを確認してください。
```

自分の名前、プラン (チーム)、席の種類が返ってくれば成功です。

### プランと回数の上限

Figma MCP には、1日や1か月に使える回数の上限があります。回数は、AIがツールを1回呼び出すごとに数えられます。

| 席の種類 | 使える回数 |
| :--- | :--- |
| 閲覧 (View)・コラボ (Collab) の席 | 1か月に20回まで |
| フル (Full)・Dev の席 (Professional、Education) | 1日に200回まで (1分に10回まで) |

また、キャンバスに描き込む機能は、無料の Starter プランでは使えません。Professional、Education などのプランで、ファイルを編集する権限があることが必要です。ファイルの作成 (`create_new_file`) や `whoami` など、回数に数えられないツールもあります。同じ Education プランでも、席の種類によって回数の上限が変わります。最初に `whoami` で、自分の席の種類を確かめておきましょう。

1か月に20回の席では、実習の途中で回数が足りなくなることがあります。回数を節約するために、次のことを心がけましょう。

* 1回の依頼で、1つの工程をまとめて頼む (「部品を全部作って」のように)
* 何度もスクリーンショットを撮らせない。結果は Figma の画面で自分の目で確かめる
* 細かい修正は、AIに頼まずに Figma で自分で直す

## 実習: ポートフォリオをデザインする

### 実習の流れ

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/fig11-2_portfolio_workflow.svg)

ここからは、自分のオンラインポートフォリオを、Figma MCP を使ってデザインします。実際の Web デザインの手順に沿って、5つのステップで進めます。どのステップでも、AIに頼むことと、人間が決めることがあります。

ここで紹介する作例は、架空のメディアアーティスト「木村 花 (Hana Kimura)」のポートフォリオです。作品の画像のかわりに、グラデーションの仮の画像を使っています。実習では、自分の名前、文章、作品の画像に置き換えて進めてください。

### ステップ1: サイト構成を決める

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figjam-sitemap.png)

まず、ポートフォリオにどのページが必要かを決めて、サイトマップ (サイトの構成図) を作ります。FigJam に図を描く `generate_diagram` のツールを使います。

```
ポートフォリオのサイトマップを FigJam に作ってください。
ページは、トップ、作品一覧、作品詳細 (Tidal Memory、Small Weather、Listening Stones の3つ)、
About (略歴・展示歴、ステートメント)、Contact (SNS・メール) です。
```

AIは、新しい FigJam のボードを作り、図を描きました。描かれた図は、ふつうの FigJam の図形なので、あとから手で動かしたり、付箋を足したりできます。

ここで人間が決めるのは、**何を見せるか** です。作品をいくつ載せるのか、展示歴は必要か、ブログのページは要るのか。ページの構成は、自分をどう見せたいかによって変わります。

### ステップ2: 方向性を決める (スタイルタイル)

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-style-tiles.png)

次に、デザインの方向性を決めます。ここでは、**スタイルタイル** という方法を使います。スタイルタイルは、色、書体、余白、ボタンの形などを1枚にまとめた見本です。ページ全体を作る前に、雰囲気だけを比べることができます。

```
新しい Figma のデザインファイルを作って、ポートフォリオのスタイルタイルを3案作ってください。
案A は余白を大きく使った静かな案、案B は大胆なタイポグラフィの案、
案C は作品の画像を主役にした案にしてください。
名前は Hana Kimura、肩書きはメディアアーティストです。
```

ポイントは、**わざと異なる方向性を頼む** ことです。第2回で見たように、生成AIは「平均」に引き寄せられます。「おしゃれなポートフォリオを作って」とだけ頼むと、どこかで見たことのあるテンプレートのようなデザインが返ってきがちです。方向性の違う案を並べることで、選ぶ余地が生まれます。

人間が決めるのは、**どれを選ぶか、どう組み替えるか** です。3案のどれかをそのまま選ぶ必要はありません。作例では、案A の静かな雰囲気に、案B のオレンジのアクセント色を組み合わせることにしました。

### ステップ3: 部品を作る (変数、テキストスタイル、コンポーネント)

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-variables.png)

方向性が決まったら、デザインの部品を作ります。

```
案A をもとに、アクセント色を案B のオレンジ (#FF4D2E) に変えて、
新しいページに部品を作ってください。
- 色と余白を変数にする
- 見出し、本文、キャプションなどをテキストスタイルにする
- ナビゲーション、ボタン、作品カードをコンポーネントにする
```

AIは、次のような部品を作りました。

* **変数 (Variables)**: 背景色、文字の色、アクセント色などの **色** と、小・中・大の **余白**。上の画像は、Figma の変数の画面です
* **テキストスタイル**: Display (名前)、Heading (見出し)、Body (本文)、Label、Caption
* **コンポーネント**: Nav (ナビゲーション)、Button (ボタン)、Work card (作品カード)

部品にしておくと、あとから変更するのが楽になります。たとえば、アクセント色の変数を青に変えれば、その変数を使っているボタンの色が、すべてのページで一度に変わります。人間が確かめるのは、変数やスタイルの **名前と値** が分かりやすいか、足りない部品がないかです。

### ステップ4: 画面をデザインする

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_portfolio-top-desktop.png)

部品がそろったら、画面を組み立てます。

```
作った変数とコンポーネントだけを使って、トップページを作ってください。
幅 1440px のデスクトップ版と、幅 390px のスマートフォン版の2つのフレームにしてください。
```

上の画像がデスクトップ版、下の画像がスマートフォン版です。どちらも、ステップ3で作った部品の組み合わせでできています。

<img src="https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_portfolio-top-mobile.png" width="240">

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_figma-autolayout.png)

Figma で、できあがったフレームを選んでみましょう。右側のパネルに **オートレイアウト** の設定が表示されます。要素の並ぶ向き、間隔、余白が設定されているので、文章が長くなったり、作品カードを1枚増やしたりしても、レイアウトが自動で調整されます。

作品の画像は、`use_figma` では入れられません。自分の作品の画像を入れるときは、`upload_assets` のツールを使うか、Figma に画像を直接ドラッグ&ドロップします。プロフィールや作品の説明の文章も、AIに書かせずに、自分で用意したものを入れましょう。

### ステップ5: 人間が直し、AIが読む

AIが作ったデザインは、あくまで **たたき台** です。よく見ると、直したいところが見つかります。作例では、次のような点が気になりました。

* スマートフォン版で、肩書きが「メディアアー / ティスト」と、変なところで改行されている
* 薄い灰色の文字 (#7D7A72) と背景 (#F4F1EA) のコントラスト比は約 3.8 : 1 で、小さな文字の読みやすさの目安 (4.5 : 1) に届かない
* オレンジのボタンと白い文字のコントラスト比も、約 3.3 : 1 しかない
* 作品の画像が、まだ仮のグラデーションのまま

こうした修正は、**Figma の上で自分の手で** 直します。文字の大きさを変える、改行の位置を整える、余白を詰める。手で直したほうが早いことも多く、MCP の回数の節約にもなります。

自分で直したあとは、AIに変更を読み取ってもらい、意見を聞くこともできます。

```
この Figma のフレームを読み取って、デザインの問題点を指摘してください。
文字の読みやすさ、余白、情報の優先順位の観点で見てください。ファイルは変更しないでください。
[フレームのリンク]
```

フレームのリンクは、Figma でフレームを右クリックして「選択範囲へのリンクをコピー」を選ぶと取得できます。AIの指摘をそのまま受け入れる必要はありません。指摘を参考に、もう一度自分で考えて直します。直したところから、またAIに次の作業を頼むこともできます。こうして、人間とAIのあいだを何度も往復しながら、デザインを仕上げていきます。

## 発展: 実装して公開する

### デザインをコードにする

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_html-desktop.png)

デザインが固まったら、Web ページとして実装します。Claude Code は、Figma のデザインを読み取り (`get_design_context`)、作業用のフォルダに HTML と CSS を書き出すことができます。

```
この Figma のフレームを、HTML と CSS で実装してください。
Figma の変数は CSS の変数にして、幅 767px 以下ではスマートフォン版のレイアウトにしてください。
[フレームのリンク]
```

`get_design_context` が返すのは、フレームの構造、色や余白の変数、テキストスタイル、コンポーネントの説明などです。Claude Code は、これをもとにコードを書きます。たとえば、Figma の変数は、次のような CSS の変数になります。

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

<img src="https://raw.githubusercontent.com/tado/geidai-ai/main/img/11_html-mobile.png" width="240">

できあがったページは、Claude Code のデスクトップアプリのブラウザ機能 (プレビュー) で確認できます。ブラウザの幅を狭くして、スマートフォン版のレイアウトに切り替わるかも確かめましょう。作例では、実装のときに肩書きの文字を小さくして、ステップ5で見つけた改行の問題も直しました。作品の一部に、第7回で使った p5.js のスケッチを埋め込んで、動きのあるポートフォリオにすることもできます。

### コードからデザインへ戻す

ブラウザで表示している画面を、`generate_figma_design` のツールで Figma のレイヤーに戻すこともできます。

```
ローカルサーバーでポートフォリオを表示して、その画面を新しい Figma のファイルに取り込んでください。
```

実装の途中で変わったところを、Figma のデザインと見比べることができます。デザインとコードのどちらからでも作業を始められ、行き来できることも、MCP を使う利点です。

### 公開する

完成したポートフォリオは、**GitHub Pages** を使って無料で公開できます。第3回で作った GitHub のアカウントで、リポジトリを作って HTML と CSS をアップロードし、設定の「Pages」で公開します。この作業も、Claude Code に手順を聞きながら進めることができます。

## まとめ: ポートフォリオは誰がデザインするのか

今回は、MCP を使って、AIがデザインツールの Figma を直接操作する方法を紹介しました。

* **MCP** は、AIアプリケーションとツールやデータをつなぐ共通の規格
* **Figma MCP** を使うと、AIが Figma のファイルを読み、描き込み、コードと行き来できる
* AIが作るのは、**編集できるレイヤー**。人間があとから自由に手を入れられる

作例を作ってみると、AIに任せやすいことと、人間に残ることが見えてきます。サイトマップを描く、変数やコンポーネントを整理する、デスクトップ版とスマートフォン版を作り分ける、コードに書き起こす。こうした構造を作る作業や、繰り返しの作業は、AIが得意とするところです。

一方で、何を見せるのか、どの方向性を選ぶのか、どこで改行するのか、どの言葉で自分を語るのかは、AIは決めてくれません。AIの最初の案は、どこかで見たことのある「ポートフォリオのテンプレート」に近づきがちです。第10回で見たように、生成AIは **Probable (起こりそう)** なものを作るのが得意な機械だからです。

ポートフォリオは、作品と同じように、自分を表現するものです。AIを使って作業を速くするほど、浮いた時間を「自分らしさ」を考えることに使えます。AIのたたき台を出発点に、どこから自分の手で変えていくのか。その判断のなかに、あなたのデザインがあります。

## 関連リンク

* [Model Context Protocol](https://modelcontextprotocol.io/)
* [Figma MCP Server (Figma Developer Docs)](https://developers.figma.com/docs/figma-mcp-server/)
* [Figma Help Center「Guide to the Figma MCP server」](https://help.figma.com/hc/en-us/articles/32132100833559)
* [Figma Help Center「Figma skills for MCP」](https://help.figma.com/hc/en-us/articles/39166810751895)
* [Figma for Education](https://www.figma.com/education/)
* [Claude Code](https://claude.com/product/claude-code)
* [Claude Code Docs「Connect Claude Code to tools via MCP」](https://code.claude.com/docs/en/mcp)
* [Claude Code Docs「Claude Code on desktop」](https://code.claude.com/docs/en/desktop)
* [Claude のダウンロード](https://claude.com/download)
* [GitHub Pages](https://pages.github.com/)

## 参考文献

* [Anthropic. "Introducing the Model Context Protocol."](https://www.anthropic.com/news/model-context-protocol) 2024.
* [Anthropic. "Donating the Model Context Protocol and establishing the Agentic AI Foundation."](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) 2025.
* [Linux Foundation. "Linux Foundation Announces the Formation of the Agentic AI Foundation."](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) 2025.
* [Model Context Protocol. "Architecture overview."](https://modelcontextprotocol.io/docs/learn/architecture)
* [Model Context Protocol. "Specification."](https://modelcontextprotocol.io/specification/latest)
* [Figma. "The Figma canvas is now open to agents."](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/) 2026.
* [Figma Developer Docs. "Write to canvas."](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)
* [Figma Developer Docs. "Code to canvas."](https://developers.figma.com/docs/figma-mcp-server/code-to-canvas/)
* [Figma Developer Docs. "Rate limits and access."](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)
* [W3C. "Web Content Accessibility Guidelines (WCAG) 2.2: Contrast (Minimum)."](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
