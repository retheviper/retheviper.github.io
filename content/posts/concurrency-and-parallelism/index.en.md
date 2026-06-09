---
title: "A Late Look at Concurrency and Parallelism"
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

This is the first entry in the "late to the topic" series in quite a while. This time, rather than doing a benchmark, I want to organize the difference between Concurrency and Parallelism, which is something I keep getting confused about when touching Kotlin Coroutines.

Concurrency and parallelism look similar, but they are different ideas. They are also topics I somehow end up forgetting again and again. On top of that, each language and runtime expresses them differently, which makes the confusion even easier.

When using Kotlin Coroutines, concepts like `launch`, `async`, `withContext`, `Dispatchers.Default`, and `Dispatchers.IO` appear quite often. Once you start touching this area, it becomes easy to think "using coroutines = doing parallel processing."

Personally, I think it is better to separate those ideas a bit. What sits at the center of coroutines is first concurrency, not parallelism. Of course, depending on how you use them, coroutines can actually run at the same time on multiple threads. But if you see coroutines themselves as a tool for parallelizing work across CPU cores, the discussion starts to drift.

This time, I want to use Kotlin Coroutines as the example and organize Concurrency and Parallelism again.

## Concurrency and Parallelism

First, let's separate the terms.

Concurrency is the ability to handle multiple tasks efficiently. Even when everything is actually running on a single CPU core, tasks can be suspended and resumed so that multiple pieces of work look like they are progressing at the same time.

For example, imagine the following work.

- API call A
- API call B

If you start both around the same time, you can send request B while waiting for the response from A. While waiting for B, you can do something else again. Waiting does not occupy the CPU, so that gap can be used for other work.

Parallelism, on the other hand, means actually executing multiple tasks at the same time. On an 8-core CPU, this is the image of running Task A on Core 1, Task B on Core 2, and Task C on Core 3.

In short:

| Concept | Meaning |
|---|---|
| Concurrency | Handling multiple tasks efficiently |
| Parallelism | Actually executing multiple tasks at the same time |

These two are similar, but not the same. Just because work can be handled concurrently does not mean it is necessarily being executed in parallel.

## Coroutines are first a tool for Concurrency

As Kotlin's [Coroutines basics](https://kotlinlang.org/docs/coroutines-basics.html) explains, a coroutine is a suspendable computation. In other words, it is a unit of work that can stop in the middle and later resume from where it left off.

If I simplify coroutines quite a bit, I think of them like this:

> A state machine that can suspend work and later continue from that point.

The important point here is that a coroutine itself is not a thread. A coroutine runs on some thread, but the coroutine itself does not own an OS thread.

Structurally, it is easier to think of it like this:

```text
Coroutine
-> Dispatcher
-> Thread
-> CPU Core
```

The [Coroutine dispatcher](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html) decides which thread a coroutine runs on. Then that thread ultimately runs on a CPU core.

So a coroutine is a "unit of work," while a dispatcher decides "where it runs." If you mix these two together, the relationship between coroutines and parallel processing becomes hard to understand.

## What happens without specifying a Dispatcher

For example, suppose you write this code:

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

In this case, the two `launch` blocks basically inherit the context of their parent, `runBlocking`. Since no separate dispatcher is specified, they run on the same thread.

The state is roughly this:

```text
Coroutine: 2
Thread: 1
```

Now consider the following code.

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

When executed, the order will usually look like this:

```text
A1
B1
A2
B2
```

This is because `delay()` does not block the thread. While coroutine A is suspended by `delay()`, coroutine B can run on the same thread.

What is happening here is concurrency rather than parallel execution. Even with only one thread, waiting time can be handed over to another coroutine, making multiple tasks progress.

## launch and async

The builders often used to start coroutines are `launch` and `async`. These two are also easy to confuse, but their roles are quite different.

`launch` starts work that does not return a result.

```kotlin
coroutineScope {
    launch {
        sendNotification()
    }
}
```

It returns a `Job`. It is easier to think of this not as a result value, but as a handle for managing the coroutine's lifecycle.

On the other hand, `async` starts work whose result is needed.

```kotlin
coroutineScope {
    val user = async {
        loadUser()
    }

    println(user.await())
}
```

It returns `Deferred<T>`. It feels similar to Java's `Future`: you call `await()` later to obtain the result.

However, using `async` does not mean the work will always run in parallel on the CPU. Depending on the parent dispatcher, the number of running threads, and the content of the work, it may only be concurrent.

## withContext is not a new sibling task

One thing that is easy to misunderstand when first writing coroutines is `withContext`.

```kotlin
val user = withContext(Dispatchers.IO) {
    repository.findUser()
}
```

This does not really mean "start a new task at the same time." It temporarily changes the execution context of the current coroutine. In the example above, the current coroutine moves to `Dispatchers.IO`, runs the block, and then returns to the original flow.

Therefore, the following code is sequential.

```kotlin
val a = withContext(Dispatchers.IO) {
    loadA()
}

val b = withContext(Dispatchers.IO) {
    loadB()
}
```

`loadB()` starts after `loadA()` finishes.

If you want to start two pieces of work at the same time, create two child coroutines with `async`.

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

In this case, `loadA()` and `loadB()` start at the same time within the same parent scope. The goal is to overlap waiting time.

## When to use Concurrency

Concurrency is effective when waiting time is large.

For example:

- HTTP calls
- DB queries
- Redis queries
- S3 access
- Pub/Sub

Server-side applications have a lot of this kind of work. The CPU is not necessarily busy; the long part is often waiting for another system to respond.

For example, imagine loading user information and a list of posts from two separate APIs.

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

The goal here is not to use a lot of CPU. The goal is to overlap API waiting time.

Suppose API A takes 500ms and API B also takes 500ms. If called sequentially, that is simply 1000ms. But if both can be started together, ideally it finishes in around 500ms.

```text
Sequential: 500ms + 500ms = 1000ms
Concurrent: max(500ms, 500ms) = 500ms
```

Of course, in reality there are costs from networking, scheduling, timeouts, connection pools, and so on. Still, the basic idea is "overlap waiting time."

## When to use Parallelism

Parallelism is effective when CPU computation is large.

For example:

- Image resizing
- Video encoding
- Compression
- Encryption
- Large-scale numerical calculation

In this case, instead of overlapping waiting time, you want to use multiple CPU cores to move the computation forward. That is why you use a CPU-oriented dispatcher like `Dispatchers.Default`.

```kotlin
coroutineScope {
    repeat(8) {
        launch(Dispatchers.Default) {
            encodeVideo()
        }
    }
}
```

The goal here is to use multiple cores. If there are enough CPU cores, the work is independent, and scheduling or shared-data costs do not dominate, you can expect real speedup from parallel execution.

On the other hand, if you increase CPU-heavy work without bounds using `async` or `launch`, you may simply clog the thread pool or increase context-switching cost. It is not "parallelize everything because it can be parallelized." You need to think about the appropriate degree of parallelism.

## Which matters more in server development

In server applications like Ktor or Spring WebFlux, the bottleneck is often something like this:

- HTTP
- DB
- Redis
- External APIs

In other words, waiting time is often larger than CPU time. Of course, if a request performs image processing, encoding, encryption, or heavy aggregation, parallelism also matters.

But for typical backend APIs, concurrency tends to matter first.

```text
Concurrency: very important
Parallelism: important for some CPU-heavy work
```

Once you have this sense, coroutine usage becomes much easier to organize. Are you using `async` to overlap HTTP or DB waiting time, or are you using `Dispatchers.Default` to split CPU work across cores? If the purpose differs, the code style and the risks to watch also differ.

## How it looks in other languages

So far, I have looked mostly at Kotlin Coroutines, but the same Concurrency and Parallelism ideas look quite different depending on the language. So I want to add a few examples from other languages as well. I will not go too deep here, and will leave the details for another post.

In Go, the first thing that comes to mind is Goroutine.

```go
go fetchUser()
go fetchPosts()
```

Looking only at this code, it feels very natural to say that the work is "running at the same time." In practice, Goroutines are lightweight and easy to start in large numbers. But here too, concurrency and parallelism should be separated. Starting multiple Goroutines does not necessarily mean they are running at the same time on multiple CPU cores. Go's runtime scheduler places Goroutines onto OS threads, and those threads run on CPU cores.

JavaScript looks different again. In browsers and Node.js, the event loop is the central image.

```javascript
const userPromise = fetchUser()
const postsPromise = fetchPosts()

const [user, posts] = await Promise.all([userPromise, postsPromise])
```

Here too, the main value is overlapping waiting time. `Promise.all` lets you wait for multiple HTTP requests at the same time, but if you run heavy CPU work on JavaScript's main thread, the event loop is blocked during that work. In other words, being able to write asynchronous code and having CPU computation proceed in parallel are separate things. If real CPU parallelism is needed, you need to consider another mechanism such as Web Workers or Node.js worker threads.

In Java, this is often discussed in the context of Non-blocking IO, Reactive Streams, and Spring WebFlux. Roughly speaking, the idea is to handle a lot of IO waiting with a small number of threads.

```java
Mono.zip(loadUser(), loadPosts())
    .map(tuple -> new Page(tuple.getT1(), tuple.getT2()));
```

Here again, the goal is not to increase CPU cores and distribute computation. The goal is to avoid blocking threads while waiting for IO. At the same time, Java also has other ways of dealing with concurrency, such as traditional thread pools, `CompletableFuture`, parallel streams, and virtual threads. This area becomes quite interesting when compared with Kotlin Coroutines, Go's Goroutines, and JavaScript's event loop, so I want to organize it again in a separate article.

In the end, the surface API differs by language. But the decision axis is quite similar. Are you trying to overlap waiting time, or are you trying to move CPU computation forward at the same time? Keeping that question in mind makes `async`, Goroutines, Promises, and Non-blocking APIs look a little more aligned.

## What happens on a 1-core CPU

On a 1-core CPU, CPU-level parallelism basically does not exist.

For example, suppose you write this code:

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

If there is only one core, in reality the work just alternates like this:

```text
Run A a little
-> Run B a little
-> Run A a little
-> Run B a little
```

In other words, there is concurrency, but there is no CPU-level parallelism.

However, IO work is still meaningful.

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

Waiting for an HTTP response does not occupy the CPU. So even on one core, you can overlap the waiting time of HTTP1 and HTTP2.

In that sense, coroutines are still valuable in a 1-core environment. But the value is not "using the CPU in parallel." It is "handling waiting time efficiently."

## Finally

When using Kotlin Coroutines, the most practical summary for me is this:

> Handle waiting work with Concurrency, and consider Parallelism for computing work.

When you write `launch` or `async`, it somehow feels like you are doing parallel processing. But it is better to separate whether the work is really running at the same time on CPU cores, or whether you are only overlapping waiting time well.

In real server development, waiting for DB, HTTP, Redis, and external APIs often dominates. That is why the value of coroutines is less about "parallelizing lots of CPU computation" and more about "handling waiting work concurrently with readable code."

Of course, CPU-heavy work still needs parallelism. But in that case, you should treat it as a separate design problem that includes `Dispatchers.Default`, the degree of parallelism, shared state, cancellation, and timeouts.

Coroutines are not a magical parallel processing device. They are a mechanism for handling suspension and resumption well. Just remembering that premise makes the distinction between `launch`, `async`, and `withContext` much clearer.

See you next time!
