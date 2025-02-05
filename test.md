## EFWとは
EFWは、エスコ・ジャパン株式会社が目的指向の手法を
用いて設計・開発したサーバサイドJavaScriptのAjaxフレームワークです。

開発方式は、WEB開発、RESTAPI開発とBATCH開発、３つがあります。
すべての開発方式にサーバ処理は全部イベントjsで行います。イベントjsのために、
フレームワークが準備したModulesとClassesは基本的に３種類にわたり共通していますが、
WEB開発に専用なものもあるのでModulesととClassesを利用時適用範囲を要注意です。

EFWは、Nashornエンジンを利用して、サーバサイトjavaScript方式で
イベントjsを書く方式ですから、java環境にNashornエンジンの存在を確保する必要です。
また、Nashornのバージョンにより、利用できるサーバサイトのJavaScriptバージョンが
変わります。例えば、JDK8の場合、JavaScriptはES5です。JDK15以上の場合、
Nashornが提供するES6の特徴が利用できます。

そして、イベントjsファイルは環境に合わせて利用できるJavaScriptバージョンに従って
利用可能のJavaScript関数と書き方を注意する必要です。

また、「サーバサイト」ですから、イベントjsにクライアントの要素を基本的に直接利用不可です。
例えば、window、setTimeout、DOM、promiseなどブラウザーに関わる各種オブジェクトと関数は利用不可です。

### １，WEB開発
#### 1-1、環境と総括紹介
JDKについて上記説明に従います。Tomcat7以上が必要です。
最小構成として、tomcatのアプリ構成に、EFWのjarをapp/WEB-INF/libフォルダに入れるだけです。

DB処理を行う場合、DB種類に合わせてjdbcドライバーのjarにlibフォルダに導入する必要です。
ほかにメール送信、Excel処理など必要な機能に合わせてそれぞれ導入するjarが必要です。
このあたりは、基本的に一般的なTomcatアプリと変わりがありません。

JSPの置く場所はapp直下です。

EFWフレームワークの専用フォルダはapp/WEB-INF/efwに格納します。
|フォルダ|説明|
|-|-|
|event|イベントjsのフォルダ|
|sql|外だしSQLのxmlファイルを格納するフォルダ|
|mail|メールテンプレートのxmlファイルを格納するフォルダ|
|storage|アプリが作成する、アップロードする各種ファイルを格納するフォルダ|


上記各フォルダはefw.propertiesの設定により、appの外に置くことも可能です。

EFWのWEB開発は、ほかの開発方式よりプログラムの種類が多くて、
主に以下３種類のプログラムを作成します。
- JSP
- イベントjs
- 外だしSQL

#### 1-2、JSP

WEB開発はAjax方式ですから、JSPの役割は画面描画です。
そして、ロジックを表すJSTLのCタグ利用は基本的に非推奨です。

画面描画が便利のため、EFWの専用タグを提供します。タグの実装は
efwのjarに含んでいますが、利用するため、以下の１行が必要です。
```jsp
<%@ taglib prefix="efw" uri="efw" %>
```
EFWの専用タグは以下の種類があります。
|タグ|説明|
|-|-|
|Client|To programming with Efw, it is required to import several .js files and .css files into JSP. You can use the Efw Tag to make the importing easy.|
|Part|It will be more easy to include a common page part made by JSP with Part tag.|
|Attr|To print a dynamic parameter string in a part JSP.|
|Msg|To print muti-language string in JSP.|
|Prop|To print a string defined in efw.properties to JSP.|
|elFinder|ElFinder is a famous file manager for web. We made a customized version from elFinder 2.1, and included it into Efw as a tag. It must be used after the Client tag for jQuery and jQuery UI including. For protecting system files just like Thumb.db, all hidden files will not been shown.|
|Chart|Google charts and Chart.js are famous html5 chart tools for web. We made several templates to use it more easier, and included them into Efw as a tag. It must be used after the Client tag for jQuery and jQuery UI including.|

