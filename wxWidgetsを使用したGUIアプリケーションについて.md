### 【2chブラウザを作成する際の機能要件】  
ここでは2chブラウザを作成する際に必要な機能要件について列挙する  
  
* GUIの描画（最低限必要な部品/ツリー/リスト/HTMLビューア/テキストコントロール/ポップアップ/ボタン）  
* HTTP/FTP/HTTPSによる通信  
* proxyサポート
* SSL通信のサポート  
* 文字コード変換  
  
### 【wxWidgetsによって実現できる機能要件】  
* Windows/Linux/MacOSXにおける高度なGUIの描画 … Tcl/Tk/Fltkでは力不足だろう  
* 安定したファイルシステムのサポート（READ/WRITE) … 基本的なファイルの読み書きはwxWidgetsから出なくても実現可能    
* 基本的なHTTP/FTPによる通信 … これは少し貧弱  
* STLとほぼ互換の文字列 => wxString  
  
### 【他のライブラリによって補助すべき機能】  
* 文字コード変換 … wxWidgetsの内部で扱える文字コードはUTF-8限定のため2chで使用されるShift_JISから変換してやる必要がある  
* HTTP/HTTPS/FTP/proxy/SSL … 高度な通信はwxWidgetsのみでは不可能だ  
* vectorその他のコンテナはSTLをそのまま使用したほうが良い  
  
### アーキテクチャ図