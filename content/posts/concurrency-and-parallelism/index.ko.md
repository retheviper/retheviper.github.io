---
title: "다시 보는 Concurrency와 Parallelism"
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

꽤 오랜만의 "다시 보는" 시리즈입니다. 이번에는 벤치마크라기보다, Kotlin Coroutines를 만질 때 몇 번이고 헷갈리기 쉬운 Concurrency와 Parallelism의 차이를 정리해보려고 합니다.

병행과 병렬은 비슷한 듯 보여도 다른 개념인데, 의외로 몇 번이고 다시 헷갈리게 되는 주제입니다. 게다가 언어나 런타임마다 표현되는 형태가 다르기 때문에 더 혼란스러워지기 쉽습니다.

Kotlin Coroutines를 사용하다 보면 `launch`, `async`, `withContext`, `Dispatchers.Default`, `Dispatchers.IO` 같은 개념이 등장합니다. 그리고 이 주변을 다루다 보면 "Coroutine을 쓴다 = 병렬 처리를 한다"라고 생각하기 쉬워집니다.

하지만 개인적으로는 이 부분을 조금 나눠서 생각하는 편이 좋다고 생각합니다. Coroutine의 중심에 있는 것은 우선 병렬성이 아니라 병행성입니다. 물론 사용 방식에 따라 여러 스레드 위에서 실제로 동시에 실행될 수도 있지만, Coroutine 자체를 "CPU 코어를 써서 병렬화하는 도구"로 보면 이야기가 꽤 어긋납니다.

이번에는 Kotlin Coroutines를 소재로 Concurrency와 Parallelism을 다시 정리해보려고 합니다.

## Concurrency와 Parallelism

먼저 용어를 나눠봅니다.

Concurrency, 즉 병행성은 여러 작업을 효율적으로 다루는 능력입니다. 실제로는 하나의 CPU 코어에서만 동작하더라도, 작업을 중단했다가 다시 이어가면서 여러 처리가 동시에 진행되는 것처럼 다룰 수 있습니다.

예를 들어 다음과 같은 처리가 있다고 해봅니다.

- API 호출 A
- API 호출 B

이 둘을 같은 타이밍에 시작하면, A의 응답을 기다리는 동안 B의 요청을 보낼 수 있습니다. B의 응답을 기다리는 동안에는 또 다른 처리도 할 수 있습니다. 대기 시간 동안 CPU를 점유하지 않으므로, 그 빈 시간을 다른 작업에 사용할 수 있는 것입니다.

반면 Parallelism, 즉 병렬성은 여러 작업을 정말로 동시에 실행하는 것입니다. 8코어 CPU라면 Task A를 Core 1에서, Task B를 Core 2에서, Task C를 Core 3에서 실행하는 식의 이미지입니다.

간단히 정리하면 다음과 같습니다.

| 개념 | 의미 |
|---|---|
| Concurrency | 여러 작업을 효율적으로 다룬다 |
| Parallelism | 여러 작업을 실제로 동시에 실행한다 |

이 둘은 비슷하지만 같지는 않습니다. 병행으로 다룰 수 있다고 해서 반드시 병렬로 실행되고 있는 것은 아닙니다.

## Coroutine은 먼저 Concurrency를 위한 도구

Kotlin의 [Coroutines basics](https://kotlinlang.org/docs/coroutines-basics.html)에서도 설명하듯이, Coroutine은 중단 가능한 계산입니다. 다시 말해, 중간에 멈췄다가 나중에 이어서 재개할 수 있는 처리 단위입니다.

그래서 Coroutine을 꽤 단순화해서 보면, 다음과 같은 것이라고 생각합니다.

> 작업을 중단하고, 나중에 이어서 실행할 수 있는 상태 머신

여기서 중요한 점은 Coroutine 자체가 스레드는 아니라는 것입니다. Coroutine은 어떤 스레드 위에서 실행되지만, Coroutine 자체가 OS 스레드를 가지고 있는 것은 아닙니다.

구조로 보면 대략 다음과 같이 생각하면 이해하기 쉽습니다.

```text
Coroutine
-> Dispatcher
-> Thread
-> CPU Core
```

Coroutine을 어떤 스레드에서 실행할지는 [Coroutine dispatcher](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html)가 결정합니다. 그리고 그 스레드가 최종적으로 CPU 코어 위에서 실행됩니다.

즉 Coroutine은 "처리의 단위"이고, Dispatcher는 "어디서 실행할지"를 정하는 것입니다. 이 둘을 섞어서 생각하면 Coroutine과 병렬 처리의 관계가 이해하기 어려워집니다.

## Dispatcher를 지정하지 않는 경우

예를 들어 다음과 같은 코드를 작성했다고 해봅니다.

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

이 경우 두 `launch`는 기본적으로 부모인 `runBlocking`의 컨텍스트를 상속합니다. 즉, 별도의 Dispatcher를 지정하지 않았기 때문에 같은 스레드 위에서 동작합니다.

상태로 보면 이렇습니다.

```text
Coroutine: 2
Thread: 1
```

여기서 다음과 같은 코드를 생각해봅니다.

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

실행하면 대략 다음과 같은 순서가 됩니다.

```text
A1
B1
A2
B2
```

이는 `delay()`가 스레드를 블로킹하지 않기 때문입니다. A의 Coroutine이 `delay()`로 중단되어 있는 동안, 같은 스레드에서 B의 Coroutine을 실행할 수 있습니다.

여기서 일어나고 있는 것은 병렬 실행이라기보다 병행 처리입니다. 하나의 스레드만 있어도, 기다리는 시간을 다른 Coroutine에게 넘기면서 여러 작업이 진행되는 것처럼 다룰 수 있습니다.

## launch와 async

Coroutine을 시작할 때 자주 사용하는 것이 `launch`와 `async`입니다. 이 둘도 혼동하기 쉽지만 역할은 꽤 다릅니다.

`launch`는 결과를 반환하지 않는 작업을 시작하기 위한 것입니다.

```kotlin
coroutineScope {
    launch {
        sendNotification()
    }
}
```

반환값은 `Job`입니다. 결과값이 아니라 그 Coroutine의 라이프사이클을 다루기 위한 핸들이라고 생각하면 이해하기 쉽습니다.

반면 `async`는 결과가 필요한 작업을 시작하기 위한 것입니다.

```kotlin
coroutineScope {
    val user = async {
        loadUser()
    }

    println(user.await())
}
```

반환값은 `Deferred<T>`입니다. Java의 `Future`와 비슷한 감각으로, 나중에 `await()`해서 결과를 꺼냅니다.

다만 `async`를 사용했다고 해서 반드시 CPU 위에서 병렬로 실행되는 것은 아닙니다. 부모 Dispatcher, 실행 중인 스레드 수, 처리 내용에 따라 병행으로 보일 뿐인 경우도 있습니다.

## withContext는 새로운 형제 작업이 아니다

처음 Coroutine을 작성할 때 헷갈리기 쉬운 것이 `withContext`입니다.

```kotlin
val user = withContext(Dispatchers.IO) {
    repository.findUser()
}
```

이는 "새로운 작업을 동시에 시작한다"라기보다, 현재 Coroutine의 실행 컨텍스트를 일시적으로 바꾸는 처리입니다. 위 예에서는 현재 Coroutine이 `Dispatchers.IO`로 이동하고, 블록의 처리가 끝나면 원래 흐름으로 돌아옵니다.

따라서 다음 코드는 순차 실행입니다.

```kotlin
val a = withContext(Dispatchers.IO) {
    loadA()
}

val b = withContext(Dispatchers.IO) {
    loadB()
}
```

`loadA()`가 끝난 뒤에 `loadB()`가 시작됩니다.

반면 두 처리를 동시에 시작하고 싶다면 다음처럼 `async`로 자식 Coroutine을 두 개 만듭니다.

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

이 경우 `loadA()`와 `loadB()`는 같은 부모 스코프 안에서 동시에 시작됩니다. 목적은 대기 시간을 겹치는 것입니다.

## Concurrency를 사용하는 경우

Concurrency가 효과적인 것은 대기 시간이 큰 처리입니다.

예를 들면 다음과 같은 것들입니다.

- HTTP 호출
- DB 조회
- Redis 조회
- S3 접근
- Pub/Sub

서버 사이드에서는 이런 처리가 꽤 많습니다. CPU가 바쁘다기보다 외부 시스템의 응답을 기다리는 시간이 깁니다.

예를 들어 사용자 정보와 게시글 목록을 각각 다른 API에서 가져오는 경우를 생각해봅니다.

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

여기서 하고 싶은 것은 CPU를 많이 쓰는 것이 아닙니다. API의 대기 시간을 겹치는 것입니다.

예를 들어 API A가 500ms, API B도 500ms 걸린다고 해봅니다. 직렬로 호출하면 단순히 1000ms입니다. 하지만 둘을 동시에 시작할 수 있다면 이상적으로는 500ms 전후로 끝납니다.

```text
직렬: 500ms + 500ms = 1000ms
병행: max(500ms, 500ms) = 500ms
```

물론 실제로는 통신, 스케줄링, 타임아웃, 커넥션 풀 등의 비용이 있습니다. 그래도 기본적인 사고방식은 "대기 시간을 겹친다"입니다.

## Parallelism을 사용하는 경우

Parallelism이 효과적인 것은 CPU 계산이 큰 처리입니다.

예를 들면 다음과 같은 것들입니다.

- 이미지 리사이징
- 동영상 인코딩
- 압축
- 암호화
- 대규모 수치 계산

이 경우에는 기다리는 시간을 겹친다기보다, 여러 CPU 코어를 사용해 계산을 진행하고 싶습니다. 그래서 `Dispatchers.Default` 같은 CPU용 Dispatcher를 사용하게 됩니다.

```kotlin
coroutineScope {
    repeat(8) {
        launch(Dispatchers.Default) {
            encodeVideo()
        }
    }
}
```

여기서의 목적은 여러 코어를 사용하는 것입니다. CPU 코어가 충분하고, 처리가 서로 독립적이며, 스케줄링이나 데이터 공유 비용이 지배적이지 않다면 실제 병렬 실행에 의한 단축을 기대할 수 있습니다.

반대로 CPU 계산을 무제한으로 `async`나 `launch`로 늘리면, 단순히 스레드 풀을 막거나 컨텍스트 스위칭 비용을 늘릴 수 있습니다. 병렬화할 수 있으니 전부 병렬화한다가 아니라, 어느 정도의 병렬도가 적절한지 생각할 필요가 있습니다.

## 서버 개발에서는 어느 쪽이 중요한가

Ktor나 Spring WebFlux 같은 서버 애플리케이션에서는 많은 경우 병목이 다음과 같은 것들입니다.

- HTTP
- DB
- Redis
- 외부 API

즉 CPU보다 대기 시간이 더 큰 경우가 많습니다. 물론 이미지 처리, 인코딩, 암호화, 무거운 집계 등을 요청 중에 수행한다면 Parallelism도 중요해집니다.

하지만 일반적인 백엔드 API에서는 먼저 효과가 있는 것은 Concurrency입니다.

```text
Concurrency: 매우 중요
Parallelism: 일부 CPU가 무거운 처리에서 중요
```

이 감각을 가지고 있으면 Coroutine의 사용 방식도 꽤 정리됩니다. HTTP나 DB의 대기 시간을 겹치기 위해 `async`를 쓰는지, CPU 계산을 여러 코어에 나누기 위해 `Dispatchers.Default`를 쓰는지. 목적이 다르면 작성 방식도, 봐야 할 리스크도 달라집니다.

## 다른 언어에서는 어떻게 보일까

여기까지 Kotlin Coroutines를 중심으로 봤지만, 같은 Concurrency와 Parallelism이라도 언어에 따라 보이는 방식은 꽤 달라집니다. 그래서 마지막으로 다른 언어의 예시도 조금만 덧붙여둡니다. 여기서는 깊게 파고들지 않고, 다음 글의 소재로 남겨두려고 합니다.

Go라면 먼저 떠오르는 것은 Goroutine입니다.

```go
go fetchUser()
go fetchPosts()
```

이 코드만 보면 꽤 자연스럽게 "동시에 실행하고 있다"는 느낌이 듭니다. 실제로 Goroutine은 가볍고 많이 시작하기 쉬운 구조입니다. 다만 이것도 Concurrency와 Parallelism을 나눠서 생각해야 합니다. Goroutine을 여러 개 시작했다고 해서 반드시 여러 CPU 코어에서 동시에 실행된다는 뜻은 아닙니다. Go의 runtime scheduler가 Goroutine을 OS 스레드에 올리고, 그 스레드가 CPU 코어 위에서 실행됩니다.

JavaScript의 경우는 또 다릅니다. 브라우저나 Node.js에서는 이벤트 루프의 이미지가 강합니다.

```javascript
const userPromise = fetchUser()
const postsPromise = fetchPosts()

const [user, posts] = await Promise.all([userPromise, postsPromise])
```

이 경우에도 주된 가치는 대기 시간을 겹치는 것입니다. `Promise.all`로 HTTP 요청을 동시에 기다릴 수 있지만, JavaScript의 메인 스레드에서 무거운 CPU 처리를 실행하면 그동안 이벤트 루프는 막힙니다. 즉 비동기로 작성할 수 있다는 것과 CPU 계산이 병렬로 진행된다는 것은 별개입니다. 정말 CPU 병렬이 필요하다면 Web Worker나 Node.js의 worker threads 같은 별도의 구조를 고려해야 합니다.

Java에서는 Non-blocking IO나 Reactive Streams, Spring WebFlux 같은 문맥에서 이야기되는 경우가 많습니다. 대략 말하면, 적은 수의 스레드로 많은 IO 대기를 다루기 위한 사고방식입니다.

```java
Mono.zip(loadUser(), loadPosts())
    .map(tuple -> new Page(tuple.getT1(), tuple.getT2()));
```

여기서도 목적은 CPU 코어를 늘려 계산을 분산하는 것이 아니라, IO 대기 때문에 스레드를 막지 않는 것입니다. 한편 Java에는 기존 스레드 풀, `CompletableFuture`, parallel stream, 그리고 virtual threads처럼 또 다른 문맥에서 Concurrency를 다루는 도구도 있습니다. 이 부분은 Kotlin Coroutine, Go의 Goroutine, JavaScript의 이벤트 루프와 비교하면 꽤 재미있기 때문에, 별도의 글에서 다시 정리해보고 싶습니다.

결국 언어마다 겉으로 보이는 API는 다릅니다. 하지만 판단 기준은 꽤 비슷합니다. 대기 시간을 겹치고 싶은 것인지, 아니면 CPU 계산을 동시에 진행하고 싶은 것인지. 이 질문을 가지고 있으면 `async`, Goroutine, Promise, Non-blocking API를 보는 관점이 조금 정리된다고 생각합니다.

## 1코어 CPU에서는 어떻게 될까

1코어 CPU에서는 CPU 위의 Parallelism은 기본적으로 존재하지 않습니다.

예를 들어 다음과 같은 코드를 작성했다고 해봅니다.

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

1코어밖에 없다면 실제로는 다음처럼 번갈아 실행될 뿐입니다.

```text
A를 조금 실행
-> B를 조금 실행
-> A를 조금 실행
-> B를 조금 실행
```

즉 Concurrency는 있지만, CPU 위의 Parallelism은 없습니다.

하지만 IO 처리에서는 그래도 의미가 있습니다.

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

HTTP의 응답 대기 시간은 CPU를 점유하지 않습니다. 따라서 1코어에서도 HTTP1의 대기 시간과 HTTP2의 대기 시간을 겹칠 수 있습니다.

이런 의미에서 1코어 환경에서도 Coroutine은 충분한 가치가 있습니다. 다만 그 가치는 "CPU를 병렬로 쓴다"가 아니라 "대기 시간을 효율적으로 다룬다"에 있습니다.

## 마지막으로

Kotlin Coroutines를 사용할 때 개인적으로 가장 실용적인 정리는 다음 한 문장입니다.

> 기다리는 처리는 Concurrency로 다루고, 계산하는 처리는 Parallelism을 고려한다.

`launch`나 `async`를 쓰면 왠지 병렬 처리를 하고 있는 기분이 듭니다. 하지만 정말 CPU 코어 위에서 동시에 돌고 있는지, 아니면 대기 시간을 잘 겹치고 있을 뿐인지는 나눠서 생각하는 편이 좋습니다.

실제 서버 개발에서는 DB, HTTP, Redis, 외부 API의 대기 시간이 지배적인 경우가 많습니다. 그렇기 때문에 Coroutine의 가치는 "많은 CPU 계산을 병렬화하는 것"보다 "기다리는 처리를 읽기 쉬운 코드로 병행해서 다루는 것"에 있습니다.

물론 CPU가 무거운 처리에서는 Parallelism도 필요합니다. 다만 그때는 `Dispatchers.Default`, 병렬도, 공유 상태, 취소, 타임아웃까지 포함한 별도의 설계 문제로 생각해야 합니다.

Coroutine은 마법 같은 병렬 처리 장치가 아닙니다. 중단과 재개를 잘 다루기 위한 구조입니다. 이 전제를 잊지 않는 것만으로도 `launch`, `async`, `withContext`의 구분이 훨씬 선명해진다고 생각합니다.

그럼, 또 만나요!
