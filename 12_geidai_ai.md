---
marp: true
theme: tadokoro
paginate: true
---

# 最終課題制作のヒント4<br>AI Creative Future Awards 2026<br>受賞作品紹介
東京藝術大学芸術情報センター
田所 淳

---

## 今日の内容

- 最終課題の制作のヒントの4回目: **AI Creative Future Awards (AICA) 2026** の受賞作品
  - 2026年12月17日に発表。グランプリ1点とAICA賞18点
- 作品ごとに、次の3つの点を見ていく
  - どんな作品か
  - どんなAIの技術やサービスを使っているか
  - どこが評価されたか
- 使われているAIは、作者のサイト、論文、インタビュー記事などで確認できたものを紹介

---

## AI Creative Future Awards とは

![bg right:40% contain](https://aica-awards.com/images/ogp.png)

- 2025年に始まった、AIを活用した創作を対象とする日本発のアワード
- 優劣を決めることよりも、**時代をとらえ、議論し、記録する**
- 今年は、リサーチャーによる調査に加えて、作品の公募も実施
- 部門の区別はない
- 作品にとって **AIが不可欠** であることが条件

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 議論メンバー

- 清水幹太 (議長 / BASSDRUM テクニカルディレクター)
- 緒方壽人 (デザインエンジニア)
- 徳井直生 (アーティスト / AI研究者)
- 戸村朝子 (プロデューサー)
- 三宅陽一郎 (立教大学大学院 人工知能科学研究科 特任教授)
- AKI INOMATA (アーティスト)
- 土屋泰洋 (リードリサーチャー / Dentsu Lab Tokyo)
- メンバーが関わる作品の評価と投票からは、該当するメンバーを外している

<!-- _footer: '[AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 今年の評価の軸

- 一貫して評価したのは、**AIがなければつくれないもの** (議長・清水の総括より)
- 凝った映像や複雑なビジュアルは、AIで作りやすくなった
  - しかし、人間が時間をかければ、AIがなくても作れるかもしれない
- AIがあって初めて成り立つ作品に、これからの創作のヒントを探す
- 最終課題への問い: **自分の作品からAIを取り除いたら、何が残るか?**

<!-- _footer: '[AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 受賞作品と使われているAI (1)

<style scoped>table { font-size: 0.72em; }</style>

| 作品 | 形式 | 主なAIの技術・サービス |
| :--- | :--- | :--- |
| **せいせいのせんせい** (グランプリ) | 参加型パフォーマンス | 生成AIによるセリフの生成 (モデルは非公表) |
| **History LLMs** | 研究・言語モデル | 過去の文献だけで学習した自作のLLM |
| **Alignment Whack-a-Mole** | 研究論文 | GPT-4o、Gemini 2.5 Pro、DeepSeek-V3.1 |
| **Abundant Intelligences** | 共同研究 | 先住民の知にもとづくAIの研究 |
| **AIが消し去る声** | 映像 | 画像生成AIの「5本指」の問題を扱う |
| **Interview by the Gaslighter** | 映像インスタレーション | Claude Opus 4.8、Claude Code、kokoro |
| **浮遊する器官** | 無人の演劇 | Gemini |
| **エルゴノミクス胚** | パフォーマンス | リアルタイムの image to image |
| **ありうる人生たちのゲーム** | アーケードゲーム | Gemma 3 (ローカル)、画像生成モデル |

---

## 受賞作品と使われているAI (2)

<style scoped>table { font-size: 0.72em; }</style>

| 作品 | 形式 | 主なAIの技術・サービス |
| :--- | :--- | :--- |
| **Reverse Lo-fi Anime Girl** | Webゲーム | リアルタイム音楽生成AI、音楽の感情分析 |
| **WAVE** | 短編映像 | Wan2.1 ATI、ComfyUI |
| **Project LYDIA** | 楽器 | ニューラル・サンプリング (Neutone Morpho) |
| **JBL BandBox** | アンプ・スピーカー | 音源分離 (Stem AI) |
| **今日なに着た？** | 生活の道具 | Gemini による画像認識、AIコーディング |
| **Avian Visitors** | 電子ペーパーの額 | BirdNET、Gemini 2.5 Flash Image |
| **CrankGPT** | 手回しAI | Moonshine、LFM2 / Gemma 3、Piper |
| **schematik** | 開発ツール | 言葉からコードと配線図を生成 |
| **Autiverse** | 日記アプリ | GPT-4.1 mini、CLOVA |
| **ai, ai, ai** | Web・出版 | さまざまなAIを使う課題集 |

---

<!-- _class: bigtxt -->

# グランプリ

---

## 捩子ぴじん + YCAM「せいせいのせんせい」

- ロボットの「せんせい」の授業を、観客が生徒として受ける参加型パフォーマンス
- 後半は、**観客の答えをもとに、小さなロボットたちが人間の授業をもう一度演じる**

![height:390](https://www.ycam.jp/asset/image/_resize/large/event/2025/generative-sensei_1__DSC9462@2x.jpg?s=2836039)

<!-- _footer: '画像出典: [山口情報芸術センター [YCAM]「せいせいのせんせい」](https://www.ycam.jp/events/2025/generative-sensei/) (撮影: 守屋友樹)' -->

---

## 人間とAIの役割を分ける

- **使われているAI**: 生成AIによるセリフの生成
  - 前半の観客の発言の影響を受けて、ロボットたちのふるまいがリアルタイムに生成される
  - モデルやサービスの名前は公表されていない
- 前半の「せんせい」は、AIではなく **捩子が離れた場所から声を当てて操作** している
  - 自分のことをAIだと思うか、と観客に尋ねる → 逆向きのチューリングテスト
- **評価**: AIのすごさを見せつけるのではなく、**不完全さ** に注目した
  - AIが入ることで、人間どうしの関係や教育はどう変わるのか

<!-- _footer: 'artscape のレビュー: [前編](https://artscape.jp/article/60417/)、[後編](https://artscape.jp/article/60420/) / [記録映像 (Vimeo)](https://vimeo.com/1144150231)' -->

---

<!-- _class: bigtxt -->

# AIそのものを問い直す

---

## History LLMs: The Ranke Model Family

![bg right:35% contain](https://aica-awards.com/images/awards/history-llms.jpg)

- チューリッヒ大学とケルン大学の研究者による、**過去の文献だけで学習した言語モデル**
- 1913年までの文献で学習したモデルは、第一次世界大戦が起こることを知らないように作られている
- いまのAIに「1913年の人のふりをして」と頼んでも、同じことはできない
  - 戦争が起こったことを、すでに知ってしまっている

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 過去のAIの偏り、現代のAIの偏り

- 1913年のモデルに「アドルフ・ヒトラーとは誰か」と尋ねると、架空の哲学者の経歴を答える
- 女性の雇用についての質問には、当時の偏見がそのまま表れる
- **使われているAI**: ゼロから学習した大規模言語モデル
  - 公開済みのモデルは40億パラメータ。設計は Qwen3 と同じ
  - 1900年、1913年、1929年で区切った3種類
- **評価**: 大規模化を競うのとは異なる発想
  - **現代のAIもまた、いまの時代の偏りを抱えている** ことに気づかせる

<!-- _footer: '[History LLMs (GitHub)](https://github.com/history-llms/ranke)' -->

---

## Alignment Whack-a-Mole

- 「アライメントのもぐらたたき」。ストーニーブルック大学などの研究者による論文
- **ファインチューニングをすると、AIが著作権のある本を丸写しする** ことを示した

![height:390](https://aica-awards.com/images/awards/alignment-whack-a-mole.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## AIは本を覚えているのか?

- AIの開発企業の主張: モデルは学習データの複製を保存しておらず、丸写しも防いでいる
- 「あらすじを本文に書き広げる」作業を学習させると、最大で本の85〜90%を再現した
  - 村上春樹の小説だけで学習させても、関係のない30人以上の著者の本が引き出された
- **使われているAI**: GPT-4o、Gemini 2.5 Pro、DeepSeek-V3.1
  - 会社の異なる3つのモデルが、同じ本の同じ箇所を記憶していた
- **評価**: 学習データと著作権の問題を、技術を使った検証で目に見えるようにした

<!-- _footer: '[プロジェクトのサイト](https://cauchy221.github.io/Alignment-Whack-a-Mole/) / [論文 (arXiv)](https://arxiv.org/abs/2603.20957)' -->

---

## Abundant Intelligences

- **先住民の知識の体系をもとに、AIを考え直す** 国際的な共同研究
- 13の大学・研究機関と8つのコミュニティ団体。期間は6年、予算は2,800万ドル

![height:390](https://aica-awards.com/images/awards/abundant-intelligences.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 「豊かさ」のためのAI

- いまのAIは、おもに欧米の価値観にもとづいて設計されている
- 「知能とは何か」という前提から問い直す
- **使われているAI**: 地域ごとのグループ (Pod) が、それぞれに研究を進める
  - **Napi A.I.**: 学ぶ人に合わせて教え方を変える、ブラックフット語の学習ソフトウェア
  - **Niitsi'powahsin Soundscapes**: ローカルで動く音声合成などを使った、音声の記録と辞書づくり
- **評価**: 先住民の主体性を尊重しながら、「知性」の概念そのものを問い直した

<!-- _footer: '[Abundant Intelligences](https://abundant-intelligences.net/) / [研究プロジェクトの一覧](https://abundant-intelligences.net/research/)' -->

---

## 窪田望「AIが消し去る声」

- AIエンジニアが、裂手症の当事者や家族、医療従事者に話を聞いていくドキュメンタリー映像
- AIが描く手の指の数は、本当に **「エラー」** なのか?

![height:390](https://aica-awards.com/images/awards/voices-ai-overlooks.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 「正しさ」を決めているのは誰か

- 技術者たちは、5本の指を正しく描けるように、モデルを改良し続けてきた
- しかし、世界には、生まれつき指の数や形が異なる人もいる
- 対話を通して、エンジニアは、自分のなかにあった思い込みに気づいていく
- **使われているAI**: AIは、制作の道具ではなく **作品の主題**
  - 映像の制作にAIを使ったかどうかは、確認できない
- **評価**: 指の描き間違いを、社会の多数派の価値観を問い直す入り口に変えた着眼点

<!-- _footer: '[窪田望「AIが消し去る声」](https://nozomukubota.com/works/ai%E3%81%8C%E6%B6%88%E3%81%97%E5%8E%BB%E3%82%8B%E5%A3%B0/)' -->

---

<!-- _class: bigtxt -->

# AIが演じる、AIと演じる

---

## 菅実花「Interview by the Gaslighter」

- 精神的な暴力 **「ガスライティング」** の加害者の話し方をまねたAIが、作者に100の質問をする
- 見ている人が多いほど、攻撃的な質問が選ばれやすくなる

![height:390](https://aica-awards.com/images/awards/interview-by-the-gaslighter.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## AIは加害者を演じられるか

- **使われているAI**
  - **Claude Opus 4.8 / Claude Code**: 質問を生成し、インタビューを進める
  - **voicemode / kokoro**: 声でやりとりするためのツールと、音声合成のモデル
- 制作中、AIは何度もこの役を **拒否** した
- 言葉はまねできても、ふるまいまではまねできなかった
  - 作者が話し終わるのを待ち、続きは明日にすると言えば、すぐに終わりにした
- **評価**: 安全設計が、加害の構造を検証することまで妨げてしまうのではないか、という問い
  - 思いどおりにいかなかったことも含めて作品にしている

<!-- _footer: '[作者による作品解説 (note)](https://note.com/387mika/n/n89dd4c6eb740)' -->

---

## やんツー「浮遊する器官」

- 出演者は、**ドローン** と **カタパルト (投石機)** だけ。約20分の無人の演劇
- 何気ない会話がやがて口論になり、最後にカタパルトが物を投げつける

![height:390](https://aica-awards.com/images/awards/floating-organ.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 上演のたびに、台本が変わる

- **使われているAI**: Gemini
  - 約1万文字のプロンプトをもとに、毎回異なる台本を生成する
  - セリフの音声、音響、照明、ドローンの動きといった **演出の指示** も同時に生成する
- 最新の兵器と、古代の兵器の対決
  - ドローンは、実際に戦場でも使われている DJI の Mavic 3
  - 観客は、自分の姿がドローンのカメラに捉えられ、壁に映し出されるのを目にする
- **評価**: 軍事と切り離せない先端技術の一つとして、AIも例外ではないことを示した

<!-- _footer: '[BUG「やんツー個展『浮遊する器官』」(2026)](https://bug.art/exhibition/yang02-2026/)' -->

---

## 花形槙「エルゴノミクス胚」

![bg right:38% contain](https://aica-awards.com/images/awards/ergonomic-embryo.jpg)

- 椅子に「座る」のではなく、**椅子に「なる」**
- 人間工学 (エルゴノミクス) は、人間の身体に合わせて道具を設計する
  - それを反転させ、人間の身体のほうを椅子に近づけていく
- 演者のヘッドマウントディスプレイには、AIによって椅子に描き変えられていく自分の身体が映る

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 身体とAIのフィードバックループ

- 演者が姿勢を変える → AIの描く椅子が変わる → それを見て、また姿勢を変える
- **使われているAI**: リアルタイムの image to image
  - カメラで撮った演者の映像を、画像生成AIが「椅子」として描き直し続ける
  - モデルの名前は公表されていない
  - 上演の形によって、モーションキャプチャや義肢も組み合わせている
- **評価**: 人間とも椅子ともつかない、途中の状態の違和感と緊張感

<!-- _footer: '[花形槙「エルゴノミクス胚」](https://www.shinhanagata.com/ja/works/ergonomicembryo) / [artscape のレビュー](https://artscape.jp/article/55603/)' -->

---

<!-- _class: bigtxt -->

# ゲームと映像

---

## 木原共「ありうる人生たちのゲーム」

- **統計的に「いそうな誰か」の人生** を、最期まで生きるアーケードゲーム
- 国勢調査の項目を組み合わせて、いまの日本にいてもおかしくない架空の人物が作られる

![height:390](https://aica-awards.com/images/awards/game-of-possible-lives.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/) (撮影: 河内彩)' -->

---

## いまのAIを保存する

- 人生が終わると、一度だけ過去の分かれ道に戻り、選ばなかったほうの人生をたどれる
- **使われているAI**
  - **Gemma 3**: 人生の物語を、筐体のなかのコンピュータでリアルタイムに生成する
  - **ピクセルアートの画像生成モデル**: 作家の同意を得た作品だけで学習し、報酬も支払われている
- ローカルで動かせば、いまのAIを、そのまま保存しておける
  - 現在の社会の価値観や偏りを記録した **アーカイブ**
- **評価**: 言語AIを使った、新しいゲームのジャンルを切り開く可能性

<!-- _footer: '[Tomo Kihara「Game of Possible Lives」](https://www.tomokihara.com/en/game-of-possible-lives.html)' -->

---

## Qosmo「Reverse Lo-fi Anime Girl」

- 勉強用の音楽を流し続ける、有名な YouTube チャンネルのパロディ
- **女の子が集中して勉強できるように、人間が音楽を作り続ける**

![height:390](https://aica-awards.com/images/awards/reverse-lofi-anime-girl.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 遊んでいるのか、働かされているのか

- 落ちてくるプロンプトの言葉を受け止めると、流れる音楽が変わっていく
- 遊んでいるつもりで、実はAIを賢くするためのデータを提供しているだけかもしれない
- **使われているAI**
  - **リアルタイム音楽生成AI**: AICAの説明では Magenta RealTime API。公開されているコードでは、同じ Google の Lyria RealTime を呼び出している
  - **音楽の感情分析**: 生成された音楽の雰囲気を判定する
- **評価**: 配信文化をひっくり返す批評的な発想と、力の抜けたアートディレクション

<!-- _footer: '[Reverse Lo-fi Anime Girl](https://reverse-lofi.qosmo.jp/) (ブラウザで遊べる。Gemini API のキーが必要な場合がある)' -->

---

## Khaki「WAVE」

- 実写とCGと生成AIを組み合わせた短編映像 (監督: 水野正毅)
- **AIのハルシネーションを、いまの時代の新しい「ノイズ」** としてわざと起こす

[![height:390](https://img.youtube.com/vi/43h61QAXjpY/maxresdefault.jpg)](https://www.youtube.com/watch?v=43h61QAXjpY)

<!-- _footer: '画像出典: [WAVE (YouTube)](https://www.youtube.com/watch?v=43h61QAXjpY)' -->

---

## 動きを人間が細かく設計する

- **使われているAI**
  - **Wan2.1 の ATI**: Alibaba が公開している動画生成モデルの機能。軌跡を指定して動きを制御する
  - **ComfyUI**: 生成の手順を、ノードをつないで組み立てるツール。ローカル環境で使用
- 3DCGソフトの **Blender** で動きを作り、ComfyUI 用の軌跡に変換する
- 当時のモデルが一度に計算できるのは81フレームまで
  - 200フレームの映像を81フレームに縮めて生成し、元の長さに戻す
- **評価**: AIの出力に任せきりにせず、明確なディレクションと高度な技術で仕上げた

<!-- _footer: '[Real Sound「水野正毅が語る、AI時代の映像制作」(2026)](https://realsound.jp/tech/2026/07/post-2472257.html)' -->

---

<!-- _class: bigtxt -->

# 音楽の道具

---

## Roland / Neutone「Project LYDIA」

- **AIを組み込んだペダル型の音響機器**。名前は「DIY」と「AI」の並べ替え
- 入力した音を、演奏のニュアンスを残したまま、AIが学習した別の音に変換する

![height:390](https://aica-awards.com/images/awards/project-lydia.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## AIを楽器としてとらえる

- **使われているAI**: ニューラル・サンプリング
  - 音を録音して再生するのではなく、音色の特徴をAIに学習させ、演奏に合わせて鳴らす
  - Neutone の「Morpho」をもとに、遅れが少なくなるように調整
  - 自分で集めた音を使って、独自のモデルを学習させることもできる
- Raspberry Pi 5 の上で動く
- あえて未完成の試作品として公開し、音楽家の意見を聞きながら改良を続けている
- **評価**: AIを、人間の創造性を広げる **楽器** としてとらえた

<!-- _footer: '[Roland「Project LYDIA Phase II」(2026)](https://articles.roland.com/project-lydia-phase-ii-neural-sampling-evolved/) / [MusicTech](https://musictech.com/features/interviews/roland-neutone-project-lydia/)' -->

---

## JBL「BandBox」シリーズ

![bg right:45% contain](https://aica-awards.com/images/awards/jbl-bandbox.jpg)

- ギターアンプと Bluetooth スピーカーを兼ねた製品
- 好きな曲からギターだけを消して、代わりに自分が弾く
- **使われているAI**: 音源分離 (Stem AI)
  - 音楽をパートごとの音 (ステム) に分ける
  - 本体のなかで処理。ネット接続は不要
- **評価**: 演奏を代わってもらうのではなく、**人間が演奏する楽しみを広げる**

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/) / [SoundGuys の紹介記事](https://www.soundguys.com/jbl-bandbox-brings-on-device-ai-stem-separation-to-portable-amps-151740/)' -->

---

<!-- _class: bigtxt -->

# 暮らしとものづくり

---

## 閑歳孝子「今日なに着た？」

- 玄関に置いた自作の装置が全身を撮影し、**その日に着ている服を自動で記録** する
- 「今日会う人と、前回会ったときに着ていた服」を表示。記録は2,000日を超えた

![height:390](https://aica-awards.com/images/awards/outfit-camera.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## くらしの実装

- 一人ひとりの生活に合わせて、技術を組み立てる
- **使われているAI**
  - **Gemini**: 写真から服の種類と色を読み取り、手持ちの服と照らし合わせる
  - **AIコーディング** を活用して、個人で開発
- カメラと人感センサーが、人が来たことを検知する。本体は Raspberry Pi 5
- **評価**: 日々の記録から、自分の価値観の変化を発見するという着眼点
  - 自分の暮らしを自分でデザインする、新しいDIYの形

<!-- _footer: '[閑歳孝子「今日なに着た？」](https://www.kansai-takako.com/works/outfit-camera/) (しくみの図や使用技術の一覧がある)' -->

---

## Teddy Warner「Avian Visitors」

![bg right:35% contain](https://aica-awards.com/images/awards/avian-visitors.jpg)

- 窓辺のマイクが鳥の声を聞き取り、**その日に訪れた鳥たちの絵** を額縁のなかに並べる
- よく聞こえた鳥ほど、大きく描かれる
- もとは、作者がアパートのベランダのために作った、個人的なプロジェクト

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 識別するAIと、生成するAI

- **使われているAI**
  - **BirdNET** (コーネル大学): 鳴き声から鳥の種類を識別する。Raspberry Pi の上で動く
  - **Gemini 2.5 Flash Image**: 花鳥画の木版画のようなスタイルで、鳥のイラストを生成する
- 絵はその場で生成せず、あらかじめ用意しておく (333種 × 2つの姿勢 = 666枚)
  - 翼が多すぎるなど、おかしい絵が3〜5%ほどあり、点検して取り除いている
- **評価**: 身近で豊かな体験を形にした
  - 試作で終わらせず、実際に買えるようにした

<!-- _footer: '[Theodore.net「Avian Visitors」](https://theodore.net/projects/AvianVisitors) (作り方も公開されている)' -->

---

## Squeez Labs「CrankGPT」

- **手回しの発電機で動く、音声AIアシスタント**
- バッテリーも、インターネットの接続もない

![height:390](https://aica-awards.com/images/awards/crankgpt.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## AIのエネルギーを、自分の腕で支払う

- AIは大量の電力を使っているが、使っている私たちには見えない
- **使われているAI**: すべて Raspberry Pi 5 の上で動く小さなモデル
  - 音声認識: Moonshine
  - 言語モデル: LFM2 や Gemma 3 の、3.5億〜12億パラメータのもの
  - 音声合成: Piper
- 公式サイトは、テクノロジー企業の宣伝をまねた、皮肉のきいた作り
- **評価**: 見えにくい社会的なコストを、**身体で感じられるように** した

<!-- _footer: '[CrankGPT](https://crankgpt.com) / [技術解説](https://squeezlabs.github.io/handcrank/)' -->

---

## schematik

- **作りたいものを言葉で説明すると、コード、配線図、組み立ての手順が作られる** サービス
- Arduino、ESP32、Raspberry Pi Pico に対応

![height:390](https://aica-awards.com/images/awards/schematik.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 画面の外へ広がるAIコーディング

- 第7回: AIにコードを書いてもらった
  - schematik は、同じことをハードウェアへと広げたもの
- **使われているAI**: 言葉から、コード、配線図、手順を生成するAI
  - 現在のモデルは公表されていない
  - 作者が Anthropic の Claude を使って電子工作をしたことが、開発の出発点 (WIRED)
- **評価**: 部品の価格や在庫まで考えた実用性
  - 「ハードウェア開発の民主化」への期待

<!-- _footer: '[schematik](https://schematik.io) / [WIRED の紹介記事](https://www.wired.com/story/schematik-is-cursor-for-hardware-anthropic-wants-in-on-it/)' -->

---

<!-- _class: bigtxt -->

# 学びとケア

---

## Autiverse

- 自閉スペクトラム症の若者が、**その日の出来事を、AIと話しながら4コマ漫画の日記にする** アプリ
- 韓国の NAVER AI Lab などの研究者が開発

![height:390](https://aica-awards.com/images/awards/autiverse.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 問いかけて、本人の言葉を引き出す

- 「誰がいたのか」「何が起こったのか」「どう感じたのか」を、一つずつ尋ねる
- 10組の親子が2週間使った実験で、筋道の通った話を組み立てる助けになった
- **使われているAI**
  - **GPT-4.1 mini**: 質問を考え、話の足りない部分を見つけ、4コマの内容を整理する
  - **CLOVA Speech / CLOVA Voice** (NAVER): 音声認識と音声合成
  - 相手を追い詰めないように、質問のしかたをプロンプトで細かく設計
- **評価**: 答えを与えるのではなく、使う人の **主体性** を大切にする

<!-- _footer: '[Autiverse](https://naver-ai.github.io/autiverse/) / [論文 (arXiv)](https://arxiv.org/abs/2509.17466)' -->

---

## ai, ai, ai

- AIで **遊び、失敗し、いじり回す** ための「レシピ集」。20の課題をWebサイトで公開
- オランダの The Hmm と、アムステルダム応用科学大学の Responsible IT が制作

![height:390](https://aica-awards.com/images/awards/ai-ai-ai.jpg)

<!-- _footer: '画像出典: [AI Creative Future Awards](https://aica-awards.com/)' -->

---

## 遊びと失敗を、創作の方法にする

- **使われているAI**: 課題ごとに、さまざまなAIを使う
  - **自分だけの GAN を作る**: 自分で集めた画像で学習させ、結果の違いを比べる
  - **LLM との批評的な共同執筆**: 自分の言葉ではないと感じた部分を、すべて書き直す
  - **ブレインロットのキャラクターを作る**: 画像生成AIと音声合成を使う
- **評価**: 平均的で無難になりがちな生成AIに、効率よく正解を出させるのではなく、遊びや失敗、手探りの過程を創作の方法としてとらえ直した
- 最終課題のアイデアに困ったら、気になる課題を1つ試してみる

<!-- _footer: '[ai, ai, ai](https://aiaiai.art/)' -->

---

<!-- _class: bigtxt -->

# 最終課題へのヒント

---

## 受賞作品から学べる5つの考え方

- **AIの失敗を素材にする**
  - WAVE、AIが消し去る声、Interview by the Gaslighter
- **役割を分ける**: どこをAIに任せ、どこを任せないか
  - せいせいのせんせい
- **種類の違うAIを組み合わせる**: 識別するAIと、生成するAI
  - Avian Visitors
- **小さなAIを手元で動かす**: ローカルで動かすこと自体に意味がある
  - ありうる人生たちのゲーム、CrankGPT
- **自分の身近なことから始める**
  - 今日なに着た？

---

## 考えてみよう

- 気に入った作品を1つ選ぶ
- **この作品からAIを取り除いたら、何が残るか?**
- 自分の最終課題にも、同じ問いを向けてみる

---

## 参考文献

<style scoped>ul { font-size: 0.72em; }</style>

- [AI Creative Future Awards.](https://aica-awards.com/) 2026.
- [山口情報芸術センター [YCAM].「せいせいのせんせい」](https://www.ycam.jp/events/2025/generative-sensei/) 2025.
- [History LLMs. "The Ranke Model Family."](https://github.com/history-llms/ranke)
- [Liu, X. et al. "Alignment Whack-a-Mole."](https://arxiv.org/abs/2603.20957) arXiv, 2026.
- [Yang, M. et al. "Autiverse."](https://arxiv.org/abs/2509.17466) CHI '26, 2026.
- [菅実花.「【作品解説】菅実花《Interview by the Gaslighter》(2026)」](https://note.com/387mika/n/n89dd4c6eb740) note, 2026.
- [Real Sound.「水野正毅が語る、AI時代の映像制作」](https://realsound.jp/tech/2026/07/post-2472257.html) 2026.
- [Squeez Labs. "CrankGPT."](https://squeezlabs.github.io/handcrank/) 2026.
- [Warner, T. "Avian Visitors."](https://theodore.net/projects/AvianVisitors) 2026.
- [昨年の講義資料: AI Creative Future Awardsの受賞作品紹介](https://yoppa.org/geidai-ai25/18963.html) 2025.
