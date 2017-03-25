第三回オープンバイオ研究会のあるセッションで、バイオインフォ入門者にとって利用しやすいサンプルデータを、オープンバイオ研究会として推薦/提案するのはどうだろうか？という視点から、議論がありました。

セッションの内容についてはこちらを参照して頂きたいと思いますが、非常によいポイントなので、ここで議論を継続したいと思います。もちろん、第三回オープンバイオ研究会に出席できなかった方のコメント・提案・議論も大歓迎です。サンプルデータについて何かアイデアのある方は、下記の項目を埋めて提案してください。提案以外のコメントも歓迎です。このページを直接編集する、もしくは[オープンバイオ研究会のメーリングリスト](http://lists.sourceforge.jp/mailman/listinfo/open-bio-info)に投げる、等でお願いします

### 主な目的

* 入門者の学習用
* open-* などのツールで、サンプルデータとして利用
* オープンバイオ本などで利用

### 将来的な方向性

現時点(2006/3/11)において挙げられたものであり、絶対的な目標ではありませんが、

* Webサイト(ひとまずは、ここ)でのデータ集約
* BioRuby/ChemRuby, G-languageで、すぐに利用できる環境を整える (web siteからダウンロードするしくみをつくる？ バンドルする?)
* (有用であれば)BOSCで提案

などを考えています

## サンプルデータ案

次の項目を埋めて、提案してください。

### &lt;データの名前&gt;

* 目的: &lt;そのデータの主な目的&gt;
* 入力データ: &lt;データを入手できるURL&gt;
* 出力例: &lt;データの出力例&gt;
* リファレンス: &lt;DB名&gt;/&lt;ID&gt;/&lt;文献名&gt;など
* コメント: &lt;コメント&gt;
* 提案者: &lt;名前&gt;/&lt;ハンドル名&gt;

### mRNAとゲノムの配列比較 (I)

* 目的: mRNAとゲノム配列を、ペアワイズアラインメントにより比較する
* 入力データ:  [XL23808](http://srs.ebi.ac.uk/srsbin/cgi-bin/wgetz?-id+3AUIO1S7q2v+-e+[EMBL:'XL23808']+-qnum+1+-enum+2)  [XLRHODOP](http://srs.ebi.ac.uk/srsbin/cgi-bin/wgetz?-id+3AUIO1S7q3M+-e+[EMBL:'XLRHODOP']+-qnum+1+-enum+2)
* 出力例: [ドットプロット](http://jambo.sourceforge.jp/index.php?%A5%C1%A5%E5%A1%BC%A5%C8%A5%EA%A5%A2%A5%EB%CB%DD%CC%F5%283%BE%CF%29#content_1_1)
* リファレンス: [EMBL](http://www.ebi.ac.uk/embl/)のエントリ XL23808 と XLRHODOP。[EMBOSSのチュートリアル](http://jambo.sourceforge.jp/index.php?EMBOSS%A4%F2%CD%D1%A4%A4%A4%BF%C7%DB%CE%F3%B2%F2%C0%CF%A4%D8%A4%CE%BC%EA%B0%FA%A4%AD)で利用されている。
* コメント: ドットプロットだけでなく、needle(EMBOSS) / water(EMBOSS) / sim4 / blast / fasta / ssaha / spidy / exonerateなどの例としても利用できると思われる

### ゲノム単位の解析

* 目的: GenBank/EMBLなどコンプリートゲノムフラットファイルの塩基及びアノテーション情報を用いた解析を行う
* 入力データ:  [RefSeq:NC_000964 枯草菌](ftp://ftp.ncbi.nih.gov/genomes/Bacteria/Bacillus_subtilis/) [RefSeq:NC_000908 マイコプラズマ菌](ftp://ftp.ncbi.nih.gov/genomes/Bacteria/Mycoplasma_genitalium/) [RefSeq:NC_000913 大腸菌K12](ftp://ftp.ncbi.nih.gov/genomes/Bacteria/Escherichia_coli_K12/)
* 出力例: [G-languageチュートリアル](http://www.g-language.org/data/gaou/doc/kast-glang.pdf)
* リファレンス: [G-languageチュートリアル](http://www.g-language.org/data/gaou/doc/kast-glang.pdf)
* コメント: マイコプラズマ菌は小さいので計算負荷がかからないゲノムとして、既にG-languageシステムには同梱されている。これに加えてモデル生物である大腸菌、GC skewの傾向が綺麗に見える枯草菌を加えたい。
* 提案者: 荒川

### 選択的スプライシングを考慮したPCRプライマーとsiRNAの設計

* 目的: 複数の選択的スプライシングフォームを持つ遺伝子に対し、特定の転写産物を対象としたPCRプライマーやsiRNAを設計する。
* 入力データ:  [RefSeq:NM_138712  PPARg1](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=nucleotide&term=NM_138712), [RefSeq:NM_015869  PPARg2](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=nucleotide&term=NM_015869), [RefSeq:NM_138711  PPARg3](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=nucleotide&term=NM_138711), [RefSeq:NM_005037  PPARg4](http://www.ncbi.nlm.nih.gov/entrez/query.fcgi?db=nucleotide&term=NM_005037)
* 出力例: [KNOBチュートリアル](http://knob.sourceforge.jp/pub/doc/ja/kast-knob2.pdf)
* リファレンス: [KNOBチュートリアル](http://knob.sourceforge.jp/pub/doc/ja/kast-knob2.pdf)
* コメント: PPARgは4つの選択的スプライシングフォームを持ち、それぞれの転写産物では最初のエクソンが使い分けられている。特定の転写産物に対し、その発現量を測定するためのPCRプライマーを設計したり、RNAiで遺伝子発現をノックダウンしたりすることは、実験生物学においては日常的である。具体的には、多重アラインメントによって、目的の転写産物で特異的な配列領域を発見し、そこにプライマーやsiRNAを設計する。
* 提案者: 二階堂

### タンパク質のアミノ酸配列の解析

* 目的: タンパク質のアミノ酸配列について相同性検索し、その類似タンパク質のアミノ酸配列について、多重配列整列等の一連の配列解析を行う
* 入力データ: UniProt:HXA1_HUMAN, EBI(UniProt):uniprot_sprot.fasta.gz, Pfam:homeodomain HMM
* 出力例: KNOBで行う配列解析（近日公開）
* リファレンス: 同上
* コメント: Hoxタンパク質をコードするHox遺伝子は遺伝子族を形成する。そこで、ヒトHoxA1を問い合わせ配列とした相同性検索により、類似タンパク質を同定、それらの多重配列整列等を経て、共通するドメイン、すなわちDNA結合に関与するhomeodomainを決定する。また、モチーフ発見により、homeodomainの周辺に位置するHoxタンパク質のDNAへの特異性を決定する配列もチーフを発見する。具体的には、BLASTP, bioperl/perl, SOAP, ClustalW, EMBOSS(emma,prettyplot), hmmbuild, hmmsearch, MEMEの配列解析を行う。
* 提案者: 荻島

### 遺伝子のゲノム上へのマッピングとその上流解析

* 目的: 遺伝子をゲノム上にマッピングし、その遺伝子の上流配列の解析を行う
* 入力データ: GenBank:NM_057265, GenBank:NT_033777, 文献やJaspar,Transfac(有償)から得られた転写因子の結合配列
* 出力例: KNOBで行う配列解析（近日公開）
* リファレンス: 同上
* コメント: Hox遺伝子は遺伝子族を形成するが、染色体上でもクラスタを形成する。そして、遺伝子の並びと発現の時間的・空間的並びが一致するコリニアリティという特徴をもつ。この特徴が進化的に保存されたのはクラスタを形成する遺伝子が、共通の転写制御を受けていることによるものと考えられている。そこで、ヒトHoxA1遺伝子を染色体上にマッピングし、その上流配列を取得し、文献やJaspar,Transfac(有償)から得られた既知の転写因子の結合配列を検索する。具体的には、Spidey, EMBOSS(fuzznuc, tfscan)の配列解析を行う。
* 提案者: 荻島

