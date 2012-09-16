ここではEclipseを使い始めたばかりの人や、プログラム初心者でも簡単にJsonPullParserを利用できるよう、セットアップの方法を解説します。
※現在作成中

# 初心者による初心者のためのJsonPullParser導入方法
## .jarファイルをダウンロードして利用する場合
※mavenを使う方法は別途
### Ⅰ:.jarファイルのダウンロード
1. [こちら](https://github.com/vvakame/JsonPullParser/downloads)から「jsonpullparser-?.?.zip」をダウンロードする。(2012/09/17 現在の最新は1.4)

2. ダウンロードしたzipファイルを解凍し以下が入っていることを確かめる。    
    * jsonpullparser-apt-?.?.jar  
    * jsonpullparser-core-?.?.jar  

### Ⅱ:BuildPathを通す
1. JsonPullParserを利用するプロジェクトにlibフォルダを作成しI-2のjarファイルを配置する。

2. jarファイルを右クリック→[Build Path]→[Add to Build Path]を選択する。

3. 「Referenced　Library」が作成され中にI-2のjarファイルが入っていることを確認する。


### Ⅲ:パーサー用モデルクラスの作成
### Ⅳ:EclipseでAnnotationProcessingの設定
### Ⅴ:生成されたファイルの確認
