ここではEclipseを使い始めたばかりの人や、プログラム初心者でも簡単にJsonPullParserを利用できるよう、セットアップの方法を解説します。


# 初心者による初心者のためのJsonPullParser導入方法
## .jarファイルをダウンロードして利用する場合
※mavenを使う方法は別途
### 1:.jarファイルのダウンロード
1. [こちら](http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22net.vvakame%22)から「jsonpullparser-apt-?.?.jar」をと「jsonpullparser-core-?.?.jar」ダウンロードする。(2012/09/30 現在の最新は1.5)

### 2:BuildPathを通す
1. JsonPullParserを利用するプロジェクトにlibフォルダを作成し、上でダウンロードしたjarファイルを配置する。(libフォルダはプロジェクトの形式に応じて適切なものを利用すること)

2. jarファイルを右クリック→[Build Path]→[Add to Build Path]を選択する。

3. 「Referenced　Library」が作成され中にダウンロードしたjarファイルが入っていることを確認する。

![ビルドパスを通した結果](https://github.com/vvakame/JsonPullParser/blob/gh-pages/resources/build_path.png )



### 3:パーサー用モデルクラスの作成
以下のようなパーサのモデルとなるクラスを作成します。
<pre><code>package jpp.sample;　　　　//･･･※

import net.vvakame.util.jsonpullparser.annotation.JsonKey;
import net.vvakame.util.jsonpullparser.annotation.JsonModel;

@JsonModel       //･･･1
public class Person {

	@JsonKey(decamelize = true)    //･･･2
	private String name;

	@JsonKey(decamelize = true)
	private int age;

	@JsonKey(decamelize = true)
	private String gende;

      //･･･3
	/**
	 * @return the name
	 */
	public String getName() {
		return name;
	}

	/**
	 * @param name the name to set
	 */
	public void setName(String name) {
		this.name = name;
	}

	/**
	 * @return the age
	 */
	public int getAge() {
		return age;
	}

	/**
	 * @param age the age to set
	 */
	public void setAge(int age) {
		this.age = age;
	}

	/**
	 * @return the gende
	 */
	public String getGende() {
		return gende;
	}

	/**
	 * @param gende the gende to set
	 */
	public void setGende(String gende) {
		this.gende = gende;
	}

	
}

</code></pre>

対象となるJSONの例
<pre><code>{
	"name": "山田太郎",
	"age": 25,
	"gender": "男"
}
</pre></code>

####作成手順
1. 作成するクラスに@JsonModelアノテーションを付ける。
※作成したクラスはパッケージに入れること。(入れないとエラーになる)

2. 対象となるJSONのキーと同名のプロパティを作成し、@JsonKeyアノテーションを付ける。

3. 2で作成したプロパティのsetter及びgetterを作成する。

これでモデルクラスは完成です。

### 4:EclipseでAnnotationProcessingの設定
1. プロジェクトを選択し右クリック→[Properties]を選択(alt+enterでも可)･･･プロパティ画面が開きます。

2. [Java Compiler]→[Annotation Processing]を選択。開かれた画面で以下の2つにチェックを入れ、[Aplly]を押す
    * Enable project specific settings
    * Enable annotation processing    　　


3. [Annotation Processing]→[Factory Path]を選択。開かれた画面で[Add JRS...]をクリックして
「jsonpullparser-apt-?.?.jar」と「jsonpullparser-core-?.?.jar」にパスを通し、[Apply]を押す

### 5:生成されたファイルの確認
1. Eclipseで指定したワークスペース→作成したプロジェクトのディレクトリに「.apt_generated」フォルダが出来ていることを確認する。

2. 1のフォルダの内部にパッケージに合わせたフォルダが作成され、「クラス名+Gen.java」ファイルが作成されていることを確認する。

これでパーサの準備は完了です。 