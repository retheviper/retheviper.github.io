---
title: "Mixing Rust into a Kotlin Server for CPU-Bound Work"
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

The JVM is fast enough for a great many things. When building an ordinary Web API with Kotlin and Ktor, the language or runtime is rarely the first bottleneck. There are many other places to look first, including the database, network, cache, queries, serialization, and external APIs.

Still, I was curious what would happen if I mixed in Rust for CPU-bound work such as image processing, compression, encryption, or large JSON transformations. Instead of rewriting everything in Rust, perhaps I could keep the Kotlin server and delegate only the expensive work, preserving the existing development experience while improving performance.

To test that idea, I compared a Kotlin-only implementation with several ways of calling Rust—FFM, JNI, a child process, and a separate HTTP service—all behind the same Ktor API.

One source of inspiration was [Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md). That article incrementally moves a CPU-bound operation in a Node.js server to a Rust CLI, Wasm, a native function, and finally a Rust server, comparing not only throughput but also memory usage. I strongly agreed with its point that real infrastructure decisions should consider cold start and RSS as well as raw speed.

The code for my experiment is available in [CPUBoundServerBenchmark](https://github.com/retheviper/CPUBoundServerBenchmark). The detailed results are in [cpu-bound-summary.md](https://github.com/retheviper/CPUBoundServerBenchmark/blob/main/docs/reports/cpu-bound-summary.md).

## What I compared

I compared the following five configurations.

| Strategy | Boundary to Rust | Implementation |
|---|---|---|
| `KOTLIN` | None | Kotlin implementation using `kotlinx.serialization` |
| `FFM` | In-process C ABI | Call Rust through the JDK Foreign Function & Memory API |
| `JNI` | In-process JNI | Pass a `ByteArray` to Rust through JNI |
| `PROCESS` | Child process | Start a Rust worker for each request and communicate over standard I/O |
| `HTTP` | Loopback HTTP/1.1 | Call an Axum/Tokio Rust service from Ktor |

The first version only implemented JSON, but that was not enough to say much about CPU-bound work in general. The final run contains 30 cases:

- Three Unicode-rich typed JSON transformations: small, medium, and large
- Eighteen compression cases: gzip level 6, zstd level 3, and LZ4 fast, compress and decompress, across 64 KiB text, 1 MiB JSON, and 8 MiB binary inputs
- Six password cases: hash, valid verification, and invalid verification for Argon2id at 64 MiB, three iterations, one lane, and bcrypt at cost 10
- Three image cases: 640×480 JPEG, 1920×1080 PNG, and 3840×2160 WebP, honoring EXIF orientation and producing a fit-within-300×300 JPEG at quality 82

Kotlin and Rust use different libraries, but the semantics, parameters, and deterministic fixtures are shared. Validation checks JSON fields, compression round trips against the original SHA-256, valid and invalid password results, and image orientation, dimensions, and JPEG output.

The FFM, JNI, PROCESS, and HTTP implementations all call the same Rust `benchmark-core`. If the Rust operation changed at each boundary, it would become unclear what the benchmark was comparing, so I kept the difference limited to the invocation method as much as possible.

I ran the benchmark on macOS with a 10-core Apple M2 Pro and 32 GiB of memory, using JDK 26.0.2, Kotlin 2.4.10, Ktor 3.5.1, and Rust 1.97.1. I measured concurrency levels 1, 10, 20, and 40 against ten compute slots, rotating strategy order across five repetitions. Seven representative profiles also received fixed arrival rates at 50%, 75%, 90%, 100%, and 110% of each strategy's estimated capacity.

The run produced 775 normalized cells from 3,875 raw trials. All 750 pre- and post-load semantic checks passed. HTTP 429 and 500 responses during load are capacity results, however, so I kept and reported them separately.

Of course, this is not a pure language benchmark. It measures more than Kotlin and Rust instruction execution. It includes FFI copies, JNI, process startup, HTTP, JSON implementations, and the Ktor request path—the overall difference I would get by adopting each configuration in practice.

## Results

At concurrency 10, I calculated the median throughput ratio across the cases in each family. A value above 1 is faster than Kotlin; a value below 1 is slower.

| Family | `FFM` | `JNI` | `PROCESS` | `HTTP` |
|---|---:|---:|---:|---:|
| JSON (3) | 1.271x | 1.280x | 0.088x | 0.354x |
| Compression (18) | 0.843x | 0.907x | 0.347x | 0.429x |
| Password (6) | 1.377x | 1.395x | 1.274x | 1.501x |
| Image (3) | 9.036x | 8.791x | 6.038x | 8.031x |

There was no single headline number. FFM and JNI were 27–28% faster for JSON, while process and HTTP boundary costs were larger than the work. For compression, Kotlin was about 19% faster than FFM and 10% faster than JNI. The concrete libraries, copies, and boundary matter more than the language label.

For Argon2id and bcrypt, FFM and JNI were about 38–40% faster than Kotlin. PROCESS and HTTP also led Kotlin in this family. That means expensive computation can amortize a boundary; it does not make synchronous loopback HTTP a recommendation.

Rust was 8–9 times faster for images, but that number needs a major qualifier. At concurrency 10, Kotlin's 3840×2160 WebP case exhausted the configured 2 GiB heap and returned HTTP 500 for 13 of 50 requests. The result therefore includes not just CPU execution, but differences between TwelveMonkeys/ImageIO and Rust's `image` stack, plus JVM heap pressure. This is precisely why memory and throughput belong in the same infrastructure discussion.

Across both direct boundaries, FFM/JNI beat Kotlin throughput by at least 20% in 24 of 60 case comparisons. Results ranged from regressions to large gains, so “adding Rust always makes it faster” is not supported.

In the fixed-arrival-rate campaign, many configurations followed the target through roughly 90–100% of estimated capacity, while 110% made rejection and latency growth visible. The short duration is not suitable for production capacity numbers, but it does expose saturation that a closed model can hide.

When I isolated the boundary with JMH, a 1 KiB echo took about 206 ns with FFM and 618 ns with JNI; no-op calls took about 16.3 ns and 2.94 ns respectively. Complete-path rankings still changed by workload. A boundary microbenchmark cannot predict the application by itself.

## Memory usage matters too

In [Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md), the final all-Rust server used 13 MB, while the Node.js cluster configuration used 1,353 MB. The workload and process layout differ from mine, so the numbers are not directly comparable, but they demonstrate the potential memory advantage of an all-Rust native binary.

The highest process-tree RSS observed across all families at concurrency 10 was 2,860.6 MiB for Kotlin, 3,488.0 MiB for FFM, 3,477.0 MiB for JNI, 3,163.7 MiB for PROCESS, and 3,856.0 MiB for HTTP. HTTP includes both Ktor and Axum. Mixing Rust into the JVM did not reduce memory in this configuration; the FFM and JNI peaks were about 0.6 GiB above Kotlin.

That is not surprising. FFM and JNI do not remove the JVM, which ran with `-Xms512m -Xmx2g`. Adding a Rust function does not make the heap or runtime disappear. Conversely, Kotlin's large WebP case actually reached the heap limit. Speed and RSS are not independent columns when a request may fail inside the available memory limit.

These numbers also need care. One server handles multiple workloads throughout each repetition, so earlier allocations and resident JVM memory can affect a later family's peak. Process-tree sampling at 100 ms can miss short-lived PROCESS workers as well. Treat the values as capacity signals from this complete run, not isolated steady-state footprints for each family.

In my earlier post, [Comparing JVM and GraalVM Native Image in a Serverless Environment](../serverless-jvm-graalvm-benchmark/), steady RSS and cold start turned out to be different axes from steady-state server throughput. Rust is similar. Native binary cold start and memory efficiency are attractive, but if I want the full benefit, changing the runtime of the whole service is more straightforward than mixing Rust into part of a JVM process.

In real infrastructure, cost depends on more than the speed of one request. It also depends on factors such as:

- RSS per instance and the number of pods that fit on a node
- Cold start and recovery time from scale-to-zero
- CPU requests, limits, and the number of instances required
- Image size and distribution of native libraries
- Build artifacts for each architecture
- The number of processes and logs that must be investigated during an incident

That makes it difficult to ignore memory in a performance comparison. At the same time, it is important not to turn the general statement “Rust is lightweight” into “adding Rust to a JVM makes the JVM application lightweight.”

## AI made implementation easier, not operations

The FFM, JNI, binary protocol, and Axum service in this experiment would have taken much longer without AI assistance. Even without deep Rust experience, reading compiler errors, creating bindings, and aligning multiple implementations with one contract has become much easier than it used to be.

However, the ability of AI to write the code is separate from the ability to operate the architecture safely over a long period.

FFM requires decisions about the C ABI, pointers, buffer ownership, free functions, and `Arena` lifetimes. Rust panics must not unwind across the FFI boundary, and the ABI versions of the JDK side and native library must stay aligned. JNI has a different set of rules for exceptions, array copies, and native loading.

Splitting Rust into an HTTP service creates a clear memory-safety boundary, but adds deployment, health checks, timeouts, retries, observability, network policies, and service discovery. A native library that works on macOS arm64 cannot simply be copied to Linux x64 either.

The Rust ecosystem has grown considerably, but from a JVM integration perspective, it does not offer as many standardized choices or as much long-running operational experience as libraries and APIs that stay entirely within the JVM. FFM still needs to be checked as the JDK evolves, while JNI is mature but difficult to call a friendly API.

AI can lower the initial implementation cost, but it does not remove the continuing cost of a build matrix, security updates, incident response, team learning, and ownership. When results range from regressions to large improvements by workload, that complexity should be justified with repeated measurements of a real hotspot, not an average expectation.

## Choosing an architecture

Based on these results, I think there are three main options.

### Build the service in Rust from the beginning

If performance, cold start, and memory efficiency are important requirements from the start, and the team can operate Rust, building the entire service in Rust is the most straightforward choice. It removes the JVM-to-Rust boundary, dual build toolchains, and native library loading, while making it easier to gain the full benefits of Rust.

Of course, Web frameworks, database drivers, authentication, and observability solutions that were easy to choose in the JVM ecosystem must be selected again for Rust. Even so, when performance requirements are explicit, this can be more reasonable than adding a complex boundary later.

### Make Rust an independent microservice

An independent Rust microservice can work well for responsibilities such as image conversion or compression that are clearly defined and mostly independent of other application state.

However, if the Kotlin server synchronously calls that Rust service for every request, it adds the same kind of boundary cost seen in the HTTP strategy. Where possible, the frontend or API Gateway should route directly to the Rust service, avoiding an unnecessary server-to-server hop through Kotlin.

This may still duplicate authentication, rate limiting, API contracts, and monitoring. Nevertheless, if the deployment unit and responsibility are cleanly separated, it may be easier to operate than loading a native library into the same process.

### Keep everything in Kotlin

Here compression was faster in Kotlin, JSON and password work improved by tens of percent in Rust, and image results included both a large library gap and a memory limit. If the current SLA and infrastructure cost are not a serious problem, keeping everything in Kotlin is entirely reasonable. There is little value in complicating otherwise healthy code based on only part of a mixed workload result.

In [Comparing Five Spring and Ktor Stacks](../spring-ktor-five-stack-benchmark/), results changed substantially with the database, driver, ORM, serializer, and payload size. In real services, algorithms, queries, caches, serialization, connection pools, GC, and networks can have more impact than the language difference.

Before adding Rust, I would profile the system to confirm there is a genuinely CPU-bound hotspot and check whether the algorithm or copies can be reduced. If FFM or JNI still delivers a sustained 20% or 30% improvement after that, the tradeoff against complexity becomes concrete enough to discuss.

## Limits of this benchmark

These results remain exploratory despite covering all 30 cases five times. Warm-up was 200 ms and measurement was 500 ms per cell, far shorter than the design's canonical 120-second warm-up and 180-second measurement. The fixed-rate campaign used only seven representative profiles, and I did not run long stability tests, CPU affinity, or Linux performance counters. The slow 4K WebP cells in particular have small samples.

The load generator ran on the same macOS host. Rust and Kotlin also use different JSON implementations, so this is a comparison of implementation stacks with matching semantics, not a pure language benchmark.

Therefore, I cannot generalize the result as “Rust is several times faster than Kotlin.” The accurate statement is: “On this host and heap limit, with these libraries, fixtures, and Ktor request path, the median FFM/JNI throughput ratio ranged from 0.843x to 9.036x across workload families.”

Other CPU-bound workloads might widen the gap, while boundary copies might dominate and eliminate it. A real adoption decision should repeat the measurement with a production-like workload in a Linux environment.

## Closing thoughts

Rust is fast, and native binaries often have advantages in cold start and memory usage. AI has also lowered the barrier to implementing Rust. However, mixing Rust into an existing Kotlin server adds ABI, copy, build, deployment, observability, and team-learning costs along with the performance improvement.

FFM and JNI were at least 20% faster in 24 of 60 direct case comparisons. JSON and password work showed meaningful gains, image processing showed a very large difference, and compression was faster in Kotlin. Libraries, algorithms, databases, serialization, caches, GC, and memory limits can easily matter more than the Rust boundary itself.

On the other hand, if performance or memory efficiency is a core product requirement, building the service in Rust from the beginning is more natural. If the responsibility can be cleanly separated, an independent Rust microservice used directly by the frontend or API Gateway is another option.

In the end, the real question is not whether to use Rust, but which boundary to add and whether that boundary is worth maintaining. Based on these results, Kotlin is fast enough, and the performance difference alone is not yet a strong reason to mix in Rust.

See you next time!
