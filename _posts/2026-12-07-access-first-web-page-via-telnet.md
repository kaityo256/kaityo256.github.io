---
layout: post
title: Telnetで世界最初のウェブページにアクセスしてみる
tags: [web]
permalink: access-first-web-page-via-telnet
---

## はじめに

少し前に、ウェブサーバ(Apache)も知らないウェブエンジニアが話題になりました。その是非はともかく、最近はAIの発展もあって、後ろで何が動いているかわかりづらくなっています。というわけで初心に帰ってtelnetで世界最初のウェブページにアクセスしてみましょう。

## Telnet

Telnet(テルネット)とは、インターネットでリモートにアクセスするためのプロトコル、およびその通信を行うための実装です。普通、telnetと言ったら通信ソフトウェアを指すと思います。

Telnetは、全ての通信を平文で送受信します。昔のインターネットは、通信が全て平文でした。そのため、「今どんなやりとりをしているか」が非常にわかりやすいです。

Telnetは、Macならbrewで、Ubuntuならaptで入ります。

Macの場合。

```sh
brew install telnet
```

Ubuntu (Windows+WSL)の場合

```sh
sudo apt install inetutils-telnet
```

telnet-sslというものもありますが、今回は扱いません。

## 世界初のウェブサイト

WWWは、1990年に欧州原子核研究機構(CERN)で産声をあげます。ティム・バーナーズ＝リーが世界初のウェブサーバであるCERN httpdを開発し、ウェブサーバが公開されました(一般公開は1991年)。1993年、CERNはWWWの技術を世界に無料で開放します。これによりWWWが爆発的に普及することになります。2013年、WWWの無料公開20周年を記念して、最初のウェブサイトの復元がなされました。[^cern20]

[^cern20]: [CERN celebrates 20 years of a free, open web](https://home.cern/cern-celebrates-20-years-of-a-free-open-web/)

こうして公開されたのが、世界最初のウェブサイト、[http://info.cern.ch/](http://info.cern.ch/)です。最近のウェブサイトはほとんどがHTTPSで公開されており、生のtelnetでは接続できません。しかし、このサイトはHTTPで公開されているため、telnet 80で接続できます。実際にこのサイトにtelnetでアクセスしてみましょう。

なお、最初のウェブサイトはHTTP 0.9で公開されていましたが、今回は事情により1.1で接続します。

## Telnetによる接続

### 接続

Telnetに、`info.cern.ch`を指定し、かつポート80番を使って接続します。

```sh
telnet info.cern.ch 80
```

すると、以下のような画面になり、入力待ちになります。

```sh
Trying 188.184.67.127...
Connected to info.cern.ch.
Escape character is '^]'.
```

この状態で、以下を入力し、最後にエンターキーを二回押します。

```sh
GET / HTTP/1.1
Host: info.cern.ch
```

すると、以下のような出力が返ってきます。

```txt
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 12:03:19 GMT
Server: Apache
Last-Modified: Wed, 05 Feb 2014 16:00:31 GMT
ETag: "286-4f1aadb3105c0"
Accept-Ranges: bytes
Content-Length: 646
Connection: close
Content-Type: text/html

<html><head></head><body><header>
<title>http://info.cern.ch</title>
</header>

<h1>http://info.cern.ch - home of the first website</h1>
<p>From here you can:</p>
<ul>
<li><a href="http://info.cern.ch/hypertext/WWW/TheProject.html">Browse the first website</a></li>
<li><a href="http://line-mode.cern.ch/www/hypertext/WWW/TheProject.html">Browse the first website using the line-mode browser simulator</a></li>
<li><a href="http://home.web.cern.ch/topics/birth-web">Learn about the birth of the web</a></li>
<li><a href="http://home.web.cern.ch/about">Learn about CERN, the physics laboratory where the web was born</a></li>
</ul>
</body></html>
Connection closed by foreign host.
```

順番に見てみましょう。

### HTTPリクエスト

最初に入力した

```sh
GET / HTTP/1.1
Host: info.cern.ch
```

は、HTTPリクエストです。最初にGETとあるのはメソッドの指定で、リソースの取得を要求します。

次に`/`は、どの場所のリソースを要求するかで、ここではルートディレクトリを指定しています。

さらに`HTTP/1.1`で、HTTPのバージョンを指定しています。

最後に、`Host:`はリクエストヘッダで、ホスト名を指定しています。

本来、最初のウェブサーバに実装されていたのは`HTTP/0.9`と呼ばれるもので、バージョン指定もなければHost指定もありませんでした。

しかし、今回のサイト`home.web.cern.ch`が、実は`webafs902.cern.ch`というサイトのエイリアスになっており、これらは同じIPアドレスを共有しています。ちょっと見てみましょう。

```sh
$ dig +short info.cern.ch
webafs902.cern.ch.
188.184.67.127
```

`info.cern.ch`がエイリアスであり、カノニカルネームが`webafs902.cern.ch`であること、IPアドレスが`188.184.67.127`であることなどがわかります。

というわけで、ホスト指定が必要になります(そもそもHTTP 1.1ではHostヘッダは必須)。

当時なら、

```sh
GET /
```

だけを送ればよく、その後、直接レスポンスボディが返ってきました。今はステータス行やレスポンスヘッダが返ってきます。

### ステータス行とレスポンスヘッダ

こちらが送ったリクエストに対して、サーバが返してくる最初の行がステータス行と呼ばれるものです。

```txt
HTTP/1.1 200 OK
```

ここでは、HTTPのバージョンが1.1であること、ステータスコードが200、すなわちリクエストが正常に処理されたことを表しています。

その後にレスポンスヘッダが続きます。

```txt
Date: Mon, 07 Dec 2026 12:03:19 GMT
Server: Apache
Last-Modified: Wed, 05 Feb 2014 16:00:31 GMT
ETag: "286-4f1aadb3105c0"
Accept-Ranges: bytes
Content-Length: 646
Connection: close
Content-Type: text/html
```

それぞれこんな意味です。

| 項目             | 値                              | 意味                                                                                         |
| ---------------- | ------------------------------- | -------------------------------------------------------------------------------------------- |
| `Date`           | `Mon, 07 Dec 2026 12:03:19 GMT` | サーバがレスポンスを生成した日時。                                                           |
| `Server`         | `Apache`                        | ウェブサーバのソフトウェア名。この場合、バージョン情報は公開されていない。                   |
| `Last-Modified`  | `Wed, 05 Feb 2014 16:00:31 GMT` | コンテンツが最後に更新された日時。                                                           |
| `ETag`           | `"286-4f1aadb3105c0"`           | コンテンツの特定のバージョンを識別するための文字列。主にキャッシュの有効性の確認に使われる。 |
| `Accept-Ranges`  | `bytes`                         | バイト単位で範囲を指定して、コンテンツの一部分だけを取得できることを示す。                   |
| `Content-Length` | `646`                           | レスポンスボディのサイズ（646バイト）。                                                      |
| `Connection`     | `close`                         | レスポンスの送信完了後にTCP接続を切断することを示す。                                        |
| `Content-Type`   | `text/html`                     | レスポンスボディのメディアタイプ。この場合はHTML文書であることを示す。                       |

ServerにApacheとありますね。これがウェブサーバです。昔はバージョン情報も返していた気がしますが、最近はセキュリティ対策のためにバージョンは返さないようになりました。Apacheという名前なのに、その実体がhttpdなのは、CERN httpdに由来します(実際には、直接の親はNCSA HTTPd)。

### レスポンスボディ

レスポンスヘッダの後に続くのがレスポンスボディです。今回の場合はHTMLファイルの中身が返ってきます。

```txt
<h1>http://info.cern.ch - home of the first website</h1>
<p>From here you can:</p>
<ul>
<li><a href="http://info.cern.ch/hypertext/WWW/TheProject.html">Browse the first website</a></li>
<li><a href="http://line-mode.cern.ch/www/hypertext/WWW/TheProject.html">Browse the first website using the line-mode browser simulator</a></li>
<li><a href="http://home.web.cern.ch/topics/birth-web">Learn about the birth of the web</a></li>
<li><a href="http://home.web.cern.ch/about">Learn about CERN, the physics laboratory where the web was born</a></li>
</ul>
</body></html>
```

これをブラウザがレンダリングすると、こんな見た目になります。

![cern page](/assets/images/access-first-web-page-via-telnet/cern.png)

まぁこのくらいなら脳内レンダリング余裕ですね。

### 別のページを要求

実際には、`http://info.cern.ch`は最初のウェブサイトそのものではありません。最初のウェブサイトは、`http://info.cern.ch/hypertext/WWW/TheProject.html`として保存されています。これをtelnetで要求してみましょう。

```sh
$ telnet info.cern.ch 80
GET /hypertext/WWW/TheProject.html HTTP/1.1
Host: info.cern.ch

```

こんな出力が返ってきます。

```txt
HTTP/1.1 200 OK
Date: Mon, 07 Dec 2026 12:32:09 GMT
Server: Apache
Last-Modified: Thu, 03 Dec 1992 08:37:20 GMT
ETag: "8a9-291e721905000"
Accept-Ranges: bytes
Content-Length: 2217
Connection: close
Content-Type: text/html

<HEADER>
<TITLE>The World Wide Web project</TITLE>
<NEXTID N="55">
</HEADER>
<BODY>
<H1>World Wide Web</H1>The WorldWideWeb (W3) is a wide-area<A
NAME=0 HREF="WhatIs.html">
hypermedia</A> information retrieval
initiative aiming to give universal
access to a large universe of documents.<P>
Everything there is online about
W3 is linked directly or indirectly
to this document, including an <A
NAME=24 HREF="Summary.html">executive
summary</A> of the project, <A
NAME=29 HREF="Administration/Mailing/Overview.html">Mailing lists</A>
, <A
NAME=30 HREF="Policy.html">Policy</A> , November's  <A
NAME=34 HREF="News/9211.html">W3  news</A> ,
<A
NAME=41 HREF="FAQ/List.html">Frequently Asked Questions</A> .
<DL>
<DT><A
NAME=44 HREF="../DataSources/Top.html">What's out there?</A>
<DD> Pointers to the
world's online information,<A
NAME=45 HREF="../DataSources/bySubject/Overview.html"> subjects</A>
, <A
NAME=z54 HREF="../DataSources/WWW/Servers.html">W3 servers</A>, etc.
<DT><A
NAME=46 HREF="Help.html">Help</A>
<DD> on the browser you are using
<DT><A
NAME=13 HREF="Status.html">Software Products</A>
<DD> A list of W3 project
components and their current state.
(e.g. <A
NAME=27 HREF="LineMode/Browser.html">Line Mode</A> ,X11 <A
NAME=35 HREF="Status.html#35">Viola</A> ,  <A
NAME=26 HREF="NeXT/WorldWideWeb.html">NeXTStep</A>
, <A
NAME=25 HREF="Daemon/Overview.html">Servers</A> , <A
NAME=51 HREF="Tools/Overview.html">Tools</A> ,<A
NAME=53 HREF="MailRobot/Overview.html"> Mail robot</A> ,<A
NAME=52 HREF="Status.html#57">
Library</A> )
<DT><A
NAME=47 HREF="Technical.html">Technical</A>
<DD> Details of protocols, formats,
program internals etc
<DT><A
NAME=40 HREF="Bibliography.html">Bibliography</A>
<DD> Paper documentation
on  W3 and references.
<DT><A
NAME=14 HREF="People.html">People</A>
<DD> A list of some people involved
in the project.
<DT><A
NAME=15 HREF="History.html">History</A>
<DD> A summary of the history
of the project.
<DT><A
NAME=37 HREF="Helping.html">How can I help</A> ?
<DD> If you would like
to support the web..
<DT><A
NAME=48 HREF="../README.html">Getting code</A>
<DD> Getting the code by<A
NAME=49 HREF="LineMode/Defaults/Distribution.html">
anonymous FTP</A> , etc.</A>
</DL>
</BODY>
Connection closed by foreign host.
```

これをレンダリングすると、こんなページになります。

![first page](/assets/images/access-first-web-page-via-telnet/firstpage.png)

まだ画像もない、テキストだけのウェブページです。これが1991年のWWWの世界です。

## おわりに

Telnetを使って、世界初のウェブサイトに接続し、世界初のウェブページを取得してみました。Telnetを使って何かのプロトコルで通信することを「手でしゃべる」と表現します。ある程度の年齢のエンジニアなら、HTTPなりSMTPなりを「手でしゃべった」経験があるかと思います。私もその一人です。

私が大学に入った時、ちょうど大学に情報教育棟ができました。インターネット黎明期であり、そこで初めてインターネットに触れ、感動したものです。大学1,2年は情報棟に入りびたり、自分のホームページを作ったり、C言語でCGIやSSIを作ったりしました。大学3年の時には、家から電話回線で大学にアクセスし、Lynxというテキストブラウザでネットサーフしていたのを思い出します。

もう、ウェブサービスを作るのに、ウェブサーバやデータベースなど、バックエンドの知識は必要なくなるのかもしれません。思えば、もうずっとアセンブリを読み書きしていません。プログラマがアセンブリを読み書きできない、知らないとなっても、特に驚かれることはないと思います。ウェブエンジニアがウェブサーバを知らなくても良い世界になりつつあるのでしょう。そのうち、C++だのRustだのGoだのといった高級言語さえ、直接は触らなくなるのかもしれません。インターネット老人会にはちょっと寂しい気もしますが、その分、開発が抽象化、高速化していくのだと考えると、これも世の流れなのかもしれません。

この記事を、telnetでHTTPだのSMTPだのPOP3だのを手でしゃべったことがある、古きエンジニアが読んで、懐かしんでくれたら幸いです。
