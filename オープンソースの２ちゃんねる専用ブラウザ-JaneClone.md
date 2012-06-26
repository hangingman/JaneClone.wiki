## 概要
JaneCloneはオープンソースの２ちゃんねる専用ブラウザです。
wxWidgetsというライブラリを使うことでそれぞれのプラットフォーム固有のユーザーインターフェースを維持しながらWindows,Linux,Macで全く同じ動作をするアプリケーションの開発を実現しています。
JaneのCloneという名前ですが実際は中身は全く別物です。（「Clone」というのはJaneの機能をまるごと複製するという試み、そして"C"++で記述されているという意図から来ています。）ちなみにJane系の2ch専用ブラウザはDelphiという言語で書かれており、Windows以外での使用は出来ません。

## 仕様
* 使用言語：C++　
* 必須ライブラリ：wxWidgets >= 2.8, libxml, metakit
* 機能(**予定**)：
* 板一覧取得・更新
* 板・スレッドをタブで表示
* スレッド閲覧
* NGID・NGワード設定・P2P通信によるNGID、NGスレッド共有

## 状態
開発中

## スクリーンショット

### Windowsでの見た目
![Windows7での見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20120626/20120626232603.jpg?1340720789)

### Linux(GTK2)での見た目（ここではFedora15を使用している）
![Linux(fedora）での見た目)](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20120530/20120530215705.png?1338382645)

### Linux(GTK2)での見た目（ここではDebian6.0.4を使用している）
![Linux(debian)での見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20120528/20120528011550.png?1338135400)