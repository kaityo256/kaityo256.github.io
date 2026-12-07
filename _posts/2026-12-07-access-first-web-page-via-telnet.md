---
layout: post
title: telnetで世界最初のウェブページにアクセスしてみる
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

WWWは、1990年に欧州原子核研究機構(CERN)で産声をあげます。ティム・バーナーズ＝リーが世界初のウェブサーバであるCERN httpdを開発し、ウェブサーバが公開されました。一般公開は1991年でしたが、1993年にCERNはWWWを世界に無料で開放します。これによりWWWが爆発的に普及することになります。2013年、WWWの無料公開20周年を記念して、最初のウェブサイトの復元がなされました。[^cern20]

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

### ステータス行とレスポンスヘッダ

まず、一番最初の行がステータス行と呼ばれるものです。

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
