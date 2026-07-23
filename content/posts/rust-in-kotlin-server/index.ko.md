---
title: "Kotlin 서버의 CPU 바운드 작업에 Rust를 섞어 봤다"
date: 2026-07-23
translationKey: "posts/rust-in-kotlin-server"
categories:
  - rust
image: "../../images/rust.webp"
tags:
  - rust
  - kotlin
  - ktor
  - jvm
  - benchmark
  - performance
  - ffi
  - jni
---

JVM은 충분히 빠릅니다. Kotlin과 Ktor로 일반적인 Web API를 만들 때 언어나 런타임 성능이 첫 번째 병목이 되는 경우는 그리 많지 않습니다. DB, 네트워크, 캐시, 쿼리, 직렬화, 외부 API처럼 먼저 살펴봐야 할 곳이 많습니다.

그래도 이미지 처리, 압축, 암호화, 대용량 JSON 변환 같은 CPU 바운드 작업에서는 Rust를 일부만 섞으면 어떻게 될지 궁금합니다. 전부 Rust로 다시 작성하는 대신 Kotlin 서버는 그대로 유지하고 무거운 처리만 Rust에 넘기면, 기존 개발 경험을 유지하면서 성능을 높일 수 있을지도 모릅니다.

이번에는 이 의문을 확인하기 위해 Kotlin만 사용한 구현에 더해 FFM, JNI, 자식 프로세스, 별도 HTTP 서비스라는 여러 방법으로 Rust를 호출하고, 동일한 Ktor API를 통해 비교해 봤습니다.

계기 중 하나는 [Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md)라는 글입니다. 이 글은 Node.js 서버의 CPU 바운드 작업을 Rust CLI, Wasm, 네이티브 함수, Rust 서버로 단계적으로 옮기면서 throughput뿐 아니라 메모리 사용량까지 비교합니다. 실제 인프라 구성을 생각한다면 속도뿐 아니라 cold start와 RSS도 중요한 판단 기준이라는 점에 많이 공감했습니다.

이번에 사용한 코드는 [CPUBoundServerBenchmark](https://github.com/retheviper/CPUBoundServerBenchmark)에 올려 두었습니다. 자세한 측정값은 [cpu-bound-summary.md](https://github.com/retheviper/CPUBoundServerBenchmark/blob/main/docs/reports/cpu-bound-summary.md)에서 확인할 수 있습니다.

## 무엇을 비교했나

다음 다섯 가지 구성을 비교했습니다.

| Strategy | Rust와의 경계 | 구현 |
|---|---|---|
| `KOTLIN` | 없음 | `kotlinx.serialization`을 사용하는 Kotlin 구현 |
| `FFM` | 동일 프로세스의 C ABI | JDK Foreign Function & Memory API에서 Rust 호출 |
| `JNI` | 동일 프로세스의 JNI | `ByteArray`를 JNI를 통해 Rust로 전달 |
| `PROCESS` | 자식 프로세스 | 요청마다 Rust worker를 실행하고 표준 입출력으로 통신 |
| `HTTP` | loopback HTTP/1.1 | Ktor에서 Axum/Tokio Rust 서비스 호출 |

처음에는 JSON만 구현했지만, 그것만으로 CPU 바운드 작업 전체를 이야기할 수는 없었습니다. 최종 측정에는 다음 30개 case를 넣었습니다.

- Unicode를 포함한 typed JSON 변환 3종: small, medium, large
- 압축 18종: gzip level 6, zstd level 3, LZ4 fast의 압축·해제 × 64KiB text, 1MiB JSON, 8MiB binary
- password 6종: Argon2id 64MiB·3회·1 lane과 bcrypt cost 10의 hash, 정상 verify, 실패 verify
- image 3종: 640×480 JPEG, 1920×1080 PNG, 3840×2160 WebP를 EXIF orientation 적용 후 300×300 안에 맞는 JPEG quality 82로 변환

Kotlin과 Rust가 사용하는 라이브러리는 다르지만, 입력과 결과의 의미, 파라미터, deterministic fixture는 같도록 구성했습니다. JSON은 field 단위, 압축은 원본 SHA-256, password는 정상·실패 검증 결과, image는 orientation·크기·JPEG 출력을 확인했습니다.

Rust 쪽 FFM, JNI, PROCESS, HTTP는 모두 동일한 `benchmark-core`를 호출합니다. 경계마다 Rust 처리 자체가 달라지면 무엇을 비교하는지 알 수 없으므로, 차이는 가능한 한 호출 방식에만 가뒀습니다.

측정 환경은 Apple M2 Pro 10코어, 메모리 32GiB의 macOS입니다. JDK 26.0.2, Kotlin 2.4.10, Ktor 3.5.1, Rust 1.97.1을 사용했고, compute slot 10개에 동시 실행 수 1, 10, 20, 40을 측정했습니다. 각 셀은 순서를 회전하며 5회 반복했습니다. 대표 7개 profile에는 각 전략의 추정 처리량 50%, 75%, 90%, 100%, 110%를 고정 도착률로 가하는 측정도 추가했습니다.

결과는 775개 집계 셀, 3,875개 raw trial입니다. 부하 전후 750번의 의미론적 검증은 모두 통과했습니다. 다만 부하 중 발생한 429와 500은 성능·용량 결과이므로 숨기지 않고 따로 집계했습니다.

물론 이것은 순수한 언어 벤치마크가 아닙니다. Kotlin과 Rust의 명령 실행 속도뿐 아니라 FFI copy, JNI, 프로세스 실행, HTTP, JSON 구현, Ktor request path까지 포함한, “실제로 이 구성을 채택했을 때의 전체 차이”입니다.

## 측정 결과

동시 실행 수 10에서 각 family 안 case들의 throughput ratio 중앙값을 계산했습니다. 숫자가 1보다 크면 Kotlin보다 빠르고, 작으면 느립니다.

| Family | `FFM` | `JNI` | `PROCESS` | `HTTP` |
|---|---:|---:|---:|---:|
| JSON (3) | 1.271x | 1.280x | 0.088x | 0.354x |
| Compression (18) | 0.843x | 0.907x | 0.347x | 0.429x |
| Password (6) | 1.377x | 1.395x | 1.274x | 1.501x |
| Image (3) | 9.036x | 8.791x | 6.038x | 8.031x |

한 줄로 정리할 수 없는 결과였습니다. JSON에서는 FFM과 JNI가 27~28% 빨랐지만 PROCESS와 HTTP의 경계 비용은 작업보다 컸습니다. 압축에서는 오히려 Kotlin이 FFM보다 약 19%, JNI보다 약 10% 빨랐습니다. Rust라는 언어 이름보다 구체적인 라이브러리, copy, 경계 비용이 더 중요하다는 사례입니다.

Argon2id와 bcrypt에서는 FFM/JNI가 Kotlin보다 약 38~40% 빨랐습니다. PROCESS와 HTTP도 이 family에서는 Kotlin을 앞섰습니다. 연산이 충분히 비싸면 경계 비용의 비중이 작아진다는 뜻이지, loopback HTTP를 권장한다는 뜻은 아닙니다.

이미지는 Rust 쪽이 8~9배 빨랐지만 주의해서 봐야 합니다. Kotlin의 3840×2160 WebP는 동시 실행 수 10에서 설정한 2GiB heap을 소진했고 50개 요청 중 13개가 HTTP 500으로 끝났습니다. 따라서 이 차이는 순수 CPU 속도뿐 아니라 TwelveMonkeys/ImageIO와 Rust `image` 구현의 차이, JVM heap pressure까지 포함한 complete-path 결과입니다. 이것은 오히려 실제 인프라에서 성능과 메모리를 함께 봐야 하는 이유를 잘 보여 줍니다.

FFM/JNI가 Kotlin보다 20% 이상 높은 throughput을 낸 것은 두 전략을 합친 60개 case 비교 중 24개였습니다. workload에 따라 퇴행부터 큰 개선까지 흩어졌으므로, “Rust를 섞으면 항상 빨라진다”는 결론은 성립하지 않습니다.

고정 도착률 측정에서는 많은 구성이 추정 처리량의 90~100% 부근까지 따라갔지만, 110%에서는 429와 latency 증가가 뚜렷해졌습니다. 짧은 측정이라 production capacity 숫자로 쓰기는 어렵지만, closed model만으로는 감춰질 수 있는 포화 지점을 확인할 수 있었습니다.

JMH로 경계만 측정하면 1KiB echo는 FFM이 약 206ns, JNI가 약 618ns였고, no-op은 각각 약 16.3ns와 2.94ns였습니다. 그런데 complete path의 순위는 workload마다 달랐습니다. microbenchmark의 경계 비용만으로 애플리케이션 전체를 예측하기 어렵다는 뜻입니다.

## 메모리 사용량도 봐야 한다

앞서 소개한 [Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md)에서는 최종적으로 서버 전체를 Rust로 다시 작성한 구성이 13MB로 동작했고, Node.js cluster 구성은 1,353MB였다고 보고합니다. 워크로드와 프로세스 구성이 이번 측정과 다르기 때문에 숫자를 직접 비교할 수는 없지만, all-Rust 네이티브 바이너리가 메모리 면에서 큰 이점을 가질 가능성은 잘 보여 줍니다.

동시 실행 수 10의 전체 family에서 관측한 process-tree peak RSS 최댓값은 Kotlin 2,860.6MiB, FFM 3,488.0MiB, JNI 3,477.0MiB, PROCESS 3,163.7MiB, HTTP 3,856.0MiB였습니다. HTTP는 Ktor와 Axum 두 프로세스를 합산합니다. 적어도 이번 구성에서는 JVM 안에 Rust를 섞는다고 메모리가 줄지 않았고, FFM/JNI는 최고점이 Kotlin보다 약 0.6GiB 높았습니다.

이상한 결과는 아닙니다. FFM이나 JNI를 사용해도 JVM 자체는 남아 있고, 이번 JVM은 `-Xms512m -Xmx2g`로 실행했습니다. Rust 함수를 추가한다고 JVM heap이나 runtime이 사라지지는 않습니다. 반대로 Kotlin의 large WebP는 실제로 heap 한계에 닿았습니다. 속도와 RSS를 별개 표로만 볼 것이 아니라, 주어진 memory limit에서 요청을 끝낼 수 있는지도 함께 봐야 합니다.

이 수치도 조심해서 해석해야 합니다. 한 repetition 동안 같은 서버가 여러 workload를 순서대로 처리하므로 앞선 allocation과 JVM의 resident memory가 뒤의 family peak에 영향을 줄 수 있습니다. 또 100ms 간격 process-tree sampling은 짧게 실행되는 PROCESS child를 놓칠 수 있습니다. 따라서 이것은 정확한 family별 steady-state footprint가 아니라, 이번 전체 실행에서 관측한 capacity 신호입니다.

이전에 작성한 [서버리스 환경에서 JVM과 GraalVM Native Image를 비교해 봤다](../serverless-jvm-graalvm-benchmark/)에서도 steady RSS와 cold start는 상주 서버의 throughput과 다른 축이라는 결과가 나왔습니다. Rust도 마찬가지로 네이티브 바이너리의 cold start와 메모리 효율은 매력적이지만, 그 이점을 최대한 얻으려면 JVM 안에 일부만 섞기보다 서비스 전체의 runtime을 바꾸는 편이 더 자연스럽습니다.

실제 인프라에서는 요청 하나의 속도뿐 아니라 다음 요소도 비용에 영향을 줍니다.

- instance 하나의 RSS와 배치할 수 있는 pod 수
- cold start와 scale-to-zero에서 복귀하는 시간
- CPU request / limit과 필요한 instance 수
- 네이티브 라이브러리를 포함한 image size와 배포 방법
- architecture별 build artifact
- 장애 시 추적해야 하는 process와 log의 수

따라서 성능 비교에서 메모리를 보지 않는 선택은 어렵다고 생각합니다. 다만 “Rust는 가볍다”라는 일반론을 그대로 “JVM에 Rust를 추가하면 가벼워진다”로 바꿔 읽지 않는 것도 중요합니다.

## AI로 구현은 쉬워졌지만 운영은 쉬워지지 않는다

이번 FFM, JNI, binary protocol, Axum 서비스는 AI의 도움이 없었다면 훨씬 더 오래 걸렸을 것입니다. Rust에 익숙하지 않아도 compiler error를 읽으며 binding을 만들고, 여러 구현을 동일한 contract에 맞추는 난이도는 이전보다 많이 낮아졌습니다.

하지만 AI가 코드를 작성할 수 있다는 것과 그 구성을 오랫동안 안전하게 운영할 수 있다는 것은 별개의 문제입니다.

FFM에서는 C ABI, pointer, buffer ownership, free 함수, `Arena`의 lifetime을 정해야 합니다. Rust의 panic이 FFI 경계 밖으로 나가서도 안 되고, JDK 쪽과 네이티브 라이브러리 쪽의 ABI version도 맞춰야 합니다. JNI에는 또 다른 exception, array copy, native loading 규칙이 있습니다.

HTTP 서비스로 분리하면 메모리 안전성의 경계는 명확해지지만 이번에는 deploy, health check, timeout, retry, observability, network policy, service discovery가 늘어납니다. macOS arm64에서 동작한 네이티브 라이브러리를 Linux x64로 그대로 가져갈 수도 없습니다.

Rust 생태계 자체는 많이 성장했지만, JVM과의 연동이라는 관점에서는 JVM 안에서 완결되는 라이브러리나 API만큼 선택지가 많고, 통일돼 있고, 장기간의 사례가 갖춰져 있지는 않습니다. FFM도 JDK의 진화에 맞춰 확인이 필요하고, JNI는 성숙한 대신 다루기 쉬운 API라고 말하기 어렵습니다.

결국 AI 덕분에 “최초 구현 비용”은 낮아져도 build matrix, security update, 장애 대응, 팀의 학습, ownership 같은 “지속적인 유지보수 비용”까지 사라지지는 않습니다. 이번처럼 workload에 따라 성능이 퇴행하기도 하고 크게 좋아지기도 한다면, 평균적인 기대감이 아니라 실제 hotspot의 반복 측정으로 그 복잡성을 정당화해야 합니다.

## 어떤 구성을 선택할까

이번 결과를 바탕으로 생각하면 선택지는 크게 세 가지입니다.

### 처음부터 Rust로 서비스를 만든다

성능, cold start, 메모리 효율이 처음부터 중요한 요구 사항이고 팀도 Rust를 운영할 수 있다면, 처음부터 Rust만으로 서비스를 구성하는 것이 가장 자연스럽습니다. JVM과 Rust의 경계, 두 가지 build toolchain, native library loading을 생각할 필요가 없어지고 Rust의 이점도 가장 얻기 쉽습니다.

물론 Web framework, DB driver, 인증, observability처럼 기존 JVM 생태계에서 쉽게 해결하던 것을 Rust 쪽에서 다시 선택해야 합니다. 그래도 성능 요구 사항이 분명하다면 중간에 복잡한 경계를 더하는 것보다 합리적일 수 있습니다.

### 독립적인 Rust microservice로 분리한다

이미지 변환이나 압축처럼 책임이 명확하고 다른 application state에 별로 의존하지 않는 처리라면 Rust를 독립적인 microservice로 분리하는 방법도 있습니다.

다만 Kotlin 서버가 매번 이 Rust 서비스를 동기 호출하는 형태라면 이번 HTTP 구성처럼 경계 비용이 늘어납니다. 가능하다면 frontend나 API Gateway에서 Rust 서비스로 직접 route해 Kotlin 서버와의 불필요한 server-to-server hop을 만들지 않는 편이 좋습니다.

이 경우에도 인증, rate limit, API contract, 모니터링을 이중으로 관리할 가능성이 있습니다. 그래도 deploy 단위와 책임이 깔끔하게 나뉜다면 동일 프로세스에 네이티브 라이브러리를 로드하는 것보다 운영하기 쉬울 수 있습니다.

### Kotlin만으로 유지한다

이번처럼 압축에서는 Kotlin이 더 빠르고, JSON과 password에서는 수십 퍼센트, image에서는 라이브러리와 메모리 한계까지 포함해 큰 차이가 나는 상황이라면 Kotlin만으로 유지하는 것도 충분히 합리적입니다. 현재 SLA와 인프라 비용에 문제가 없는 코드를 workload 전체의 일부 결과만 보고 복잡하게 만들 이유는 없습니다.

이전의 [Spring과 Ktor, 다섯 가지 구성을 비교해 봤다](../spring-ktor-five-stack-benchmark/)에서도 DB, driver, ORM, serializer, payload size에 따라 결과가 크게 달라졌습니다. 실제 서비스에서는 언어 차이보다 algorithm, query, cache, serialization, connection pool, GC, network가 더 큰 영향을 미치는 경우도 드물지 않습니다.

Rust를 추가하기 전에 profiling으로 정말 CPU-bound hotspot이 있는지 확인하고, algorithm이나 copy를 줄일 수 없는지 살펴봐야 합니다. 그 후에도 FFM이나 JNI가 20%, 30%처럼 지속적인 개선을 보여 준다면 그때 비로소 복잡성과의 교환 조건을 구체적으로 논의할 수 있다고 생각합니다.

## 이번 측정의 한계

이번 결과는 전체 30개 case를 다섯 번 측정했지만 여전히 탐색적입니다. 각 셀의 warm-up은 200ms, 측정은 500ms로 설계 문서의 canonical 120초/180초보다 훨씬 짧습니다. 고정 도착률 측정도 대표 7개 profile만 사용했고, 장시간 stability test와 Linux의 CPU affinity·perf counter는 포함하지 않았습니다. 특히 느린 4K WebP 셀은 표본 수가 작습니다.

부하 생성도 동일한 macOS host에서 진행했습니다. Rust와 Kotlin이 사용하는 JSON 구현도 다르므로, 이것은 순수한 언어 비교가 아니라 의미를 맞춘 구현 stack의 비교입니다.

따라서 “Rust는 Kotlin보다 몇 배 빠르다”라고 일반화할 수 없습니다. 정확한 표현은 “이 host와 heap limit, 이 라이브러리, 이 fixture, 이 Ktor request path에서는 workload family에 따라 FFM/JNI의 throughput ratio 중앙값이 Kotlin의 0.843배에서 9.036배까지 달라졌다”입니다.

다른 CPU-bound 작업에서는 차이가 더 벌어질 수 있고, 반대로 boundary copy가 지배적이 되어 차이가 사라질 수도 있습니다. 결과를 실제 채택 판단에 사용하려면 production과 가까운 workload와 Linux 환경에서 다시 측정해야 합니다.

## 마치며

Rust는 빠르고, 네이티브 바이너리로서 cold start와 메모리 사용량에서도 유리한 경우가 많은 언어입니다. AI 덕분에 구현의 진입 장벽도 많이 낮아졌습니다. 하지만 기존 Kotlin 서버에 Rust를 섞으면 성능뿐 아니라 ABI, copy, build, deploy, observability, 팀의 학습까지 함께 늘어납니다.

이번 측정에서 FFM과 JNI가 20% 이상 앞선 것은 60개 직접 비교 중 24개였습니다. JSON과 password에서는 의미 있는 개선이 있었고 image에서는 매우 큰 차이가 났지만, compression에서는 Kotlin이 더 빨랐습니다. 다른 library, algorithm, DB, serialization, cache, GC, memory limit가 Rust 경계 자체보다 더 큰 영향을 미칠 가능성은 충분합니다.

반면 성능이나 메모리 효율이 제품의 핵심 요구 사항이라면 처음부터 Rust만으로 서비스를 만드는 편이 자연스럽습니다. 처리 책임을 깔끔하게 나눌 수 있다면 frontend나 API Gateway에서 직접 사용하는 독립적인 Rust microservice로 분리하는 선택도 있습니다.

결국 Rust를 사용할지보다 “어떤 경계를 늘리고, 그 경계를 유지할 가치가 있는가”가 진짜 판단 기준이라고 생각합니다. 이번 결과만 보면 Kotlin은 충분히 빠르고, 성능 차이만으로 Rust를 섞을 이유는 아직 약하다는 것이 제 결론입니다.

그럼, 다음 글에서 만나요!
