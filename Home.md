## JaneCloneのwikiのページへようこそ！  

## 概要
JaneCloneはオープンソースの２ちゃんねる専用ブラウザです。
wxWidgetsというライブラリを使うことでそれぞれのプラットフォーム固有のユーザーインターフェースを維持しながらWindows,Linux,Macで全く同じ動作をするアプリケーションの開発を実現しています。
JaneのCloneという名前ですが実際は中身は全く別物です。そもそも使用しているプログラミング言語が違います。（「Clone」というのはJaneの機能をまるごと複製するという試み、そして"C"++で記述されているという意図から来ています。）ちなみにJane系の2ch専用ブラウザはDelphiという言語で書かれており、Windows以外での使用は出来ません。  
  
## お知らせ
2015/03/03から、2ch.netでは新しいAPIが使われることになりました。  
新しいAPIは各開発者が個別にNDA(秘密保持契約)を結ばなければ使用できません。  
開発方針として、JaneCloneは"オープンソース"であることが大事であると考えています。  
しかし、NDAを結んでオープンソース的な開発を行うことはできないし、契約内容が不当だと考えたためJaneCloneとしての開発は停止することにしました。  
今後はXrossBoardという汎用掲示板クライアントの開発を行います。  
→　https://github.com/Hiroyuki-Nagata/XrossBoard
  
## ダウンロード
以下のページからどうぞ  
[http://hiroyuki-nagata.github.io/JaneClone/](http://hiroyuki-nagata.github.io/JaneClone/)  
  
以下のファイルを配布中  
* Windows 32/64bit向けバイナリ  
* Debian/Ubuntu 64bit向けバイナリ  
* Mac OS X 10.7/x86_64向けバイナリ 
* FreeBSD等のBSD系OSはソースコードからビルドしてください     
  
* POWERED BY wxWidgets  
![http://www.wxwidgets.org/](http://f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20130822/20130822201906_120.jpg)  

* POWERED BY Monazilla  
![http://www.monazilla.org/](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130822/20130822201357.jpg?1377170059)    
  
* Travisによるビルド状況( for Linux / OS X(予定) )  
[![Build Status](https://travis-ci.org/Hiroyuki-Nagata/JaneClone.svg?branch=master)](https://travis-ci.org/Hiroyuki-Nagata/JaneClone)      
  
## スクリーンショット

### Windowsでの見た目１(フォント設定をいじればAAが綺麗に表示されます)
![Windows7での見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130318/20130318012459.jpg?1363537552)

### Windowsでの見た目２(画像ビューアを作りました。多分LinuxとMacでも動く)
![Windows7での見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130324/20130324034110.jpg?1364064102)

### Linux(GTK3)での見た目（ここではDebian Wheezy GTK3 を使用している）
![Linux(fedora）での見た目)](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130816/20130816075641.png?1376607437)

### Linux(GTK2)での見た目（ここではDebian Wheezy Xfce4.8を使用している）
![Linux(debian)での見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130516/20130516001404.png?1368630834)

### FreeBSD(GTK2)での見た目
![FreeBSDでの見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20131229/20131229213410.png?1388320576)
  
### Mac(cocoa)での見た目（ここではMac OSX 10.7.2を使用している）
![Macでの見た目](http://cdn-ak.f.st-hatena.com/images/fotolife/p/panzer-jagdironscrap1/20130804/20130804172640.png?1375604817)  

## 仕様
* 使用言語：C++　
* 依存するライブラリ：()内はプロジェクトに内包するライブラリ  
wxWidgets >= 2.8.12, zlib, libxml2, nasm, libjpeg, libpng, tiff, （curl, curlpp, sqlite3, wxsqlite3, babel, cmdline_twitter）    
(※ 依存するライブラリはそれなりに多いですが、autotoolsを使用し簡単にビルドできるよう管理しています)  
* [wxWidgetsを使用したGUIアプリケーションについて](https://github.com/Hiroyuki-Nagata/JaneClone/wiki/wxWidgets%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9FGUI%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  
* 動作環境：Windows, Linux, BSD, Macを予定

## 機能
【実装済み機能】
* 板一覧取得・更新  
* スレッド一覧取得・更新  
* スレッド取得・更新 
* 板・スレッドをタブで表示
* スレッド閲覧
* 文字コード変換(Shift_JISからUTF-8)
* 終了時にアプリの出現位置・レイアウト記憶
* レスアンカーにカーソルを合わせると対象のレスをポップアップ表示  
* スレッド一覧リストを昇順・降順ソート  
* スレッド一覧リストでスレッドタイトル検索  
* 各画面でのフォントの指定  
* 書き込み処理  
* 最近閉じた板、スレッドの記憶機能  
* 再起動機能  
* 勢い値取得とソート・新着レス数表示・新着スレッドをアイコンで表示  
* 画像ダウンロード処理機能  
* 簡易画像ビューア  
* 板名検索機能  
* スレッドごとのID抽出・赤レス化  
* お気に入り板、スレッドの登録  
  
【実装予定・検討機能】
* JaneStyleにあるメニュー部分のすべてのコマンド
* NGID・NGワード設定・P2P通信によるNGID、NGスレッド共有
* o2onを使ったdatファイルのP2P共有
* あるいはshingetsuを使ったP2P掲示板への接続  
* Twitter閲覧・投稿機能  
  
## 状態
# ***開発中***  
・現在[スキン標準化プロジェクト](http://dtao.cside.com/stdskin/)にしたがってスキン機能を実装中  
・マイルストーン https://github.com/Hiroyuki-Nagata/JaneClone/issues/milestones  
・イシューリスト https://github.com/Hiroyuki-Nagata/JaneClone/issues?state=open  
イシューリストの中で、自分でもできそうというものがあればお手伝い歓迎
  
#TODO：  
・スレッド表示ウィンドウに画像のサムネイルを表示させる  
・あぼ～ん、NG処理  
  
開発メンバー募集：C++とMakefileが書ける方、各環境でビルドしてやんよ(｀・ω・´)って方、アイコン作成できる人など
興味あればnewserver002@gmail.comまで連絡ください    
  
### 先人たち  
  
[Monarch](http://monarch.sourceforge.jp/)  
Pythonベース(wxPython)の2chブラウザ  
まだwxWidgetsが2.6だった時代のスクリーンショットでしょうか？  
  
[Gikomona](http://gikomona.sourceforge.jp/)  
C++ベースの2chブラウザ  
同じくwxWidgetsを使用して2chブラウザの開発をされているようです  
  
[Kita](http://kita.sourceforge.jp/)  
Qtによる2chブラウザ  
Qtで2chブラウザ作るならこの先人のソースコードを読むべきだと思います  
なのになぜかそれもせずに散っていく開発者が結構いる模様...  
  
[JD](http://jd4linux.sourceforge.jp/)  
Linux向けネイティブ2chブラウザの重鎮  
  
[V2C](http://v2c.s50.xrea.com/)  
Javaによる2chブラウザ  
Javaは楽そうで羨ましい（僻み）    
  
[JaneStyle](http://janesoft.net/janestyle/)  
Delphiによる安心と安定の2chブラウザ  
JaneCloneは積極的にJaneStyleの機能をクローンします  