---
title: "KotlinサーバーのCPUバウンド処理にRustを混ぜてみた"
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

JVMは十分に速いです。KotlinとKtorで普通のWeb APIを作る時、言語やランタイムの性能が最初のボトルネックになることはそれほど多くありません。DB、ネットワーク、キャッシュ、クエリ、シリアライズ、外部APIなど、先に見るべき場所はたくさんあります。

それでも、画像処理、圧縮、暗号化、大きなJSON変換のようなCPUバウンド処理では、Rustを一部だけ混ぜるとどうなるのか気になります。Rustで全部を書き直すのではなく、Kotlinサーバーはそのまま維持して、重い処理だけRustへ渡せば、既存の開発体験を残しながら性能を上げられるかもしれません。

今回はその疑問を確認するため、Kotlinのみの実装に加えて、FFM、JNI、子プロセス、別HTTPサービスという複数の方法でRustを呼び出し、同じKtor APIから比較してみました。

きっかけの一つは、[Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md)という記事です。この記事ではNode.jsサーバーのCPUバウンド処理をRust CLI、Wasm、ネイティブ関数、Rustサーバーへ段階的に移し、throughputだけでなくメモリ使用量まで比較しています。実際のインフラ構成を考えるなら、速さだけではなく、cold startやRSSも重要な判断材料になるという点にはかなり共感しました。

今回使ったコードは[CPUBoundServerBenchmark](https://github.com/retheviper/CPUBoundServerBenchmark)に置いてあります。詳細な測定値は[cpu-bound-summary.md](https://github.com/retheviper/CPUBoundServerBenchmark/blob/main/docs/reports/cpu-bound-summary.md)から確認できます。

## 何を比較したか

比較したのは以下の5構成です。

| Strategy | Rustとの境界 | 実装 |
|---|---|---|
| `KOTLIN` | なし | `kotlinx.serialization`によるKotlin実装 |
| `FFM` | 同一プロセスのC ABI | JDK Foreign Function & Memory APIからRustを呼ぶ |
| `JNI` | 同一プロセスのJNI | `ByteArray`をJNI経由でRustへ渡す |
| `PROCESS` | 子プロセス | リクエストごとにRust workerを起動し、標準入出力で通信する |
| `HTTP` | loopback HTTP/1.1 | KtorからAxum/TokioのRustサービスを呼ぶ |

最初はJSONだけを実装しましたが、それだけでCPUバウンド処理全体を語ることはできません。最終的な測定には次の30 caseを含めました。

- Unicodeを含むtyped JSON変換3種: small、medium、large
- 圧縮18種: gzip level 6、zstd level 3、LZ4 fastの圧縮・展開 × 64 KiB text、1 MiB JSON、8 MiB binary
- password 6種: Argon2id 64 MiB・3 iterations・1 laneとbcrypt cost 10のhash、正常verify、失敗verify
- image 3種: 640×480 JPEG、1920×1080 PNG、3840×2160 WebPにEXIF orientationを適用し、300×300以内のJPEG quality 82へ変換

KotlinとRustで使うライブラリは異なりますが、意味、パラメータ、決定的なfixtureは共通にしました。JSONはfield単位、圧縮は元データのSHA-256、passwordは正常・失敗結果、imageはorientation・サイズ・JPEG出力を検証しています。

また、Rust側のFFM、JNI、PROCESS、HTTPはすべて同じ`benchmark-core`を呼びます。境界ごとにRustの処理自体が変わると何を比較しているか分からなくなるので、違いはできるだけ呼び出し方法だけに閉じ込めました。

測定環境はApple M2 Proの10コア、32 GiBメモリのmacOSです。JDK 26.0.2、Kotlin 2.4.10、Ktor 3.5.1、Rust 1.97.1を使い、10個のcompute slotに対して同時実行数1、10、20、40を測りました。strategyの順序を回しながら各cellを5回繰り返しています。代表7 profileには、各strategyの推定capacityの50%、75%、90%、100%、110%を固定到着率で与える測定も追加しました。

結果は775個の正規化cell、3,875個のraw trialです。負荷前後の意味検証750回はすべて通過しました。ただし負荷中のHTTP 429と500はcapacityの結果なので、隠さず別に集計しています。

もちろん、これは純粋な言語ベンチマークではありません。KotlinとRustの命令実行速度だけではなく、FFIでのcopy、JNI、プロセス起動、HTTP、JSON実装、Ktorのrequest pathまで含めた「実際にこの構成を採用した時の全体差」です。

## 測定結果

同時実行数10で、family内の各caseに対するthroughput ratioの中央値を計算しました。1より大きければKotlinより速く、小さければ遅いという意味です。

| Family | `FFM` | `JNI` | `PROCESS` | `HTTP` |
|---|---:|---:|---:|---:|
| JSON (3) | 1.271x | 1.280x | 0.088x | 0.354x |
| Compression (18) | 0.843x | 0.907x | 0.347x | 0.429x |
| Password (6) | 1.377x | 1.395x | 1.274x | 1.501x |
| Image (3) | 9.036x | 8.791x | 6.038x | 8.031x |

一つの数字ではまとめられない結果でした。JSONではFFMとJNIが27〜28%速い一方、PROCESSとHTTPの境界コストは処理本体より大きくなりました。圧縮では逆にKotlinがFFMより約19%、JNIより約10%速くなっています。Rustという言語名より、具体的なライブラリ、copy、境界コストの方が重要だと分かる例です。

Argon2idとbcryptではFFM/JNIがKotlinより約38〜40%速く、PROCESSとHTTPもこのfamilyではKotlinを上回りました。十分に重い演算では境界コストの比率が小さくなるという意味であり、同期loopback HTTPを勧めるという意味ではありません。

imageではRust側が8〜9倍速くなりましたが、大きな注意点があります。Kotlinの3840×2160 WebPは同時実行数10で設定した2 GiB heapを使い切り、50 request中13件がHTTP 500になりました。したがって、この差には純粋なCPU速度だけでなく、TwelveMonkeys/ImageIOとRust `image` stackの違い、JVM heap pressureも含まれます。実際のインフラでthroughputとメモリを一緒に見るべき理由がよく表れた結果です。

FFM/JNIがKotlinより20%以上高いthroughputを出したのは、2つの直接境界を合計した60 case比較のうち24件でした。退行から大幅な改善までworkloadごとに分散しており、「Rustを混ぜれば常に速くなる」という結論は成り立ちません。

固定到着率の測定では、多くの構成が推定capacityの90〜100%付近までtargetに追随しましたが、110%ではrejectionとlatency増加が明確になりました。短時間なのでproduction capacityには使えませんが、closed modelだけでは隠れる飽和点を確認できました。

JMHで境界だけを測ると、1 KiB echoはFFMが約206 ns、JNIが約618 nsで、no-opはそれぞれ約16.3 nsと2.94 nsでした。それでもcomplete pathの順位はworkloadごとに変わります。境界microbenchmarkだけではアプリケーション全体を予測できません。

## メモリ使用量も見ておきたい

先ほど紹介した[Using Rust in Non-Rust Servers to Improve Performance](https://github.com/pretzelhammer/rust-blog/blob/master/posts/rust-in-non-rust-servers.md)では、最終的にサーバー全体をRustへ書き換えた構成が13MBで動き、Node.js cluster構成は1,353MBだったと報告されています。ワークロードもプロセス構成も今回とは違うため、数字を直接比べることはできませんが、all-Rustのnative binaryがメモリ面で大きな利点を持つ可能性はよく分かります。

同時実行数10の全familyで観測したprocess-tree peak RSSの最大値は、Kotlin 2,860.6 MiB、FFM 3,488.0 MiB、JNI 3,477.0 MiB、PROCESS 3,163.7 MiB、HTTP 3,856.0 MiBでした。HTTPはKtorとAxumの両方を合算しています。少なくとも今回の構成では、JVMへRustを混ぜてもメモリは減らず、FFM/JNIの最高点はKotlinより約0.6 GiB高くなりました。

不思議ではありません。FFMやJNIを使ってもJVMは残り、今回は`-Xms512m -Xmx2g`で動かしています。Rust関数を追加してもheapやruntimeは消えません。その一方でKotlinのlarge WebPは実際にheap上限へ達しました。速度とRSSを別々の表で見るだけでなく、与えられたmemory limit内でrequestを完了できるかも見る必要があります。

この数値も慎重に解釈すべきです。1 repetitionの間、同じserverが複数workloadを順番に処理するため、前のallocationやJVM resident memoryが後のfamily peakへ影響します。100 ms間隔のprocess-tree samplingは短命なPROCESS childを見逃す可能性もあります。familyごとの独立したsteady-state footprintではなく、今回のcomplete runで観測したcapacity signalと考えるべきです。

以前書いた[サーバーレス環境で JVM と GraalVM Native Image を比べてみた](../serverless-jvm-graalvm-benchmark/)でも、steady RSSとcold startは常駐サーバーのthroughputとは別の軸になるという結果でした。Rustも同じで、native binaryのcold startやメモリ効率は魅力ですが、その利点を最大限に得たいなら、JVMの中へ一部だけ混ぜるより、サービス全体のruntimeを変えた方が素直です。

実際のインフラでは、1リクエストあたりの速さだけでなく、次のようなものがコストに影響します。

- 1 instanceあたりのRSSと配置できるpod数
- cold startとscale-to-zeroからの復帰時間
- CPU request / limitと必要instance数
- native libraryを含むimage sizeと配布方法
- architectureごとのbuild artifact
- 障害時に追う必要があるprocessとlogの数

なので、性能比較でメモリを見ないという選択は難しいと思います。ただし「Rustは軽い」という一般論を、そのまま「JVMへRustを追加すれば軽くなる」と読み替えないことも重要です。

## AIで実装は簡単になったが、運用は簡単にならない

今回のFFM、JNI、binary protocol、Axumサービスは、AIの助けがなければもっと時間がかかったと思います。Rustに慣れていない場合でも、compiler errorを読みながらbindingを作り、複数の実装を同じcontractへ揃える難易度は以前よりかなり下がりました。

ただし、AIがコードを書けることと、その構成を長く安全に運用できることは別です。

FFMではC ABI、pointer、buffer ownership、free関数、`Arena`のlifetimeを決める必要があります。RustのpanicをFFI境界の外へ出してはいけませんし、JDK側とnative library側のABI versionも合わせる必要があります。JNIにはまた別のexception、array copy、native loadingのルールがあります。

HTTPサービスとして分ければメモリ安全性の境界は明確になりますが、今度はdeploy、health check、timeout、retry、observability、network policy、service discoveryが増えます。macOS arm64で動いたnative libraryをLinux x64へそのまま持っていくこともできません。

Rust自体のecosystemはかなり成長していますが、JVMとの連携という観点では、JVMの中だけで完結するライブラリやAPIほど選択肢が多く、統一され、長期間の事例が揃っているわけではありません。FFMもJDKの進化に合わせて確認が必要ですし、JNIは成熟している代わりに扱いやすいAPIとは言いづらいです。

つまり、AIによって「最初の実装コスト」は下がっても、build matrix、security update、障害対応、チームの学習、ownershipといった「継続的なメンテナンスコスト」までは消えません。今回のようにworkloadによって退行も大幅な改善もあるなら、平均的な期待ではなく、実際のhotspotを繰り返し測定して複雑さを正当化すべきです。

## どの構成を選ぶか

今回の結果から考えると、選択肢は大きく三つあると思います。

### 最初からRustでサービスを作る

性能、cold start、メモリ効率が最初から重要な要件で、チームもRustを運用できるなら、最初からRustだけでサービスを構成するのが最も素直です。JVMとRustの境界、二つのbuild toolchain、native library loadingを考える必要がなくなり、Rustの利点も一番得やすくなります。

もちろん、Web framework、DB driver、認証、observabilityなど、既存のJVM ecosystemで簡単に解けていたことをRust側で選び直す必要はあります。それでも性能要件が明確なら、途中で複雑な境界を足すより合理的な場合があります。

### 独立したRust microserviceにする

画像変換や圧縮のように責務が明確で、他のapplication stateにあまり依存しない処理なら、Rustを独立したmicroserviceとして分ける方法もあります。

ただし、Kotlinサーバーが毎回そのRustサービスを同期呼び出しする形では、今回のHTTP構成と同じく境界コストが増えます。可能であればfrontendやAPI GatewayからRustサービスへ直接routeし、Kotlinサーバーとの余計なserver-to-server hopを作らない方がよいでしょう。

この場合も、認証、rate limit、API contract、監視を二重に持つ可能性はあります。それでもdeploy単位と責務がきれいに分かれるなら、同一プロセスへnative libraryを読み込むより運用しやすいことがあります。

### Kotlinだけで維持する

今回のように圧縮ではKotlinが速く、JSONとpasswordでは数十%、imageではライブラリ差とmemory limitまで含めて大きな差が出るなら、Kotlinだけで維持するのも十分に合理的です。現在のSLAやインフラコストに問題がなければ、混在したworkload結果の一部だけを見て健全なコードを複雑にする理由はありません。

以前の[SpringとKtor、5つの構成を比較してみた](../spring-ktor-five-stack-benchmark/)でも、DB、driver、ORM、serializer、payload sizeによって結果は大きく変わりました。実際のサービスでは言語差より、algorithm、query、cache、serialization、connection pool、GC、networkの方が大きな影響を持つことも珍しくありません。

Rustを追加する前に、profilingで本当にCPU-boundなhotspotがあるかを確認し、algorithmやcopyを減らせないかを見るべきです。その上でFFMやJNIが20%、30%という継続的な改善を出すなら、初めて複雑さとの交換条件を具体的に議論できると思います。

## 今回の測定の限界

30 caseを5回ずつ測定しましたが、結果はまだ探索的です。各cellのwarm-upは200 ms、測定は500 msで、設計上のcanonicalな120秒/180秒より大幅に短くなっています。固定到着率も代表7 profileだけで、長時間のstability test、Linux上のCPU affinityやperf counterは含まれていません。特に遅い4K WebP cellはsample数が少なくなっています。

負荷生成も同じmacOS host上で行っています。RustとKotlinではJSON実装も違うため、これは純粋な言語比較ではなく、意味を揃えた実装stackの比較です。

そのため、「RustはKotlinより何倍速い」と一般化することはできません。正しくは、「このhostとheap limit、このライブラリ、fixture、Ktor request pathでは、workload familyによってFFM/JNIのthroughput ratio中央値がKotlinの0.843倍から9.036倍まで変化した」です。

別のCPU-bound処理では差が広がる可能性もありますし、逆にboundary copyが支配的になって差がなくなる可能性もあります。結果を実際の採用判断に使うなら、productionに近いworkloadとLinux環境で測り直す必要があります。

## 最後に

Rustは速く、native binaryとしてcold startやメモリ使用量でも有利になりやすい言語です。AIによって実装の入口もかなり低くなりました。ただ、既存のKotlinサーバーへRustを混ぜると、性能だけでなくABI、copy、build、deploy、observability、チームの学習まで一緒に増えます。

今回、FFM/JNIが20%以上速かったのは60件の直接比較中24件でした。JSONとpasswordでは意味のある改善があり、imageでは非常に大きな差が出ましたが、compressionではKotlinが速くなりました。library、algorithm、DB、serialization、cache、GC、memory limitがRust境界そのものより大きな影響を持つ可能性は十分にあります。

一方で、性能やメモリ効率がプロダクトの中心要件なら、最初からRustだけでサービスを作る方が自然です。処理の責務をきれいに分けられるなら、frontendやAPI Gatewayから直接使う独立したRust microserviceにする選択もあります。

結局、Rustを使うかどうかより、「どの境界を増やし、その境界を維持する価値があるか」が本当の判断だと思います。今回の結果だけを見る限り、Kotlinは十分に速く、Rustを混ぜる理由は性能差だけではまだ弱い、というのが私の結論です。

では、また！
