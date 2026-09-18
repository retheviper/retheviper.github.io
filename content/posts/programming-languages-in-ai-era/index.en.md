---
title: "Which Programming Languages Suit the AI Era?"
date: 2026-09-18
draft: true
translationKey: "posts/programming-languages-in-ai-era"
categories:
  - ai
image: "../../images/ai.webp"
tags:
  - ai
  - kotlin
  - rust
  - benchmark
---

I like Kotlin. It lets me use the JVM ecosystem, and Kotlin Multiplatform lets me share logic across platforms. Being able to build a desktop app with Compose for a tool I need, then extend it to other platforms, is quite appealing.

But what I like most may be its expressiveness. Kotlin often lets me naturally express things I used to wish I could write more easily in Java. Extension functions, data classes, and expression-oriented syntax help keep the distance between what I am thinking and the code fairly small.

Once AI generates most of the code, though, I feel that the weight of this advantage changes. The same may apply to combinations such as Python and FastAPI, which let us try things quickly with little code. If we compare only how much code we need to write, the difference may be less significant than it used to be.

Does that make a setup that produces native binaries through AOT compilation, with opportunities to reduce startup time and memory use, more attractive? If AI can handle a language well and its compiler can catch mistakes, even a language that is difficult for people to learn might deserve a different evaluation.

These questions led me to look for related research and benchmarks. In this post, I want to discuss what I found and what those results still cannot tell us. I checked the public sources on September 18, 2026.

## The Weight of Ease of Writing Is Changing

The cost of learning a new language and the amount of code needed to implement a feature have long been important in choosing a stack. As AI takes on more implementation work, the burden of learning syntax and routine patterns from scratch becomes lighter. I think a steep learning curve will become a weaker reason to rule out a language.

People still need to understand the code when reviewing it or diagnosing an incident, though. It may be more accurate to say that the focus of learning is moving from memorizing how to write code toward understanding a language's execution model and design constraints.

Kotlin's expressiveness still matters here. Saving a few lines and clearly expressing non-null types or combinations of states have different kinds of value. The latter also helps when a person reads AI-generated code and checks whether it matches the intended behavior.

In an earlier post, [What I Want from Libraries in the AI Era](../ai-library-design/), I wrote about reconsidering abstractions whose purpose is to reduce manual coding. I now want to make a similar distinction for languages: how much we write, how easily we understand it, and how easily we can verify it.

## Can a Strict Compiler Help AI Too?

One hypothesis is that a language with rigorous compiler checks becomes more useful when AI handles implementation. Checking constraints such as types and ownership early could reduce problems that would otherwise appear only during execution.

A stricter compiler does not necessarily mean fewer rounds of AI edits, however. The agent may struggle to satisfy the constraints and repeatedly recompile. What I want to measure is the time and cost of using those errors to reach a correct implementation.

For example, specific compiler errors and fast checks seem likely to help an agent narrow down its next change. If builds are slow, or the agent cannot identify the cause among a large volume of diagnostics, strictness alone may not improve productivity.

Passing compilation also does not guarantee that the agent understood the requirements or included every authorization check. How much reliable feedback can we obtain from the compiler, static analysis, and tests? I want to compare the whole process.

## What Are the Benchmarks Comparing?

I found several evaluations spanning languages and frameworks. They do not all answer the same question, though. Broadly, they take three approaches:

- Solve the same small problem in several languages.
- Resolve issues in real repositories for each language.
- Implement the same features or application specification using different frameworks.

Using the same problem makes it easier to align the conditions. Using real repositories makes it possible to evaluate work involving dependencies and existing designs. Both are useful, but neither produces a straightforward ranking of languages suitable for AI.

### MultiPL-E: Solving the Same Problem in Several Languages

[MultiPL-E](https://arxiv.org/abs/2208.08227) extends the Python HumanEval and MBPP benchmarks to 18 additional languages in the original paper. Corresponding problems and tests help reduce differences in the problems themselves.

Its focus, however, is generating small functions. Productivity across a development project, including choosing dependencies, designing a database, and changing code without breaking existing features, needs a separate evaluation.

### SWE-bench Multilingual: Resolving Real Issues

[SWE-bench Multilingual](https://www.swebench.com/multilingual.html) evaluates 300 tasks from 42 repositories across nine languages. Its evaluation checks both whether the tests for the issue pass and whether existing tests continue to pass.

The initial evaluation using Claude 3.7 Sonnet and SWE-agent reported the following results. These are historical results for that combination, rather than a ranking of current models.

| Language | Resolved / Total | Resolution rate |
|---|---:|---:|
| Rust | 25 / 43 | 58.1% |
| Java | 23 / 43 | 53.5% |
| PHP | 21 / 43 | 48.8% |
| Ruby | 19 / 44 | 43.2% |
| JavaScript / TypeScript | 15 / 43 | 34.9% |
| Go | 13 / 42 | 31.0% |
| C / C++ | 12 / 42 | 28.6% |

These figures come from the language-level results in [Appendix B of the official page](https://www.swebench.com/multilingual.html#appendix-b), rounded to one decimal place.

Rust placing highest, with Java also doing well, is interesting. But the repositories and tasks differ between languages. These aggregates cannot tell us whether the compiler helped the agent succeed or whether the code and tests happened to be easier to work with. Kotlin is not included, so Java's result cannot stand in for a Kotlin evaluation either.

[The NeurIPS 2025 version of Multi-SWE-bench](https://proceedings.neurips.cc/paper_files/paper/2025/hash/5afa9cb1e917b898ad418216dc726fbd-Abstract-Datasets_and_Benchmarks_Track.html) covers 2,132 issues across eight languages, including Python, and includes human difficulty annotations. It expands evaluation closer to real development, but it also does not ask each language to solve exactly the same tasks.

### Web-Bench and FrameBench: Building with Different Frameworks

[Web-Bench](https://arxiv.org/abs/2505.07473) provides 50 projects with 20 sequential tasks each, evaluating the process of implementing features in order. [Appendix A.1.1 of the paper](https://arxiv.org/html/2505.07473v1#A1.SS1.SSS1) also compares React, Vue, Angular, and Svelte on the same tasks.

Results differ across frameworks, and the pattern of those differences varies by model. The metric in that comparison is labeled "pass@2 (Best of Five)" in the paper. It should not be treated as a directly comparable number to the issue resolution rates above.

[FrameBench](https://github.com/jazzmind/framebench) was particularly close to my question. It is designed to use the same application specification with React/Vite, React/Next.js, Angular/Node, and Angular/Java. Its evaluation dimensions include functional completeness, appearance, runtime performance, maintainability, and token efficiency.

However, the [public leaderboard](https://github.com/jazzmind/framebench/blob/main/leaderboard/leaderboard.json) contained zero runs when I checked on September 18, 2026. For now, it is useful as a reference for how to make this comparison. It does not yet provide public results that establish an advantage for a particular stack.

## An Ecosystem Is More Than the Volume of Documentation

Another factor that interests me is the information an agent can consult. How much code in a language a model encountered during training is a separate question from whether it can retrieve the documentation it needs during development.

A system such as RAG, which brings retrieved documentation into the context, might help with APIs the model does not remember. But a large volume of material alone does not seem sufficient. If search mostly returns examples for old versions, or similarly named APIs have different usage patterns, that could increase the amount of rework.

I would want to know whether official documentation is available by version, whether there are standard implementation examples, and whether the necessary libraries are maintained. Results might also differ between an environment that allows search and one limited to local code and documentation.

Seen this way, access to the JVM's extensive libraries remains an important advantage for Kotlin. Even when AI writes the code, being able to satisfy a requirement with an existing library still has value.

## A Total Cost Comparison I Would Like to Try Someday

Within the sources I checked, I did not find an answer that compares building the same application in Kotlin, Rust, Go, Python, and similar languages while measuring both development cost and the performance of the finished application. That makes this an experiment I would like to try myself someday.

For example, I would like to have AI build a small application with the same API specification, database schema, and authorization rules in a few different stacks, then compare the results. Possible candidates include Kotlin + Ktor, Java + Spring, Rust + Axum, Go + Gin, Python + FastAPI, and TypeScript + NestJS.

If I run this experiment, I would want to align the model, agent, settings, token and time limits, and available reference material, while pinning each stack's versions. Running several trials with the same acceptance tests could also show how much the results vary. What I would want to learn is how the stacks differ, including their frameworks and libraries. I would keep that purpose separate from an experiment intended to isolate the effect of the language alone.

If I get the chance to try it, I would like to record the following together:

| Area | What I want to check |
|---|---|
| Completeness | Passing the same tests for features, error cases, and authorization |
| Development cost | Time to completion, token breakdown including input and output, API cost |
| Revision process | Compilation and test failures, revision count, time waiting for builds |
| Handling change | Regressions from new requirements or bug fixes, human review effort |
| Runtime performance | Startup time, memory, throughput, and p95/p99 latency under the same load |

In that experiment, I would include failed attempts in the record too. A stack that is cheap only when it succeeds is troublesome if it rarely reaches completion. We also cannot know the exact number of bugs that tests failed to detect, so defects found through separate tests and review would be a more practical metric.

As an example of reporting success alongside cost, [Artificial Analysis's Coding Agent Index](https://artificialanalysis.ai/methodology/coding-agents-benchmarking) reports token usage, API cost, and execution time alongside pass@1. It compares agents, but I would want to bring the same perspective to a stack comparison.

Runtime performance cannot be judged by AOT compilation alone either. Startup time and throughput during sustained execution need separate measurements. [Kotlin/Native](https://kotlinlang.org/docs/native-overview.html) can produce binaries that run without the JVM, while [GraalVM Native Image](https://www.graalvm.org/latest/reference-manual/native-image/) can compile Java code ahead of time. A language's name alone does not determine its runtime or available libraries.

## Final Thoughts

Before looking into this, I thought languages with strong runtime performance and strict compilers might become much more attractive if AI could write the difficult parts. I still think that is a hypothesis worth testing.

But the results I found did not let me pick one optimal language for the AI era. Writing a small function, fixing an existing issue, and completing an application need separate evaluations. The Rust and Java results are interesting without being enough to settle the question.

Someday, I would like to see for myself how much the total cost of verifying AI-generated work, correcting its mistakes, and handling later changes varies between stacks. Expressiveness, the compiler, the ecosystem, and human understanding should all matter throughout that process.

My reasons for liking Kotlin still hold. I do think some of them carry a different weight once AI takes on implementation. I want to keep enjoying the language I like while also comparing technologies from this perspective the next time I choose a stack.

See you next time!
