---
title: "最終課題制作のヒント1 – 画像生成: 生成コレクション / 合成的分類学 / ポスト・フォトグラフィー"
date: 2026-12-01T12:11:55+09:00
categories: ["geidai-ai26"]
---

![](https://sofiacrespo.com/wp-content/uploads/2024/08/SOFIA-CRESPO-2020-Artificial-Natural-History-fish_7612-3200x2024.jpg)

<small>画像出典: Sofia Crespo「Artificial Natural History」(2020), [sofiacrespo.com](https://sofiacrespo.com/artificial-natural-history/)</small>

今回から、最終課題の制作のヒントになる作品を紹介していきます。第6回では、制約を外して、AIが関わる作品を構想しました。ここからは、その構想を形にしていくための手がかりとして、AIを使ったさまざまな作品を見ていきます。

初回の今回は、画像生成AIを使った作品を取り上げます。まず、初期の画像生成AIである GAN を使った作品を紹介します。続いて、拡散モデルの時代に入って、存在しない生き物や自然を分類し、体系として描き出す「合成的分類学」の作品を見ていきます。最後に、存在しない過去の写真や、撮られなかった歴史の場面を生成する「ポスト・フォトグラフィー」の作品を紹介します。昨年度の資料の事例に加えて、2025年から2026年にかけての新しい作品や展覧会も取り上げます。

## スライド資料

* [スライド資料 (PDF)](https://drive.google.com/file/d/1uD2PbCiBnimskUS9-LpzLx4zkpPVcQIe/view?usp=sharing)

## GAN の時代の作品

### Gene Kogan「A Book from the Sky 天书」(2015)

![](https://genekogan.com/images/a-book-from-the-sky/banner.png)

<small>画像出典: [Gene Kogan「A Book from the Sky」](https://genekogan.com/works/a-book-from-the-sky)</small>

アーティストでプログラマーの Gene Kogan は、手書きの漢字のデータベースで学習させた **DCGAN** (畳み込みニューラルネットワークを使った GAN) で、存在しない漢字を大量に生成しました。DCGAN は、2015年11月に Alec Radford、Luke Metz、Soumith Chintala が発表した論文にもとづくもので、Kogan は Radford が公開したコードを使っています。生成された文字は、どれも漢字らしい形をしていますが、どれも読むことはできません。

タイトルは、中国の現代美術家、徐冰 (Xu Bing) が1988年に発表した作品『天書 (A Book from the Sky)』に由来しています。徐冰は、宋や明の時代の印刷物の書体にならって、約4,000の架空の文字を木版に彫り、誰にも読めない本を作りました。人間が一文字ずつ彫った「読めない文字」を、AIが学習から生み出した作品です。

* [Gene Kogan「A Book from the Sky」](https://genekogan.com/works/a-book-from-the-sky)

### Sarah Meyohas「Infinite Petals」(2017)

![](https://artlogic-res.cloudinary.com/w_2400,c_limit,f_auto,fl_lossy,q_auto/ws-artlogicwebsite0280/usr/library/images/main/feature_panels/198/frame034722.png)

<small>画像出典: [Sarah Meyohas「Infinite Petals」](https://sarahmeyohas.com/infinite-petals)</small>

「Infinite Petals」で、アーティストの Sarah Meyohas は、**10万枚のバラの花びらの写真** で GAN を学習させ、新しい花びらを無限に生成しました。

この学習データは、前のプロジェクト「Cloud of Petals」で作られたものです。トランジスタや太陽電池、多くのプログラミング言語が生まれた、ニュージャージー州の旧ベル研究所の建物に16人の男性が集まり、バラの花を一つずつ開いて花びらを摘み、カメラの下に置いて撮影し、その画像をサーバーにアップロードしました。Meyohas は、この人間の手による作業そのものを、一種の「アルゴリズム」として設計しています。作業した人々は、最も美しいと思ったバラから花びらを1枚ずつ選んでプレスし、3,291枚の花びらが実物として保存されました。GAN がまだ初期の段階にあった2017年の作品で、データを集めるという行為が作品の大きな部分を占めています。

* [Sarah Meyohas「Infinite Petals」](https://sarahmeyohas.com/infinite-petals)

### Anna Ridler「The Shell Record」(2021)

![](https://raw.githubusercontent.com/tado/geidai-ai/main/img/05_timeline/the-shell-record-by-anna-ridler-ce58cdc3b3.jpg)

<small>画像出典: [Le Random「The Living Timeline」](https://timeline.lerandom.art/m/the-shell-record-by-anna-ridler)</small>

第4回で「Mosaic Virus」を、第5回のタイムラインで「The Shell Record」を紹介した Anna Ridler の作品です。「The Shell Record」は、Ridler が2021年の初めにロンドンのテムズ川の岸辺で集めた **貝殻のデータセット** と、その画像で学習させた GAN で生成した映像作品の両方からなります。

貝殻は、最も古い通貨の一つとして、価値を蓄える手段に使われてきました。この作品は、収集、価値、交換についての考えを探っています。また、最終氷期の終わりから川にいた貝は、いまでは希少になって外来種に置き換えられつつあり、やがて地層のなかで化石となって、人新世の時代を示す目印になるといわれています。作品は、この時点のテムズ川の貝殻の記録として、ブロックチェーンにも書き込まれました。

* [Digital Art Museum「Anna Ridler: The Shell Record」](https://dam.org/museum/artists_ui/artists/ridler-anna/the-shell-record)

### 参考: いま GAN を使う意味

GAN のしくみは、第4回の「競い合って描く: GAN」で紹介しました。現在は、言葉から高品質な画像を生成できる拡散モデルが主流になり、GAN が画像生成に使われることは少なくなりました。

それでも、ここで紹介した作品からは、GAN の時代ならではの作り方が見えてきます。とくに Meyohas と Ridler の作品は、**作家自身が集めた、比較的小さな学習データ** を使っています。Meyohas は10万枚の花びらを撮影させ、Ridler は川岸で貝殻を拾い集めました。学習データが作家の手から生まれているので、生成された画像も、その作家の世界の外には出ていきません。誰もが同じ巨大なモデルを使う時代に、自分で集めたデータで学習させることは、作品の個性を生み出すひとつの方法です。

## 合成的分類学: 拡散モデルの時代の世界構築

拡散モデルの時代に入ると、AIを使ったアートは、GAN の **潜在空間** (学習した画像の特徴を表す数値の空間) をあてもなく漂う「サーフィン」から、首尾一貫した **世界を構築する** 方向へと進みました。一枚の画像を生成するのではなく、存在しない生き物の分類体系や、存在しない自然の記録を作り上げるのです。

アーティストたちは、AIを使う「デジタル博物学者」として、モデルの潜在空間にだけ生息する新種を発見し、分類しています。

### Sofia Crespo「Artificial Natural History」(2020)

![](https://sofiacrespo.com/wp-content/uploads/2024/08/SOFIA-CRESPO-2020-Artificial-Natural-History-fish_7612-3200x2024.jpg)

<small>画像出典: [Sofia Crespo「Artificial Natural History」](https://sofiacrespo.com/artificial-natural-history/)</small>

アルゼンチン出身で、リスボンを拠点とするアーティストの Sofia Crespo は、生物の形と機械学習の関係を探る作品で知られています。「Artificial Natural History」は、18〜19世紀の博物図譜の美学とAIを組み合わせ、生物学的にはありえない「キメラ」や「新種」を、博物図鑑のように描き出したシリーズです。

GAN から拡散モデルへの移行によって、生成される生き物の体のつくりの複雑さや、質感のリアルさは大きく向上しました。Crespo の作品も、海洋のデータを使った3次元のシミュレーションなど、平面の画像をこえて、生態系そのものを構築する方向へと広がっています。

* [Sofia Crespo「Artificial Natural History」](https://sofiacrespo.com/artificial-natural-history/)

### Entangled Others (Sofia Crespo & Feileacan McCormick)

![](https://entangledothers.studio/wp-content/uploads/2023/10/self-contained-009.x-11-4096x2731.jpg)

<small>画像出典: [Entangled Others「Self-Contained」](https://entangledothers.studio/self-contained/)</small>

Crespo は、Feileacan McCormick とともに、アーティスト・デュオ **Entangled Others** として活動しています。名前のとおり、人間と、人間以外の生き物、そして機械が、切り離せない形で結びついている「もつれあい (entanglement)」が、二人のテーマです。

* 「Beneath the Neural Waves」: サンゴ礁のデータセットから3次元のモデルを生成し、デジタルの生態系を作る
* 「[Sediment Nodes](https://entangledothers.studio/sediment-nodes/)」(2022-2023): 生態系の要素のつながりを、堆積物の層のように描き出す
* 「[Self-Contained](https://entangledothers.studio/self-contained/)」(2023-2024): 画像をAIが扱える形に変換する過程を DNA の突然変異になぞらえ、画像どうしを「交配」させたり「接ぎ木」したりして、デジタル空間での視覚情報の進化をたどる
* 「[Liquid Strata](https://entangledothers.studio/liquid-strata/)」(2024): 深海に降り積もる有機物の粒「マリンスノー」の現象を可視化する

### Sofia Crespo & Entangled Others「Synthetic Natures もつれあう世界: AIと生命の現在地」(2025)

![](https://tab-prod-public.s3.ap-northeast-1.amazonaws.com/asset_files/transferred/images.ctfassets.net/j05yk38inose/4sCni8A6b4z6Pmj0RPpHNq/e224351ac87105246b5488b990ecf1e2/chanel-04.jpg?w=1200)

<small>画像出典: [Tokyo Art Beat「Synthetic Natures もつれあう世界: AIと生命の現在地」展レポート](https://www.tokyoartbeat.com/articles/-/synthetic-natures-chanel-nexus-hall-report-202510)</small>

2025年10月4日から12月7日まで、東京・銀座のシャネル・ネクサス・ホールで、Sofia Crespo と Entangled Others の展覧会「Synthetic Natures もつれあう世界: AIと生命の現在地」が開かれました。アーティスティック・ディレクションは長谷川祐子、キュレーションは三宅敦大です。

展示では、新旧の4つのシリーズが、映像、彫刻、デジタル・インスタレーションとして紹介されました。Crespo の作品は、昆虫の羽や植物の胞子、深海のクラゲのように、見覚えがあるのに誰も見たことのない形を、画像生成AIで生み出します。会場に並んだのは、深海の生き物なのか、架空の存在なのか、見分けのつかない生命の姿でした。日本で、合成的分類学の作品をまとめて見ることのできた機会です。

* [Tokyo Art Beat「Synthetic Natures もつれあう世界: AIと生命の現在地」](https://www.tokyoartbeat.com/events/-/Synthetic-Natures/B5743-B61/2025-10-04)

### Refik Anadol「Large Nature Model」(2024)

![](https://refikanadol.com/wp-content/uploads/2024/09/2024_UN_Stills_3.0001UN_RAS_Press-2400x1350.jpeg)

<small>画像出典: [Refik Anadol Studio「Large Nature Model」](https://refikanadol.com/works/un-2024/)</small>

第4回と第5回で紹介した Refik Anadol は、自然だけを学習した、オープンソースの生成AIモデル **Large Nature Model (LNM)** を開発しました。ナショナル ジオグラフィックやスミソニアン博物館などから提供された、サンゴ礁、熱帯雨林、氷河といった1億枚以上の自然の画像で学習させたもので、Anadol は、これらの画像を「倫理的に調達した」と説明しています。

気候変動によって、こうした生態系は失われつつあります。Anadol は、このモデルを、失われていく自然を記録する **「生きたアーカイブ (Living Archive)」** として位置づけています。2026年6月にロサンゼルスで開館した Anadol の美術館 DATALAND (第4回) の最初の展覧会「Machine Dreams: Rainforest」も、熱帯雨林をテーマにしています。

* [Refik Anadol Studio「Large Nature Model」](https://refikanadol.com/works/un-2024/)

### Lisa Oppenheim「Mlle Steichen」(2024-)

![](https://images.e-flux.com/test/19c8483c-c414-4b8a-b7a6-d34e805f7872?width=1200&height=630)

<small>画像出典: Lisa Oppenheim「Mlle Steichen, Version XXII」(2024), [e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography)</small>

ニューヨークを拠点とするアーティストの Lisa Oppenheim は、写真の歴史を素材にした作品で知られています。20世紀を代表する写真家エドワード・スタイケン (Edward Steichen) は、植物の品種改良にも熱心で、スタイケンの名前を冠したアイリスの品種もありました。その品種は、いまでは失われています。

Oppenheim は、機械学習を使って、この **絶滅したアイリス** の画像を生成し、それを写真の古い技法であるダイ・トランスファー・プリントで印刷しました。写真家が育て、写真にも残らなかった花を、AIが「ありえたかもしれない姿」として描き出す作品です。合成的分類学の手法が、写真の歴史と結びついた例といえます。

* [e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography)

### Joan Fontcuberta「Fauna」(1987) から AI へ

スペインの写真家 Joan Fontcuberta は、AIが登場するずっと前から、写真を使って「存在しない生き物の記録」を作ってきました。Pere Formiguera と共同で制作した「Fauna」(1987) では、架空の動物学者が残したとされる、存在しない動物の写真、標本、フィールドノートからなるアーカイブを作り、博物館の展示の形で発表しました。写真や標本という「証拠」の形式が、どれほど人を信じさせるかを問う作品です。

近年の Fontcuberta は、アナログの写真とAIで生成した画像を並べ、自然のものと合成されたものを見る人が見分けられるかを問う作品 (「Corallium cancrorum」(2023) など) を発表しています。合成的分類学の作品を見るときに、「Fauna」の問いは、いまも有効です。

* [Rice University「Beyond the lens: Moody Center for the Arts exhibition explores intersection of photography and AI」](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai)

## 合成された歴史とポスト・フォトグラフィー

写真は長く、「そこに実際にあったもの」の記録だと考えられてきました。画像生成AIは、写真のように見えるけれど、何も記録していない画像を作り出します。このような、写真のあとに現れた画像のあり方は、**ポスト・フォトグラフィー** と呼ばれています。ここでは、失われた歴史を再構成したり、存在しない過去を描き出したりする作品を紹介します。

### Egor Kraft「Content Aware Studies」(2017-)

![](https://kraft.studio/wp-content/uploads/2023/04/CAS_alexanderlevy_2019_TGood_B007.webp)

<small>画像出典: [Egor Kraft「Content Aware Studies」](https://kraft.studio/cas/)</small>

Egor Kraft の「Content Aware Studies」は、失われた歴史の断片を、機械学習と生成AIで再構築する「準考古学的な探査」です。古代ギリシャやローマの彫像やフリーズ (建物の帯状の浮き彫り) を3Dスキャンした数千点のデータを使って、GAN などのモデルに欠けた部分を生成させ、その結果を3Dプリントや機械による彫刻で実物にしています。大理石やポリアミドの彫刻、機械学習のアルゴリズム、独自のソフトウェアとデータセットを組み合わせた、複数の画面を使った映像インスタレーションとして展示されています。

* [Egor Kraft「Content Aware Studies」](https://kraft.studio/cas/)

### Grégory Chatonsky「The Dream of Stones」(2024)

![](https://chatonsky.net/folio/wp-content/uploads/2024/02/ds-_Page8.png)

<small>画像出典: [Grégory Chatonsky「The Dream of Stones」](https://chatonsky.net/dream-stones-book/)</small>

フランスのアーティスト Grégory Chatonsky は、サウジアラビアのアルウラ (AlUla) の砂漠で自分が撮影した写真を使って、AIのモデルを追加学習 (ファインチューニング) させました。生成されたのは、岩が電子機器のように侵食されていたり、植物が石になっていたりする、鉱物と植物と技術が溶け合った風景です。自分の写真を学習させることで、実在の風景から、ありえない風景を生み出しています。

* [Grégory Chatonsky「The Dream of Stones」](https://chatonsky.net/dream-stones-book/)

### Roope Rainisto「Life in West America」(2023)

![](https://www.rooperainisto.com/liwa/assets/e71adf938e9f7ebbef99ed76.png)

<small>画像出典: [Roope Rainisto「Life in West America」](https://lifeinwestamerica.com/)</small>

フィンランドのアーティスト Roope Rainisto の「Life in West America」は、アメリカの土地や理想、人々の物語を探る、ポスト・フォトグラフィーの作品集です。自分の写真や、ヴィンテージのストリート写真の美学を学習させたモデルで生成されています。

画像は1960年代のコダクロームのスライドのように見えます。人々の顔はわずかにゆがみ、看板の文字は読めませんが、その場の「雰囲気」は見事に再現されています。描かれているのは、現実の記録ではなく、私たちの集合的な記憶のなかにある「アメリカ西部」のイメージです。第2回で見た「平均への引力」を、あえて作品の主題にしているともいえます。

* [Roope Rainisto「Life in West America」](https://lifeinwestamerica.com/)

### Niceaunties「The Auntieverse」(2023-2024)

![](https://images.squarespace-cdn.com/content/v1/67a58225b37b5a51a4dafde0/a20c6a83-f051-456a-9c52-76d33e700143/niceaunties-auntieverse-05-auntiesocial-0429.jpg)

<small>画像出典: [Niceaunties](https://www.niceaunties.com/)</small>

シンガポールを拠点とするアーティスト Niceaunties は、アジアの社会に根づく **「おばさん (auntie)」** という文化的な人物像を、AIで再構築しています。年を重ねること、美しさ、抑圧と解放といった、個人的で地域的な文化の記憶を、誰にでも伝わる、幻想的な視覚の言葉へと翻訳しています。

いまの「おばさん」像は、伝統と近代のはざまを生きた世代のものであり、これから50年から100年のあいだに姿を変えていくかもしれません。このプロジェクトは、その独特のふるまいや感情の表し方を記録し、解釈し直す「生きたアーカイブ」でもあります。

* [Niceaunties](https://www.niceaunties.com/)

### Michael Christopher Brown「90 Miles」(2023)

![](https://images.squarespace-cdn.com/content/v1/67e97e17fbf911379bd69ec0/00f0ffb4-8e94-4555-af1f-907b13a5a37a/90miles-49.png?format=1500w)

<small>画像出典: [Michael Christopher Brown「90 Miles」](https://www.michaelchristopherbrown.com/artificial-intelligence/90-miles)</small>

ナショナル ジオグラフィックやニューヨーク・タイムズで活動してきた報道写真家の Michael Christopher Brown は、2023年、画像生成AIの Midjourney を使って「90 Miles」を制作しました。キューバのハバナとアメリカのフロリダを隔てる約90マイル (約145km) の海を、数十年にわたって渡ろうとしてきたキューバの人々の歴史を描いたシリーズです。Brown は2014年から2016年にキューバで撮影していましたが、この物語は、写真家としては取材できないものでした。

画像は、生成されたままの状態で、加工せずに発表されています。Brown 自身は、「実話にもとづいているが、もちろん現実ではない」と述べています。生成の過程では、「キューバの人々」と指示しても、別の地域の人々のような姿が生成されることがあり、AIの思い込みに逆らうようにプロンプトを書き直す必要があったといいます。

報道写真家がAIで「報道の挿絵」を作ったことには、写真家たちから強い批判が寄せられました。事実を記録することを使命としてきた報道写真が、AIの画像とどう関わるのか。その境界を問う作品です。

* [Michael Christopher Brown「90 Miles」](https://www.michaelchristopherbrown.com/artificial-intelligence/90-miles)
* [Digital Camera World「Photojournalist uses Midjourney to create intense new photo series - is it cheating?」](https://www.digitalcameraworld.com/news/photojournalist-uses-midjourney-to-create-intense-new-photo-series-is-it-cheating)
* [PetaPixel「Photojournalist Controversially Turns to AI to Illustrate 'Inaccessible' Stories」](https://petapixel.com/2023/05/15/photojournalist-controversially-turns-to-ai-to-illustrate-inaccessible-stories)

### Phillip Toledano「Another America」、「We Are At War」(2024)

![](https://cdn.mos.cms.futurecdn.net/obaBqSbFW4FguWjgE8h5jg-1344-80.jpg)

<small>画像出典: Phillip Toledano「We Are At War」(2024), [Digital Camera World](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war)</small>

写真家の Phillip Toledano は、画像生成AIで、**起こらなかった歴史** や **撮られなかった場面** の写真を作っています。「Another America」では、作家の John Kenney と組んで、1940年代から50年代のアメリカの、実際には起こらなかった出来事の写真と、短い物語を作りました。

「We Are At War」(2024) は、写真家ロバート・キャパが撮影した、1944年のノルマンディー上陸作戦の写真を題材にしています。キャパの写真は、現像の失敗で大半が失われ、わずかしか残っていません。Toledano は Midjourney を使って、その **失われた写真** を想像して生成し、1944年の新聞のような印刷物として発表しました。2026年には、ストックホルムのフォトグラフィスカで、写真が存在しない歴史の場面を再構成する作品が展示されました。

* [Digital Camera World「AI reimagines Robert Capa's missing D-Day photos」](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war)
* [Fotografiska Stockholm「The Machine's Eye in Human Hands」](https://stockholm.fotografiska.com/en/exhibitions/the-machines-eye-in-human-hands)

### Nouf Aljowaysir「Salaf (Ancestors)」(2021-)

<a href="https://static-assets.artlogic.net/w_1600,h_1600,c_limit,f_auto,fl_lossy,q_auto/artlogicstorage/gazelli/images/view/0d2c829123a604e0834321d5254e9242p/gazelliarthouse-nouf-aljowaysir-salaf-ancestors-series-2021.png" target="_blank" rel="noopener"><img src="https://static-assets.artlogic.net/w_1600,h_1600,c_limit,f_auto,fl_lossy,q_auto/artlogicstorage/gazelli/images/view/0d2c829123a604e0834321d5254e9242p/gazelliarthouse-nouf-aljowaysir-salaf-ancestors-series-2021.png" alt="Nouf Aljowaysir「Salaf (Ancestors)」" style="max-width:min(480px,100%);max-height:480px;width:auto;height:auto"></a>

<small>画像出典: [Gazelli Art House「Nouf Aljowaysir: Salaf (Ancestors) series, 2021」](https://gazelliarthouse.com/artworks/19858-nouf-aljowaysir-salaf-ancestors-series-2021/)</small>

サウジアラビア出身で、ニューヨークを拠点とするアーティストの Nouf Aljowaysir は、自分のルーツである中東の人々が、AIにどう「見られて」いるのかを問う作品を作っています。

「Salaf (Ancestors)」で、Aljowaysir は、19世紀後半から20世紀初めにヨーロッパの写真家たちがアラブ世界で撮影した、オリエンタリズムの写真 (ゲティ美術館のコレクションなど) を集め、約6,000枚のデータセットを作りました。これらの写真をAIの画像認識で分析すると、AIは被写体をしばしば誤って分類し、ステレオタイプにあてはめました。ベールをかぶった女性の多くは女性として認識されず、遊牧民ベドウィンを写した写真には「兵士」「軍隊」といった、現代の戦争のラベルが付けられたといいます。

そこで Aljowaysir は、AIの画像分割 (セグメンテーション) の技術を使って、写真のなかのステレオタイプ化された人物を意図的に取り除き、人物の形だけが白く抜けた **「不在のデータセット」** を作りました。過去の写真に残る偏ったまなざしが、AIの学習データとして、いまも受け継がれていることを示す作品です。

* [Gazelli Art House「Nouf Aljowaysir: Salaf (Ancestors) series, 2021」](https://gazelliarthouse.com/artworks/19858-nouf-aljowaysir-salaf-ancestors-series-2021/)
* [Nouf Aljowaysir「Absent Intelligence」(Flusser Studies 41, PDF)](https://flusserstudies.net/sites/www.flusserstudies.net/files/media/attachments/absent-intelligence.pdf)

### 草野絵美「Neural Fad」(2023)

<a href="https://static1.squarespace.com/static/615b9047b8a1f00feaa5ad34/62b9ee772d900b515234f3d4/649079603f4b21757e16067b/1725264525321/emikusano1.png?format=1500w" target="_blank" rel="noopener"><img src="https://static1.squarespace.com/static/615b9047b8a1f00feaa5ad34/62b9ee772d900b515234f3d4/649079603f4b21757e16067b/1725264525321/emikusano1.png?format=1500w" alt="草野絵美の作品" style="max-width:min(480px,100%);max-height:480px;width:auto;height:auto"></a>

<small>画像出典: [Bright Moments「Emi Kusano: Japanese Contemporary Artist」](https://www.brightmoments.io/quarterly/emi-kusano)</small>

東京を拠点とするアーティストの草野絵美 (Emi Kusano) は、10代のころ、原宿のファッションを記録するストリート・フォトグラファーとして活動を始めました。その写真は、ロンドンのヴィクトリア&アルバート博物館でも展示されています。現在は、生成AIを使った写真や映像、インスタレーションを制作しています。

「Neural Fad」(2023) は、AIで生成した画像による、**存在しないファッションの歴史** です。20世紀後半の東京のストリート・ファッションを、実在した流行と架空の流行を混ぜながら描き直し、本当にありそうで、実際にはなかった流行の記録を作り出しています。かつて実際の街のファッションを記録していた作家が、AIで「記憶のなかの流行」を記録し直す作品で、2023年5月に東京で開かれた Bright Moments のイベントで発表されました。

* [Bright Moments「Emi Kusano: Japanese Contemporary Artist」](https://www.brightmoments.io/quarterly/emi-kusano)
* [WIPO「Repainting the Past in a New Light with Generative Art」](https://www.wipo.int/en/web/ip-advantage/w/stories/emi-kusano-generative-art)

### 展覧会「Imaging After Photography」(2026)

2026年1月23日から5月9日まで、アメリカ・ヒューストンのライス大学ムーディ芸術センターで、展覧会「Imaging After Photography (写真のあとのイメージ)」が開かれました。AIによって、写真、そして私たちの経験がどう形づくられているのかを探る展覧会です。

出展作家は、この資料でも紹介した Nouf Aljowaysir、Refik Anadol、Grégory Chatonsky、Sofia Crespo、Joan Fontcuberta、Lisa Oppenheim と、AIの学習データや顔認識を問い続けてきた Trevor Paglen の7人です。2016年から現在までの作品が並び、Crespo は19世紀のサイアノタイプ (青写真) をもとに、ニューラルネットワークが生物の形をどう解釈し直すかを探る作品を出展しました。合成的分類学とポスト・フォトグラフィーの作品が、一つの展覧会のなかで「写真のあと」という問いとして並べられたことになります。

* [e-flux「Imaging After Photography」](https://www.e-flux.com/announcements/6784287/imaging-after-photography)
* [Rice University「Beyond the lens: Moody Center for the Arts exhibition explores intersection of photography and AI」](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai)

## 関連リンク

* [Gene Kogan「A Book from the Sky」](https://genekogan.com/works/a-book-from-the-sky)
* [Sarah Meyohas「Infinite Petals」](https://sarahmeyohas.com/infinite-petals)
* [Digital Art Museum「Anna Ridler: The Shell Record」](https://dam.org/museum/artists_ui/artists/ridler-anna/the-shell-record)
* [Sofia Crespo](https://sofiacrespo.com/)
* [Entangled Others](https://entangledothers.studio/)
* [Refik Anadol Studio「Large Nature Model」](https://refikanadol.com/works/un-2024/)
* [Egor Kraft「Content Aware Studies」](https://kraft.studio/cas/)
* [Grégory Chatonsky「The Dream of Stones」](https://chatonsky.net/dream-stones-book/)
* [Roope Rainisto「Life in West America」](https://lifeinwestamerica.com/)
* [Niceaunties](https://www.niceaunties.com/)
* [Michael Christopher Brown「90 Miles」](https://www.michaelchristopherbrown.com/artificial-intelligence/90-miles)
* [Gazelli Art House「Nouf Aljowaysir」](https://gazelliarthouse.com/artworks/19858-nouf-aljowaysir-salaf-ancestors-series-2021/)
* [人工知能と創作 2025「最終課題制作のヒント1 - 画像生成: 生成コレクション / 合成的分類学 / ポスト・フォトグラフィー」](https://yoppa.org/geidai-ai25/18716.html)

## 参考文献

* [Tokyo Art Beat「Synthetic Natures もつれあう世界: AIと生命の現在地」展レポート](https://www.tokyoartbeat.com/articles/-/synthetic-natures-chanel-nexus-hall-report-202510), 2025.
* [e-flux. "Imaging After Photography."](https://www.e-flux.com/announcements/6784287/imaging-after-photography) 2026.
* [Rice University. "Beyond the lens: Moody Center for the Arts exhibition explores intersection of photography and AI."](https://news.rice.edu/news/2026/beyond-lens-moody-center-arts-exhibition-explores-intersection-photography-and-ai) 2026.
* [Digital Camera World. "Photojournalist uses Midjourney to create intense new photo series - is it cheating?"](https://www.digitalcameraworld.com/news/photojournalist-uses-midjourney-to-create-intense-new-photo-series-is-it-cheating) 2023.
* [Digital Camera World. "AI reimagines Robert Capa's missing D-Day photos."](https://www.digitalcameraworld.com/news/ai-reimagines-robert-capas-missing-d-day-photos-conceptual-artist-phillip-toledano-blends-fact-and-fiction-in-we-are-at-war) 2024.
* [WIPO. "Repainting the Past in a New Light with Generative Art."](https://www.wipo.int/en/web/ip-advantage/w/stories/emi-kusano-generative-art) 2025.
* [Aljowaysir, N. "Absent Intelligence." Flusser Studies 41.](https://flusserstudies.net/sites/www.flusserstudies.net/files/media/attachments/absent-intelligence.pdf)
* Radford, A., Metz, L. and Chintala, S. "Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks." arXiv:1511.06434, 2015.
