[第５回オープンバイオ研究会](http://open-bio.jp/hiki.cgi?meeting5)へ参加してくださったみなさま、ありがとうございました。このページを中心に、まとめを行いましょう。[セッション決定の様子(写真)](http://tools.textdriven.com/open-bio/IMG_7623.JPG)

## 全体

* ホワイトボード等の設備のせいだと思いますが、今回、一度に並行できるセッションは２つが限界のようでした。
* 1時間の区切りを3回、合計6セッション(2セッションx3回)開催することができました
* 基本的に各セッションで利用したのは、椅子 + イーゼルパッド/ホワイトボード (利用できる場合にはプロジェクター)、でした。
* 机は、各セッションに1台程度しか利用しませんでした。この結果、話しやすくなったと思います
* プロジェクターが一台しかなかったのですが、もう一台(セッション毎に一台)あった方がよかった、という声がありました
* 新しい試みとして、「[ポジションペーパー](http://wikibana.socoda.net/wiki.cgi?%A5%DD%A5%B8%A5%B7%A5%E7%A5%F3%A5%DA%A1%BC%A5%D1)っぽい自己紹介をポストイットに書いて、名札に貼る」ということを行ってみました。でもあまり、目がいってなかったかな...? 「セッション開始時に、ポジションペーパー/ポストイットを読み上げてみる」ということをすれば、よりスムースに議論に入れたかもしれません。

## 各セッションごとの詳細

### Catalyst

目的: Ruby on Rails と Catalyst の違いを理解したい．[まとめ写真](http://tools.textdriven.com/open-bio/IMG_7626.JPG)

[Ruby on Rails + Gruffを使って、11分で作る遺伝子発現データベース](http://itoshi.tv/d/?date=20060506)と[CatalystとGD::Graph::linesで作った遺伝子発現データ](http://kerolin.jspeed.jp/Computer/Informatics/exp_cat060509.html)が参考になると思います．(itoshi)

#### リソースリスト (yayamamo)

* [はてブ, タグ「catalyst」を含む人気エントリー](http://b.hatena.ne.jp/t/catalyst?mode=rss&sort=count&threshold=5)
* [YouTube, Video results for  'perl catalyst'](http://youtube.com/results?search_query=perl+catalyst&search=Search)
* [実用Perlプログラミング](http://www.amazon.co.jp/%E5%AE%9F%E7%94%A8Perl%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0-%E3%82%B5%E3%82%A4%E3%83%A2%E3%83%B3-%E3%82%AB%E3%82%BA%E3%83%B3%E3%82%BA/dp/487311280X/sr=8-1/qid=1166621583/ref=sr_1_1/250-8283918-4133812?ie=UTF8&s=books)
* [まるごとPerl! Vol.1](http://www.amazon.co.jp/%E3%81%BE%E3%82%8B%E3%81%94%E3%81%A8Perl-Vol-1-%E5%B0%8F%E9%A3%BC-%E5%BC%BE/dp/4844322893/sr=8-1/qid=1166621645/ref=sr_1_1/250-8283918-4133812?ie=UTF8&s=books)

注：まるごとPerl!がGoogle Book Searchでまるごと閲覧できたのは過去のことのようです。

### BioRuby shell on Rails

目的：2006/12 に [NESCent](http://www.nescent.org/) にて開催された [Phyloinformatics Hackathon](http://hackathon.nescent.org/) で開発した BioRuby シェルの Ruby on Rails プラグイン (generator) のデモと要望の収集

開発開始から１週間ということで追加したい機能などはまだ色々とあるが、とりあえず敷居が下がりそう、ビジュアルな結果も返せるようになりそう、ワークフローのマネージメントもできそう、実習とか楽になりそう、みたいな気がします。(katayama)

会場から頂いた要望：

* RDoc のボタン（済：クラス名、モジュール名からのリンクをつけました）
* クラス一覧表示機能（RDoc のページに行けばいいかな？）
* AAseq + AAindex で色とかグラフとか
* リンクを埋め込む（特に keggapi の結果などに含まれる db:entry）
* リードオンリーモード
* コマンド名補完（AJAX かなぁ、、とりあえず irb モード使って。）
   * DB名補完
* グラフなど画像の出力 output(:svg)
* パスワードはナシで（つけるべきだという声はユーザではなく開発者から）
* デフォルト localhost のみに絞る（Webrick でこれどうやるの？）
* 結果を表示している &lt;div&gt; に、出力結果をファイルに保存とか閉じるとか別ウィンドウで開くとかボタンいろいろ

### Workflow

目的: 社内のマイクロアレイ解析をワークフロー化してユーザにやらせたい．[まとめの写真](http://tools.textdriven.com/open-bio/IMG_7629.JPG)[Open-jACOB](http://www.openjacob.org/)を見てhttp://www.gliffy.com/というサービスを思い出しました．(itoshi)

Tavernaはユーザには難しそう。Open-jACOB Draw2Dで使いやすいインターフェースが作れたらなと思います. (tadakado)

* Open-jACOB Draw2D http://www.openjacob.org/draw2d.html
* Taverna http://taverna.sf.net/
* KMINE http://www.knime.org/

### Ruby On Rails

目的: なかおさんのRoRのプレゼンを鑑賞する

Ruby On RailsというかActiveRecordで複数のデータベースに接続するのは難しいよね．[HowtoUseMultipleDatabases](http://techno.hippy.jp/rorwiki/?HowtoUseMultipleDatabases) (itoshi)

* [コネクションを貼りなおして複数のDBにアクセスする方法](http://bioruby.g.hatena.ne.jp/nakao_mitsuteru/20061016) (nakao)
* [MySQL に限定した方法](http://bioruby.g.hatena.ne.jp/nakao_mitsuteru/20061017)(nakao)

Rails Receipes のレシピ 15 に「複数のデータベースに接続する」というのが載っています。基本的にはモデル (app/models/*.rb) で establish_connection :database_name を書くだけじゃないかな？(katayama)

### E-Cell 3D

### Quartz Composer.app + KP3

目的：多次元データのブラウズのための多次元入力デバイスの提案．

### DAS2 を調べる

* [まとめ写真](http://tools.textdriven.com/open-bio/IMG_7631.JPG)
* [BioDAS](http://www.biodas.org/)
* [DAS2 Protocol, Introduction](http://www.biodas.org/documents/das2/das2_protocol.html)

## KPT

### Keep

1. ポジションペーパー
2. オープンスペース
3. イーゼルパッド
4. まとめ

### Problems

1. 広報が足りなかったようだ
2. 参加者の「顔」がみえない

### Try

1. メーリングリストで広報
2. セッション毎に軽くでも自己紹介
3. 参加者全員で最後にKPT
4. 参加者のメールアドレスを聞き出しメーリングリストへ入れる

