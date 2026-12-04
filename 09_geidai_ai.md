---
marp: true
theme: tadokoro
paginate: true
---

# 最終課題制作のヒント1<br>画像生成: 生成コレクション / 合成的分類学 / ポスト・フォトグラフィー
東京藝術大学芸術情報センター
田所 淳

---

## 今日の内容

- 最終課題の制作のヒントになる作品を紹介していく (今回はその1回目)
  - 第6回で構想した作品を形にしていくための手がかりに
- 今回は、画像生成AIを使った作品
  - はじめに: GAN と拡散モデル
  - GAN の時代の作品
  - 合成的分類学: 存在しない生き物や自然を分類し、体系として描き出す
  - ポスト・フォトグラフィー: 存在しない過去の写真や、撮られなかった歴史の場面を生成する
- 昨年度の事例に加えて、2025〜2026年の新しい作品や展覧会も紹介

---

<!-- _class: bigtxt -->

# はじめに: GAN と拡散モデル

---

## GAN (敵対的生成ネットワーク)

- **GAN (Generative Adversarial Networks)**: 2014年に発表された画像生成のしくみ
- 2つのニューラルネットワークを組み合わせる
  - **生成器 (Generator)**: 本物に似せた、偽物の画像を作る
  - **識別器 (Discriminator)**: 学習データの本物か、生成器が作った偽物かを見分ける
- 生成器はだまそうとし、識別器は見破ろうとする → 競い合いをくり返して、本物と見分けのつかない画像に
- DCGAN (2015)、CycleGAN (写真を絵画風に、馬をシマウマに)、StyleGAN (実在しない人の顔) など
- 一つの種類の画像 (顔、花びら、貝殻など) を集中して学習させるのが得意
  - 言葉の指示で、生成する画像を自由に変えるのは苦手

<!-- _footer: '[スタビジ「GAN (敵対的生成ネットワーク) についてわかりやすく5分で解説!」](https://toukei-lab.com/gan)' -->

---

## 拡散モデル (Diffusion Model)

- 現在の画像生成AIの主流: Stable Diffusion、DALL·E、Imagen など
- 考え方はとてもシンプル
  - **ノイズを加える**: 画像に少しずつランダムなノイズを加え、最後には完全なノイズ (砂嵐) にする
  - **ノイズを取り除く**: 逆に、ノイズを少しずつ取り除いて、もとの画像に戻す方法を学習する
- 生成するときは、完全なノイズから出発して、少しずつノイズを取り除いていく
  - CLIP などを使って、言葉 (プロンプト) でノイズの取り除き方を導く
  - Stable Diffusion は、画像を潜在空間に圧縮してから処理し、計算量を減らす
- GAN より多様な画像を生成でき、言葉からあらゆる種類の画像を作れる

<!-- _footer: '[スタビジ「画像生成AIで頻出の拡散モデルについて分かりやすく解説!」](https://toukei-lab.com/diffusion-model)' -->

---

## 2つのしくみと作品

- GAN の時代の作品
  - 作家が自分で集めた一つの種類の画像を学習させる
  - その種類の画像を、無限に生み出す
- 拡散モデルの時代の作品
  - 言葉で指示しながら、あらゆる種類の画像を生成する
  - 存在しない過去の写真や歴史の場面まで、本物の写真と見分けのつかない画像を描き出す
- ただし、しくみと作品のテーマは一対一ではない
  - 存在しない生き物を分類する「合成的分類学」は、GAN の時代に始まり、拡散モデルの時代にも続く
- どのしくみを使っているかにも注意しながら、作品を見ていく

---

<!-- _class: bigtxt -->

# GAN の時代の作品

---

## Gene Kogan「A Book from the Sky 天书」(2015)

- 手書きの漢字のデータベースで学習させた **DCGAN** で、存在しない漢字を大量に生成
- どれも漢字らしい形をしているが、どれも読めない

![height:280](https://genekogan.com/images/a-book-from-the-sky/banner.png)

<!-- _footer: '画像出典: [Gene Kogan「A Book from the Sky」](https://genekogan.com/works/a-book-from-the-sky)' -->

---

## 人間が彫った「読めない文字」から、AIが生んだ「読めない文字」へ

- DCGAN: 畳み込みニューラルネットワークを使った GAN
  - 2015年11月の Radford、Metz、Chintala の論文にもとづく
  - Kogan は Radford が公開したコードを使用
- タイトルの由来: 徐冰 (Xu Bing)『天書 (A Book from the Sky)』(1988)
  - 宋や明の時代の印刷物の書体にならって、約4,000の架空の文字を木版に彫った
  - 誰にも読めない本
- 人間が一文字ずつ彫った「読めない文字」を、AIが学習から生み出した

<!-- _footer: '[Gene Kogan「A Book from the Sky」](https://genekogan.com/works/a-book-from-the-sky)' -->

---

## Sarah Meyohas「Infinite Petals」(2017)

- **10万枚のバラの花びらの写真** で GAN を学習させ、新しい花びらを無限に生成
- GAN がまだ初期の段階にあった2017年の作品

![height:280](https://artlogic-res.cloudinary.com/w_2400,c_limit,f_auto,fl_lossy,q_auto/ws-artlogicwebsite0280/usr/library/images/main/feature_panels/198/frame034722.png)

<!-- _footer: '画像出典: [Sarah Meyohas「Infinite Petals」](https://sarahmeyohas.com/infinite-petals)' -->

---

## データを集める行為が作品になる

- 学習データは、前のプロジェクト「Cloud of Petals」で作られた
- ニュージャージー州の旧ベル研究所の建物に16人の男性が集まる
  - トランジスタや太陽電池、多くのプログラミング言語が生まれた場所
  - バラの花を一つずつ開いて花びらを摘み、撮影し、サーバーにアップロード
- Meyohas は、この人間の手による作業そのものを、一種の「アルゴリズム」として設計
- 作業した人々は、最も美しいと思ったバラから花びらを1枚ずつ選んでプレス
  - 3,291枚の花びらが実物として保存された

<!-- _footer: '[Sarah Meyohas「Infinite Petals」](https://sarahmeyohas.com/infinite-petals)' -->

---

## Anna Ridler「The Shell Record」(2021)

- 第4回「Mosaic Virus」、第5回のタイムラインでも紹介した Anna Ridler の作品
- ロンドンのテムズ川の岸辺で集めた **貝殻のデータセット** と、それで学習させた GAN の映像作品

![height:260](https://raw.githubusercontent.com/tado/geidai-ai/main/img/05_timeline/the-shell-record-by-anna-ridler-ce58cdc3b3.jpg)

<!-- _footer: '画像出典: [Le Random「The Living Timeline」](https://timeline.lerandom.art/m/the-shell-record-by-anna-ridler)' -->

---

## 貝殻の記録

- 貝殻は、最も古い通貨の一つとして、価値を蓄える手段に使われてきた
  - 収集、価値、交換についての考えを探る
- 最終氷期の終わりから川にいた貝は、いまでは希少になり、外来種に置き換えられつつある
  - やがて地層のなかで化石となり、人新世の時代を示す目印に
- この時点のテムズ川の貝殻の記録として、ブロックチェーンにも書き込まれた

<!-- _footer: '[Digital Art Museum「Anna Ridler: The Shell Record」](https://dam.org/museum/artists_ui/artists/ridler-anna/the-shell-record)' -->

---

## 参考: いま GAN を使う意味

- GAN のしくみ: 第4回「競い合って描く: GAN」
- 現在は拡散モデルが主流になり、GAN が画像生成に使われることは少なくなった
- それでも、GAN の時代ならではの作り方が見えてくる
  - Meyohas と Ridler: **作家自身が集めた、比較的小さな学習データ**
  - 学習データが作家の手から生まれているので、生成された画像も、その作家の世界の外には出ていかない
- 誰もが同じ巨大なモデルを使う時代に、自分で集めたデータで学習させることは、作品の個性を生み出すひとつの方法

---

<!-- _class: bigtxt -->

# 合成的分類学<br>AIによる世界構築

---

## 「サーフィン」から「世界構築」へ

- GAN の時代: 潜在空間 (学習した画像の特徴を表す数値の空間) をあてもなく漂う「サーフィン」
- 首尾一貫した **世界を構築する** 方向へ
  - 一枚の画像ではなく、存在しない生き物の分類体系や、存在しない自然の記録を作り上げる
- この流れは、拡散モデルが広まる前の GAN の時代に始まった
  - Sofia Crespo: 2018年ごろから、GAN や CNN で存在しない生き物を生み出す
  - 拡散モデルの時代: Refik Anadol「Large Nature Model」など、自然の画像で調整した大規模なモデル
- アーティストは、AIを使う「デジタル博物学者」
  - モデルの潜在空間にだけ生息する新種を発見し、分類する

---

## Sofia Crespo「Artificial Natural History」(2020)

- アルゼンチン出身、リスボンを拠点とするアーティスト
- 18〜19世紀の博物図譜の美学とAIを組み合わせ、生物学的にはありえない「キメラ」や「新種」を描き出す

![height:270](https://sofiacrespo.com/wp-content/uploads/2024/08/SOFIA-CRESPO-2020-Artificial-Natural-History-fish_7612-1536x971.jpg)

<!-- _footer: '画像出典: [Sofia Crespo「Artificial Natural History」](https://sofiacrespo.com/artificial-natural-history/)' -->

---

## 拡散モデル以前の「新種」から、生態系へ

- 「Artificial Natural History」は、拡散モデルが広まる前の2020年に始まった作品
  - 作家のサイトでは、技法として CNN (畳み込みニューラルネットワーク) を挙げている
- 「Neural Zoo」(2018-) 以来、自然の画像で学習させたニューラルネットワークで、存在しない生き物を生み出してきた
  - 「Critically Extant」(2021-2022): 約300万枚の自然の画像と約1万種の説明で学習させた GAN で、絶滅危惧種の姿を生成
- その後は、海洋のデータを使った3次元のモデルや、人工生命のシミュレーションなど、平面の画像をこえて、生態系そのものを構築する方向へ

<!-- _footer: '[Sofia Crespo「Artificial Natural History」](https://sofiacrespo.com/artificial-natural-history/) / [NVIDIA Blog (Critically Extant)](https://blogs.nvidia.com/blog/2022/05/12/ai-art-times-square-endangered-species/)' -->

---

## Entangled Others (Sofia Crespo & Feileacan McCormick)

- Crespo と Feileacan McCormick のアーティスト・デュオ
- テーマは「もつれあい (entanglement)」
  - 人間、人間以外の生き物、機械が、切り離せない形で結びついている

![height:250](https://entangledothers.studio/wp-content/uploads/2023/10/self-contained-009.x-11-4096x2731.jpg)

<!-- _footer: '画像出典: [Entangled Others「Self-Contained」](https://entangledothers.studio/self-contained/)' -->

---

## Entangled Others の主な作品

- 「Beneath the Neural Waves」(2020-2022)
  - サンゴ礁のデータセットで学習させた 3D GAN や CNN で3次元のモデルを生成し、デジタルの生態系を作る
- 「Sediment Nodes」(2022-2023)
  - 生態系の要素のつながりを、堆積物の層のように描き出す
- 「Self-Contained」(2023-2024)
  - 画像をAIが扱える形に変換する過程を DNA の突然変異になぞらえる
  - ニューラルネットワークと人工生命 (a-life) のシミュレーションで、画像どうしを「交配」させたり「接ぎ木」したりして、視覚情報の進化をたどる
- 「Liquid Strata」(2024)
  - 人工生命 (a-life) のシミュレーションで、深海に降り積もる有機物の粒「マリンスノー」の現象を可視化する

<!-- _footer: '[Beneath the Neural Waves](https://entangledothers.studio/beneath-the-neural-waves/) / [Sediment Nodes](https://entangledothers.studio/sediment-nodes/) / [Self-Contained](https://entangledothers.studio/self-contained/) / [Liquid Strata](https://entangledothers.studio/liquid-strata/)' -->

---

## 「Synthetic Natures もつれあう世界: AIと生命の現在地」(2025)

- 2025年10月4日〜12月7日、東京・銀座のシャネル・ネクサス・ホール
- Sofia Crespo と Entangled Others の展覧会 (アーティスティック・ディレクション: 長谷川祐子、キュレーション: 三宅敦大)

![height:250](https://tab-prod-public.s3.ap-northeast-1.amazonaws.com/asset_files/transferred/images.ctfassets.net/j05yk38inose/4sCni8A6b4z6Pmj0RPpHNq/e224351ac87105246b5488b990ecf1e2/chanel-04.jpg?w=1200)

<!-- _footer: '画像出典: [Tokyo Art Beat「Synthetic Natures もつれあう世界: AIと生命の現在地」展レポート](https://www.tokyoartbeat.com/articles/-/synthetic-natures-chanel-nexus-hall-report-202510)' -->

---

## 見覚えがあるのに、誰も見たことのない形

- 新旧の4つのシリーズを、映像、彫刻、デジタル・インスタレーションで紹介
- 昆虫の羽、植物の胞子、深海のクラゲのように、見覚えがあるのに誰も見たことのない形を、画像生成AIで生み出す
- 深海の生き物なのか、架空の存在なのか、見分けのつかない生命の姿
- 日本で、合成的分類学の作品をまとめて見ることのできた機会

<!-- _footer: '[Tokyo Art Beat「Synthetic Natures」](https://www.tokyoartbeat.com/events/-/Synthetic-Natures/B5743-B61/2025-10-04)' -->

---

## Refik Anadol「Large Nature Model」(2024)

- 第4回・第5回で紹介した Refik Anadol
- 自然だけを学習した、オープンソースの生成AIモデル **Large Nature Model (LNM)**

![height:260](https://refikanadol.com/wp-content/uploads/2024/09/2024_UN_Stills_3.0001UN_RAS_Press-2400x1350.jpeg)

<!-- _footer: '画像出典: [Refik Anadol Studio「Large Nature Model」](https://refikanadol.com/works/un-2024/)' -->

---

## 失われていく自然の「生きたアーカイブ」

- ナショナル ジオグラフィックやスミソニアン博物館などから提供された、1億枚以上の自然の画像で学習
  - サンゴ礁、熱帯雨林、氷河など
  - Anadol は、これらの画像を「倫理的に調達した」と説明
  - Getty Images が NVIDIA の Edify で作った画像生成の基盤モデルを、自然の画像で調整 (NVIDIA による)
- 気候変動によって、こうした生態系は失われつつある
  - モデルを、失われていく自然を記録する **「生きたアーカイブ (Living Archive)」** として位置づける
- 2026年6月開館の DATALAND (第4回) の最初の展覧会「Machine Dreams: Rainforest」も、熱帯雨林がテーマ

<!-- _footer: '[Refik Anadol Studio「Large Nature Model」](https://refikanadol.com/works/un-2024/)' -->

---

## Lisa Oppenheim「Mlle Steichen」(2024-)

- ニューヨークを拠点に、写真の歴史を素材にした作品を作るアーティスト
- 機械学習で、写真家エドワード・スタイケンにまつわる **絶滅したアイリス** の画像を生成

![height:250](https://images.e-flux.com/test/19c8483c-c414-4b8a-b7a6-d34e805f7872?width=1200&height=630)

<!-- _footer: '画像出典: Lisa Oppenheim「Mlle Steichen, Version XXII」(2024), [e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography)' -->

---

## 写真にも残らなかった花

- 20世紀を代表する写真家エドワード・スタイケン (Edward Steichen)
  - 植物の品種改良にも熱心で、スタイケンの名前を冠したアイリスの品種もあった
  - その品種は、いまでは失われている
- 生成した画像を、写真の古い技法ダイ・トランスファー・プリントで印刷
- 写真家が育て、写真にも残らなかった花を、AIが「ありえたかもしれない姿」として描き出す
- 合成的分類学の手法が、写真の歴史と結びついた例

<!-- _footer: '[e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography)' -->

---

## Joan Fontcuberta「Fauna」(1987) から AI へ

- スペインの写真家。AIが登場するずっと前から、写真で「存在しない生き物の記録」を作ってきた
- 「Fauna」(1987, Pere Formiguera と共同)
  - 架空の動物学者が残したとされる、存在しない動物の写真、標本、フィールドノートのアーカイブ
  - 博物館の展示の形で発表
  - 写真や標本という「証拠」の形式が、どれほど人を信じさせるかを問う
- 近年: アナログの写真とAIで生成した画像を並べ、自然と合成を見分けられるかを問う
  - 「Corallium cancrorum」(2023) など
- 合成的分類学の作品を見るときに、「Fauna」の問いはいまも有効

<!-- _footer: '[Rice University「Beyond the lens」](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai)' -->

---

<!-- _class: bigtxt -->

# 合成された歴史と<br>ポスト・フォトグラフィー

---

## ポスト・フォトグラフィーとは

- 写真は長く、「そこに実際にあったもの」の記録だと考えられてきた
- 画像生成AIは、写真のように見えるけれど、何も記録していない画像を作り出す
- 写真のあとに現れた、こうした画像のあり方 = **ポスト・フォトグラフィー**
- 失われた歴史を再構成したり、存在しない過去を描き出したりする作品


---

## 参考: AI以前からのポスト・フォトグラフィー

- AI Edition Berlin の記事 (2026): ポスト・フォトグラフィーは「スタイルではなく、状況 (condition)」
- **Andreas Müller-Pohle**「Digital Scores」(1995): 世界最初の写真 (ニエプス) をデジタルのデータに変換
- **Thomas Ruff**「jpeg」(2004-): ネットの画像を、圧縮の乱れが見えるほど拡大
- **Penelope Umbrico**「Suns (From Sunsets) from Flickr」(2006-): Flickr の大量の夕日の写真を並べる
- **Mishka Henner**「No Man's Land」(2011-): Google ストリートビューから写真を「選ぶ」
- **Hito Steyerl**「In Defense of the Poor Image」(2009): ネットを流通する低解像度の画像を論じる
- **Harun Farocki**「Eye/Machine」(2001-2003): 機械が機械のために作る「オペレーショナル・イメージ」

<!-- _footer: '[AI Edition Berlin「12 Best Contemporary Postphotography Artists」](https://ai-edition-berlin.myshopify.com/blogs/news/best-contemporary-postphotography-artists)' -->

---

## Egor Kraft「Content Aware Studies」(2017-)

- 失われた歴史の断片を、機械学習と生成AIで再構築する「準考古学的な探査」
- 古代ギリシャやローマの彫像やフリーズの3Dスキャン数千点で学習し、欠けた部分を生成

![height:250](https://kraft.studio/wp-content/uploads/2023/04/CAS_alexanderlevy_2019_TGood_B007.webp)

<!-- _footer: '画像出典: [Egor Kraft「Content Aware Studies」](https://kraft.studio/cas/)' -->

---

## 生成した欠片を、実物にする

- GAN などのモデルに、彫像やフリーズ (建物の帯状の浮き彫り) の欠けた部分を生成させる
- 結果を、3Dプリントや機械による彫刻で実物にする
- 大理石やポリアミドの彫刻、機械学習のアルゴリズム、独自のソフトウェアとデータセットを組み合わせた、複数の画面の映像インスタレーション

<!-- _footer: '[Egor Kraft「Content Aware Studies」](https://kraft.studio/cas/)' -->


---

## Trevor Paglen「Adversarially Evolved Hallucinations」(2017-)

- 監視技術や、AIの学習データを問うアーティスト (第5回「HOW TO SEE LIKE A MACHINE」)
- 「非合理的な」ものから自分で学習データを作り、AIが「見た」画像を GAN で生成

![height:250](https://paglen.studio/wp-content/uploads/2020/06/Paglen-Highway_of_Death-Corpus-2017-1024x820.jpg)

<!-- _footer: '画像出典: Trevor Paglen「Highway of Death (Corpus: The Aftermath of the First Smart War)」(2017), [paglen.studio](https://paglen.studio/2020/04/09/hallucinations/)' -->

---

## 機械が見る「幻覚」

- 画像認識のAIは、「フォーク」「スプーン」のように分類された大量の画像で、物を見分けることを学ぶ
- Paglen は、文学、哲学、民間の言い伝え、歴史などから、自分で学習データを作った
  - 「Interpretations of Dreams (夢判断)」: フロイトの精神分析の象徴だけを見るAI
  - 「Omens and Portents (凶兆)」: 彗星や日食のような不吉な前兆だけを見るAI
- AIがそれらを「見た」と判断する画像を GAN で生成し、**「幻覚 (Hallucination)」** と名づけた
- 2017年、ニューヨークの Metro Pictures の個展「A Study of Invisible Images」で発表
- 写真のように見えるが、機械が世界をどう分類して見ているのかを映し出す

<!-- _footer: '[Trevor Paglen「Hallucinations」](https://paglen.studio/2020/04/09/hallucinations/)' -->

---

## Grégory Chatonsky「The Dream of Stones」(2024)

- サウジアラビアのアルウラ (AlUla) の砂漠で自分が撮影した写真で、AIのモデルを追加学習 (ファインチューニング)
- 岩が電子機器のように侵食され、植物が石になる、鉱物と植物と技術が溶け合った風景

![height:250](https://chatonsky.net/folio/wp-content/uploads/2024/02/ds-_Page8.png)

<!-- _footer: '画像出典: [Grégory Chatonsky「The Dream of Stones」](https://chatonsky.net/dream-stones-book/)' -->

---

## Roope Rainisto「Life in West America」(2023)

- アメリカの土地や理想、人々の物語を探る、ポスト・フォトグラフィーの作品集
- 自分の写真や、ヴィンテージのストリート写真の美学を学習させたモデルで生成

![height:260](https://www.rooperainisto.com/liwa/assets/e71adf938e9f7ebbef99ed76.png)

<!-- _footer: '画像出典: [Roope Rainisto「Life in West America」](https://lifeinwestamerica.com/)' -->

---

## 集合的な記憶のなかの「アメリカ西部」

- 1960年代のコダクロームのスライドのように見える
  - 人々の顔はわずかにゆがみ、看板の文字は読めない
  - それでも、その場の「雰囲気」は見事に再現されている
- 描かれているのは、現実の記録ではなく、私たちの集合的な記憶のなかにある「アメリカ西部」のイメージ
- 第2回の「平均への引力」を、あえて作品の主題にしている

<!-- _footer: '[Roope Rainisto「Life in West America」](https://lifeinwestamerica.com/)' -->


---

## Boris Eldagsen「PSEUDOMNESIA」(2022-)

- 第2回で紹介した、ソニー・ワールド・フォトグラフィー・アワードの受賞を辞退した「The Electrician」を含むシリーズ
- タイトルは「偽りの記憶」を意味する言葉。昔の家族写真のような、古いモノクロ写真の見た目

![height:250](https://www.eldagsen.com/wp-content/uploads/2022/12/eldagsen_THEELECTRICIAN-703x700.jpg)

<!-- _footer: '画像出典: Boris Eldagsen「PSEUDOMNESIA: The Electrician」, [eldagsen.com](https://www.eldagsen.com/sony-world-photography-awards-2023/)' -->

---

## 写真の約束事をまねる

- AIで作ったことの驚きに頼らない
- 写真の視覚的な約束事を見事にまねることで、境目をあいまいにする
  - 作者は誰か
  - 何を証言しているのか
  - 誰の記憶なのか
- Eldagsen は、AIで生成した画像を写真とは区別して **「プロンプトグラフィー」** と呼ぶことを提案

<!-- _footer: '[Boris Eldagsen「Sony World Photography Awards 2023」](https://www.eldagsen.com/sony-world-photography-awards-2023/) / [AI Edition Berlin](https://ai-edition-berlin.myshopify.com/blogs/news/best-contemporary-postphotography-artists)' -->

---

## Niceaunties「The Auntieverse」(2023-2024)

- シンガポールを拠点とするアーティスト
- アジアの社会に根づく **「おばさん (auntie)」** という人物像を、AIで再構築

![height:270](https://images.squarespace-cdn.com/content/v1/67a58225b37b5a51a4dafde0/a20c6a83-f051-456a-9c52-76d33e700143/niceaunties-auntieverse-05-auntiesocial-0429.jpg)

<!-- _footer: '画像出典: [Niceaunties](https://www.niceaunties.com/)' -->

---

## 「おばさん」の生きたアーカイブ

- 年を重ねること、美しさ、抑圧と解放といった、個人的で地域的な文化の記憶を、幻想的な視覚の言葉へと翻訳
- いまの「おばさん」像は、伝統と近代のはざまを生きた世代のもの
  - これから50年から100年のあいだに、姿を変えていくかもしれない
- その独特のふるまいや感情の表し方を記録し、解釈し直す「生きたアーカイブ」

<!-- _footer: '[Niceaunties](https://www.niceaunties.com/)' -->

---

## Michael Christopher Brown「90 Miles」(2023)

- 報道写真家 (ナショナル ジオグラフィック、ニューヨーク・タイムズなど) が Midjourney で制作
- キューバとフロリダを隔てる約90マイルの海を、数十年にわたって渡ろうとしてきた人々の歴史

![height:250](https://images.squarespace-cdn.com/content/v1/67e97e17fbf911379bd69ec0/00f0ffb4-8e94-4555-af1f-907b13a5a37a/90miles-49.png?format=1500w)

<!-- _footer: '画像出典: [Michael Christopher Brown「90 Miles」](https://www.michaelchristopherbrown.com/artificial-intelligence/90-miles)' -->

---

## 取材できなかった物語を、AIで描く

- Brown は2014〜2016年にキューバで撮影していたが、この物語は写真家として取材できなかった
- 画像は、生成されたままの状態で、加工せずに発表
  - 「実話にもとづいているが、もちろん現実ではない」(Brown)
- 「キューバの人々」と指示しても、別の地域の人々のような姿が生成されることがあった
  - AIの思い込みに逆らうように、プロンプトを書き直す必要があった
- 報道写真家がAIで「報道の挿絵」を作ったことに、写真家たちから強い批判
  - 事実を記録してきた報道写真と、AIの画像の境界を問う

<!-- _footer: '[Digital Camera World](https://www.digitalcameraworld.com/news/photojournalist-uses-midjourney-to-create-intense-new-photo-series-is-it-cheating) / [PetaPixel](https://petapixel.com/2023/05/15/photojournalist-controversially-turns-to-ai-to-illustrate-inaccessible-stories)' -->


---

## Filippo Venturi「Broken Mirror」(2023)

- イタリアのドキュメンタリー写真家。2015年から朝鮮半島を撮影してきた
- 自分の北朝鮮の見方と、AIの見方を混ぜ合わせた作品

![height:250](http://static1.squarespace.com/static/5874942e5016e1722bc622f3/t/63ee0e944e58f34cd5373886/1676545684279/broken-mirror-korea-19.png?format=1500w)

<!-- _footer: '画像出典: [Filippo Venturi「Broken Mirror」](https://filippo-venturi.squarespace.com/blog/broken-mirror-korea)' -->

---

## 自分とAIとの妥協

- Midjourney に作りたい画像を詳しく説明し、1枚ごとに数百回の生成をくりかえした
- 北朝鮮の人々の日常の場面に、虫という異物が入り込む
  - だんだん大きくなり、人々を支配しているかのように見えてくる
  - 最後には、人々自身が虫に変わる
- カフカの『変身』を思わせる異物は、人々を管理するテクノロジーやAIの隠喩でもある
- Venturi は「自分とAIとの妥協の結果」だと述べる
- 「90 Miles」と比べると、報道写真家とAIの距離の取り方の違いが見えてくる

<!-- _footer: '[Filippo Venturi「Broken Mirror」](https://filippo-venturi.squarespace.com/blog/broken-mirror-korea)' -->

---

## Phillip Toledano「Another America」「We Are At War」(2024)

- 画像生成AIで、**起こらなかった歴史** や **撮られなかった場面** の写真を作る写真家
- 「Another America」: 作家 John Kenney と組み、1940〜50年代のアメリカの、実際には起こらなかった出来事の写真と短い物語

![height:240](https://cdn.mos.cms.futurecdn.net/obaBqSbFW4FguWjgE8h5jg-1344-80.jpg)

<!-- _footer: '画像出典: Phillip Toledano「We Are At War」(2024), [Digital Camera World](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war)' -->

---

## キャパの失われた写真

- 「We Are At War」(2024)
  - ロバート・キャパが撮影した、1944年のノルマンディー上陸作戦の写真が題材
  - キャパの写真は、現像の失敗で大半が失われ、わずかしか残っていない
  - Midjourney で、その **失われた写真** を想像して生成
  - 1944年の新聞のような印刷物として発表
- 2026年、ストックホルムのフォトグラフィスカで、写真が存在しない歴史の場面を再構成する作品を展示

<!-- _footer: '[Digital Camera World](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war) / [Fotografiska Stockholm](https://stockholm.fotografiska.com/en/exhibitions/the-machines-eye-in-human-hands)' -->

---

## Nouf Aljowaysir「Salaf (Ancestors)」(2021-)

- サウジアラビア出身、ニューヨークを拠点とするアーティスト
- 自分のルーツである中東の人々が、AIにどう「見られて」いるのかを問う

![height:280](https://raw.githubusercontent.com/tado/geidai-ai/main/img/09_salaf-ancestors.jpg)

<!-- _footer: '画像出典: [Gazelli Art House「Nouf Aljowaysir: Salaf (Ancestors) series, 2021」](https://gazelliarthouse.com/artworks/19858-nouf-aljowaysir-salaf-ancestors-series-2021/)' -->

---

## 不在のデータセット

- 19世紀後半〜20世紀初めに、ヨーロッパの写真家がアラブ世界で撮影したオリエンタリズムの写真 (ゲティ美術館のコレクションなど) で、約6,000枚のデータセットを作る
- AIの画像認識で分析すると、被写体をしばしば誤って分類し、ステレオタイプにあてはめた
  - ベールをかぶった女性の多くは、女性として認識されない
  - 遊牧民ベドウィンの写真に「兵士」「軍隊」のラベル
- AIの画像分割 (セグメンテーション) で、ステレオタイプ化された人物を意図的に取り除く
  - 人物の形だけが白く抜けた **「不在のデータセット」**
- 過去の写真に残る偏ったまなざしが、AIの学習データとして受け継がれている

<!-- _footer: '[Gazelli Art House](https://gazelliarthouse.com/artworks/19858-nouf-aljowaysir-salaf-ancestors-series-2021/) / [Aljowaysir「Absent Intelligence」(PDF)](https://flusserstudies.net/sites/www.flusserstudies.net/files/media/attachments/absent-intelligence.pdf)' -->

---

## 草野絵美「Neural Fad」(2023)

- 東京を拠点とするアーティスト。10代で原宿のファッションを記録するストリート・フォトグラファーとして活動を始める
- 現在は、生成AIを使った写真や映像、インスタレーションを制作

![height:250](https://static1.squarespace.com/static/615b9047b8a1f00feaa5ad34/62b9ee772d900b515234f3d4/649079603f4b21757e16067b/1725264525321/emikusano1.png?format=1500w)

<!-- _footer: '画像出典: [Bright Moments「Emi Kusano: Japanese Contemporary Artist」](https://www.brightmoments.io/quarterly/emi-kusano)' -->

---

## 存在しないファッションの歴史

- 「Neural Fad」: AIで生成した画像による、**存在しないファッションの歴史**
  - 20世紀後半の東京のストリート・ファッションを、実在した流行と架空の流行を混ぜて描き直す
  - 本当にありそうで、実際にはなかった流行の記録
- かつて実際の街のファッションを記録していた作家が、AIで「記憶のなかの流行」を記録し直す
- 2023年5月、東京で開かれた Bright Moments のイベントで発表
- ストリート写真は、ロンドンのヴィクトリア&アルバート博物館でも展示された

<!-- _footer: '[Bright Moments](https://www.brightmoments.io/quarterly/emi-kusano) / [WIPO「Repainting the Past in a New Light with Generative Art」](https://www.wipo.int/en/web/ip-advantage/w/stories/emi-kusano-generative-art)' -->

---

## 展覧会「Imaging After Photography」(2026)

- 2026年1月23日〜5月9日、アメリカ・ヒューストンのライス大学ムーディ芸術センター
- AIによって、写真、そして私たちの経験がどう形づくられているのかを探る
- 出展作家 (7人)
  - 今日紹介した Aljowaysir、Anadol、Chatonsky、Crespo、Fontcuberta、Oppenheim、Paglen
- Crespo は19世紀のサイアノタイプ (青写真) をもとに、ニューラルネットワークが生物の形をどう解釈し直すかを探る作品を出展
- 合成的分類学とポスト・フォトグラフィーが「写真のあと」という問いとして並べられた

<!-- _footer: '[e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography) / [Rice University](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai)' -->

---

## 参考文献

<style scoped>ul { font-size: 0.8em; }</style>

- [AI Edition Berlin. "12 Best Contemporary Postphotography Artists."](https://ai-edition-berlin.myshopify.com/blogs/news/best-contemporary-postphotography-artists) 2026.
- [Tokyo Art Beat「Synthetic Natures もつれあう世界: AIと生命の現在地」展レポート](https://www.tokyoartbeat.com/articles/-/synthetic-natures-chanel-nexus-hall-report-202510), 2025.
- [e-flux. "Imaging After Photography."](https://www.e-flux.com/announcements/6784287/imaging-after-photography) 2026.
- [Rice University. "Beyond the lens: Moody Center for the Arts exhibition explores intersection of photography and AI."](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai) 2026.
- [Digital Camera World. "Photojournalist uses Midjourney to create intense new photo series - is it cheating?"](https://www.digitalcameraworld.com/news/photojournalist-uses-midjourney-to-create-intense-new-photo-series-is-it-cheating) 2023.
- [Digital Camera World. "AI reimagines Robert Capa's missing D-Day photos."](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war) 2024.
- [WIPO. "Repainting the Past in a New Light with Generative Art."](https://www.wipo.int/en/web/ip-advantage/w/stories/emi-kusano-generative-art) 2025.
- [Aljowaysir, N. "Absent Intelligence." Flusser Studies 41.](https://flusserstudies.net/sites/www.flusserstudies.net/files/media/attachments/absent-intelligence.pdf)
- Radford, A., Metz, L. and Chintala, S. "Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks." arXiv:1511.06434, 2015.
