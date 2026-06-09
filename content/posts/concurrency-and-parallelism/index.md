---
title: "今更なConcurrencyとParallelismの話"
date: 2026-06-09
translationKey: "posts/concurrency-and-parallelism"
categories:
  - kotlin
image: "../../images/kotlin.webp"
tags:
  - kotlin
  - coroutine
  - concurrency
  - parallelism
  - go
  - javascript
  - java
---

かなり久しぶりの「今更なシリーズ」です。今回はベンチマークというより、Kotlin Coroutinesを触っている時に何度も混乱しがちなConcurrencyとParallelismの違いを整理してみます。

並行と並列は似ているようで違うものですが、意外と何度も忘れてしまうテーマです。しかも言語やランタイムごとに表現の形が違うので、さらに混乱しやすいです。

Kotlin Coroutinesを使っていると、`launch`、`async`、`withContext`、`Dispatchers.Default`、`Dispatchers.IO`のような概念が出てきます。そして、このあたりを触っていると「Coroutineを使う = 並列処理をしている」と思いやすくなります。

ただ、個人的にはここを少し分けて考えた方がよいと思っています。Coroutineの中心にあるのは、まず並列性ではなく並行性です。もちろん使い方によっては複数スレッド上で実際に同時実行されることもありますが、Coroutineそのものを「CPUコアを使って並列化する道具」と見ると、かなり話がずれてしまいます。

今回は、Kotlin Coroutinesを題材にしてConcurrencyとParallelismをもう一度整理してみます。

## ConcurrencyとParallelism

まず用語を分けます。

Concurrency、つまり並行性は、複数の作業を効率よく扱う能力です。実際には一つのCPUコアでしか動いていなくても、作業を中断したり再開したりしながら、複数の処理が同時に進んでいるように扱えます。

例えば、以下のような処理があるとします。

- API呼び出しA
- API呼び出しB

この二つを同じタイミングで開始した場合、Aのレスポンスを待っている間にBのリクエストを出せます。Bのレスポンスを待っている間に、また別の処理もできます。待ち時間の間、CPUを占有しないので、その隙間を別の作業に使えるわけです。

一方でParallelism、つまり並列性は、複数の作業を本当に同時に実行することです。8コアCPUであれば、Task AをCore 1で、Task BをCore 2で、Task CをCore 3で実行するようなイメージです。

簡単にまとめると、以下のようになります。

| 概念 | 意味 |
|---|---|
| Concurrency | 複数の作業を効率よく扱う |
| Parallelism | 複数の作業を実際に同時実行する |

この二つは似ていますが、同じではありません。並行に扱えるからといって、必ず並列に実行されているわけではないです。

## CoroutineはまずConcurrencyのための道具

Kotlinの[Coroutines basics](https://kotlinlang.org/docs/coroutines-basics.html)でも説明されている通り、Coroutineは中断可能な計算です。言い換えると、途中で止まり、あとで続きを再開できる処理単位です。

なので、Coroutineをかなり単純化して見ると、以下のようなものだと思っています。

> 作業を中断し、あとで続きから実行できる状態機械

ここで大事なのは、Coroutineそのものはスレッドではないということです。Coroutineはどこかのスレッド上で実行されますが、Coroutine自体がOSスレッドを持っているわけではありません。

構造としては、だいたい以下のように考えると分かりやすいです。

```text
Coroutine
-> Dispatcher
-> Thread
-> CPU Core
```

Coroutineをどのスレッドで実行するかは[Coroutine dispatcher](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html)が決めます。そして、そのスレッドが最終的にCPUコア上で実行されます。

つまりCoroutineは「処理の単位」であり、Dispatcherは「どこで実行するか」を決めるものです。この二つを混ぜて考えると、Coroutineと並列処理の関係が分かりにくくなります。

## Dispatcherを指定しない場合

例えば、以下のようなコードを書いたとします。

```kotlin
runBlocking {
    launch {
        println(Thread.currentThread().name)
    }
    launch {
        println(Thread.currentThread().name)
    }
}
```

この場合、二つの`launch`は基本的に親である`runBlocking`のコンテキストを継承します。つまり、別のDispatcherを指定していないので、同じスレッド上で動くことになります。

状態としてはこうです。

```text
Coroutine: 2
Thread: 1
```

ここで、次のようなコードを考えてみます。

```kotlin
runBlocking {
    launch {
        println("A1")
        delay(1_000)
        println("A2")
    }

    launch {
        println("B1")
        delay(1_000)
        println("B2")
    }
}
```

実行すると、おおよそ以下のような順番になります。

```text
A1
B1
A2
B2
```

これは`delay()`がスレッドをブロックしないためです。AのCoroutineが`delay()`で中断している間、同じスレッドでBのCoroutineを実行できます。

ここで起きているのは、並列実行というより並行処理です。一つのスレッドしかなくても、待っている時間を別のCoroutineに渡すことで、複数の作業が進んでいるように扱えます。

## launchとasync

Coroutineを起動する時によく使うのが`launch`と`async`です。この二つも混同されやすいですが、役割はかなり違います。

`launch`は、結果を返さない作業を始めるためのものです。

```kotlin
coroutineScope {
    launch {
        sendNotification()
    }
}
```

戻り値は`Job`です。結果の値ではなく、そのCoroutineのライフサイクルを扱うためのハンドルだと考えると分かりやすいです。

一方で`async`は、結果が必要な作業を始めるためのものです。

```kotlin
coroutineScope {
    val user = async {
        loadUser()
    }

    println(user.await())
}
```

戻り値は`Deferred<T>`です。Javaの`Future`に近い感覚で、あとから`await()`して結果を取り出します。

ただし、`async`を使ったからといって、必ずCPU上で並列に実行されるわけではありません。親のDispatcher、実行中のスレッド数、処理内容によって、並行に見えるだけの場合もあります。

## withContextは新しい兄弟タスクではない

初めてCoroutineを書く時に混乱しやすいのが`withContext`です。

```kotlin
val user = withContext(Dispatchers.IO) {
    repository.findUser()
}
```

これは「新しい作業を同時に開始する」というより、現在のCoroutineの実行コンテキストを一時的に切り替える処理です。上の例では、現在のCoroutineが`Dispatchers.IO`へ移動し、ブロックの処理が終わったら元の流れへ戻ります。

そのため、以下のコードは順次実行です。

```kotlin
val a = withContext(Dispatchers.IO) {
    loadA()
}

val b = withContext(Dispatchers.IO) {
    loadB()
}
```

`loadA()`が終わってから、`loadB()`が始まります。

一方で、二つの処理を同時に開始したいなら、以下のように`async`で子Coroutineを二つ作ります。

```kotlin
coroutineScope {
    val a = async(Dispatchers.IO) {
        loadA()
    }

    val b = async(Dispatchers.IO) {
        loadB()
    }

    Result(
        a = a.await(),
        b = b.await()
    )
}
```

この場合、`loadA()`と`loadB()`は同じ親スコープの中で同時に開始されます。目的は、待ち時間を重ねることです。

## Concurrencyを使う場面

Concurrencyが効くのは、待ち時間が大きい処理です。

例えば以下のようなものです。

- HTTP呼び出し
- DB照会
- Redis照会
- S3アクセス
- Pub/Sub

サーバーサイドでは、このような処理がかなり多いです。CPUが忙しいというより、外部システムからの応答を待っている時間が長いです。

例えば、ユーザー情報と投稿一覧を別々のAPIから取得する場合を考えます。

```kotlin
suspend fun loadPage(): Page = coroutineScope {
    val user = async {
        userApi.getUser()
    }

    val posts = async {
        postApi.getPosts()
    }

    Page(
        user = user.await(),
        posts = posts.await()
    )
}
```

ここでやりたいのは、CPUをたくさん使うことではありません。APIの待ち時間を重ねることです。

例えば、API Aが500ms、API Bも500msかかるとします。直列に呼ぶと、単純には1000msです。しかし二つを同時に開始できれば、理想的には500ms前後で済みます。

```text
直列: 500ms + 500ms = 1000ms
並行: max(500ms, 500ms) = 500ms
```

もちろん実際には通信、スケジューリング、タイムアウト、接続プールなどのコストがあります。ただ、基本的な考え方は「待ち時間を重ねる」です。

## Parallelismを使う場面

Parallelismが効くのは、CPU計算が大きい処理です。

例えば以下のようなものです。

- 画像リサイズ
- 動画エンコード
- 圧縮
- 暗号化
- 大規模な数値計算

この場合、待っている時間を重ねるというより、複数のCPUコアを使って計算を進めたいです。そのため、`Dispatchers.Default`のようなCPU向けのDispatcherを使うことになります。

```kotlin
coroutineScope {
    repeat(8) {
        launch(Dispatchers.Default) {
            encodeVideo()
        }
    }
}
```

ここでの目的は、複数のコアを使うことです。もしCPUコアが十分にあり、処理が独立していて、スケジューリングやデータ共有のコストが支配的でなければ、実際に並列実行による短縮を期待できます。

逆に、CPU計算を無制限に`async`や`launch`で増やすと、単にスレッドプールを詰まらせたり、コンテキストスイッチのコストを増やしたりします。並列化できるから全部並列にする、ではなく、どれくらいの並列度が適切かを考える必要があります。

## サーバー開発ではどちらが重要か

KtorやSpring WebFluxのようなサーバーアプリケーションでは、多くの場合、ボトルネックは以下のようなものです。

- HTTP
- DB
- Redis
- 外部API

つまりCPUよりも待ち時間の方が大きいケースが多いです。もちろん、画像処理やエンコード、暗号化、重い集計などをリクエスト中に行うなら、Parallelismも重要になります。

ただ、一般的なバックエンドAPIでは、まず効くのはConcurrencyです。

```text
Concurrency: とても重要
Parallelism: 一部のCPU重い処理で重要
```

この感覚を持っていると、Coroutineの使い方もかなり整理されます。HTTPやDBの待ち時間を重ねるために`async`を使うのか、CPU計算を複数コアに分けるために`Dispatchers.Default`を使うのか。目的が違えば、書き方も見るべきリスクも変わります。

## 他の言語ではどう見えるか

ここまでKotlin Coroutinesを中心に見てきましたが、同じConcurrencyとParallelismでも、言語によって見え方がかなり変わります。なので最後に、少しだけ他の言語の例も置いておきます。ここでは深く掘り下げず、次回以降のテーマとして残しておきます。

Goの場合、まず思い浮かぶのはGoroutineです。

```go
go fetchUser()
go fetchPosts()
```

この書き方だけを見ると、かなり自然に「同時に実行している」ように見えます。実際、Goroutineは軽量で、たくさん起動しやすい仕組みです。ただし、これもConcurrencyとParallelismを分けて考える必要があります。Goroutineを複数起動したからといって、必ず複数CPUコアで同時に走るという意味ではありません。Goのruntime schedulerがGoroutineをOSスレッドに載せ、そのスレッドがCPUコア上で実行されます。

JavaScriptの場合は、また違います。ブラウザやNode.jsではイベントループのイメージが強いです。

```javascript
const userPromise = fetchUser()
const postsPromise = fetchPosts()

const [user, posts] = await Promise.all([userPromise, postsPromise])
```

この場合も、主な価値は待ち時間を重ねることです。`Promise.all`でHTTPリクエストを同時に待てますが、JavaScriptのメインスレッドで重いCPU処理を走らせると、その間イベントループは詰まります。つまり、非同期に書けることと、CPU計算が並列に進むことは別です。本当にCPU並列が必要なら、Web WorkerやNode.jsのworker threadsのような別の仕組みを考えることになります。

Javaでは、Non-blocking IOやReactive Streams、Spring WebFluxのような文脈で語られることが多いです。ざっくり言えば、少ないスレッドで多くのIO待ちを扱うための考え方です。

```java
Mono.zip(loadUser(), loadPosts())
    .map(tuple -> new Page(tuple.getT1(), tuple.getT2()));
```

ここでも目的は、CPUコアを増やして計算を分散することではなく、IO待ちでスレッドを塞がないことです。一方で、Javaには従来のスレッドプール、`CompletableFuture`、parallel stream、そしてvirtual threadsのように、また別の文脈でConcurrencyを扱う道具もあります。このあたりはKotlin Coroutine、GoのGoroutine、JavaScriptのイベントループと比較するとかなり面白いので、別の記事で改めて整理したいと思っています。

結局、言語ごとに表面のAPIは違います。ただ、判断軸はかなり似ています。これは待ち時間を重ねたいのか、それともCPU計算を同時に進めたいのか。この問いを持っておくと、`async`、Goroutine、Promise、Non-blocking APIの見え方が少し揃ってくると思います。

## 1コアCPUではどうなるか

1コアCPUでは、CPU上のParallelismは基本的に存在しません。

例えば、以下のようなコードを書いたとします。

```kotlin
coroutineScope {
    launch(Dispatchers.Default) {
        heavyTaskA()
    }

    launch(Dispatchers.Default) {
        heavyTaskB()
    }
}
```

1コアしかないなら、実際には以下のように交互に実行されるだけです。

```text
Aを少し実行
-> Bを少し実行
-> Aを少し実行
-> Bを少し実行
```

つまり、Concurrencyはありますが、CPU上のParallelismはありません。

ただし、IO処理ではそれでも意味があります。

```kotlin
coroutineScope {
    val first = async {
        httpCall1()
    }

    val second = async {
        httpCall2()
    }

    first.await() to second.await()
}
```

HTTPの応答待ち時間はCPUを占有しません。なので1コアでも、HTTP1の待ち時間とHTTP2の待ち時間を重ねることはできます。

この意味で、1コア環境でもCoroutineには十分な価値があります。ただし、その価値は「CPUを並列に使う」ことではなく、「待ち時間を効率よく扱う」ことにあります。

## 最後に

Kotlin Coroutinesを使う時、個人的に一番実用的な整理は以下の一文です。

> 待つ処理はConcurrencyで扱い、計算する処理はParallelismを考える。

`launch`や`async`を書くと、何となく並列処理をしている気分になります。しかし、本当にCPUコア上で同時に走っているのか、それとも待ち時間をうまく重ねているだけなのかは分けて考えた方がいいです。

実際のサーバー開発では、DB、HTTP、Redis、外部APIの待ち時間が支配的なことが多いです。だからこそ、Coroutineの価値は「たくさんのCPU計算を並列化する」ことよりも、「待っている処理を分かりやすいコードで並行に扱う」ことにあります。

もちろんCPU重い処理ではParallelismも必要です。ただ、その時は`Dispatchers.Default`、並列度、共有状態、キャンセル、タイムアウトを含めて別の設計問題として考えるべきです。

Coroutineは魔法の並列処理装置ではありません。中断と再開をうまく扱うための仕組みです。その前提を忘れないだけで、`launch`、`async`、`withContext`の使い分けもかなり見通しがよくなると思います。

では、また！
