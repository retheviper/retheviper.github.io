---
title: "If AI makes development easier, why do new languages and frameworks seem harder to find?"
date: 2026-11-06
translationKey: "posts/ai-and-software-ecosystem-innovation"
categories:
  - ai
image: "../../images/ai.webp"
tags:
  - ai
  - architecture
  - open-source
  - framework
  - languages
---

The developer communities I regularly visit feel quite different from a few years ago. There used to be plenty of questions and discussions about choosing frameworks and languages, and about architecture. I would also encounter technologies built around different design philosophies and hear about new experiments. I enjoyed reading those discussions.

Now that we can ask AI questions and have agents write code, browsing new posts sometimes feels like reading almost nothing but introductions to services or apps built through vibe coding. I find myself encountering more reports of what someone built than discussions of how to design it.

The ideas themselves can be useful references. But quite a few examples look like variations on existing services, adapted to their creators' preferences. I see plenty of things being built, yet have less of a sense of discovering unfamiliar designs or ways of thinking about technology.

I feel something similar outside those communities. The technical blogs, web magazines, and media I regularly read seem filled with LLM discussions too. I encounter plenty of information, but feel that I have fewer opportunities to discover something technically new.

If AI has made software development easier, I would expect building the frameworks, middleware, and languages behind applications to become easier too, allowing more varied projects to emerge. Yet within what I see, easier implementation has not translated into more opportunities to encounter new technologies.

Are fewer new infrastructure projects actually appearing? Is AI accelerating the development of existing ones? Or are experiments continuing outside my view, or have enough problems already been solved that the market has matured? I wanted to examine these questions using numbers wherever possible, rather than relying on impressions.

Of course, perhaps the communities I follow or the way I find information have changed. So I looked at public research and actual repository counts to consider what is happening. The information here was checked on November 6, 2026.

My current assessment is this: **I did not find evidence of an overall contraction in development activity, and new experiments continue. But these numbers cannot establish that AI has uniformly accelerated infrastructure development, or that the diversity of design philosophies has increased or decreased.**

## Separating output volume from new projects taking root

Several different questions sit behind the feeling that fewer new things are appearing.

| Question | Relevant measures | What those measures cannot establish on their own |
|---|---|---|
| Has development activity declined? | Contributions, PRs, active developers | The value or originality of the output |
| Has infrastructure development become faster? | Completion time for comparable changes, review queues, regressions | PR counts alone cannot measure productivity |
| Are fewer new infrastructure projects appearing? | Projects by first public release year and subsequent persistence | Newly created repository counts cannot substitute for this |
| Have projects become harder to encounter? | Public discussions, introductions, external adoption | This cannot prove that projects are not being built |

The diversity of design philosophies is particularly difficult to measure. A hundred new projects with nearly identical APIs and one new language with a different execution model could produce opposite conclusions about project counts and diversity.

I decided to examine what I could count first, then keep observations separate from my interpretations about design differences and market maturity.

## Development activity itself has not declined

[GitHub's Octoverse 2026](https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/) reports 2.5 billion public repository contributions, up from 1.12 billion. Its window runs from October 2025 through September 2026; the prior year was recalculated using the same definitions. This report counts each push as one contribution.

That does not fit an explanation in which public activity across GitHub has grown quiet. These are not counts of new languages or middleware, though. Automation can increase the number of operations, and the size of a change in each push is not constant.

Rising activity and a growing supply of new infrastructure I find interesting need to be examined separately.

## How much are established infrastructure projects changing?

Platform totals felt too remote, so I examined the web frameworks Django and Rails, the Rust language and compiler, and the Envoy proxy. This is a convenience sample: different kinds of established infrastructure that handle PRs on GitHub. It is not representative of the entire ecosystem.

Using the GitHub Search API, I counted **PRs merged between January 1 and October 31 of each year**. I used the same months throughout rather than comparing part of 2026 with complete earlier years. Dates use UTC; the leap year 2024 has one extra day.

| Repository | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---:|---:|---:|---:|---:|---:|
| [Django](https://github.com/django/django) | 785 | 668 | 631 | 628 | 648 | 688 |
| [Rails](https://github.com/rails/rails) | 1,230 | 1,206 | 1,753 | 1,590 | 1,040 | 1,766 |
| [Rust](https://github.com/rust-lang/rust) | 4,650 | 5,718 | 5,877 | 6,934 | 6,925 | 7,561 |
| [Envoy](https://github.com/envoyproxy/envoy) | 2,083 | 2,332 | 3,482 | 3,220 | 2,138 | 3,569 |

These are my own counts, collected on November 6, 2026. The [CSV](/posts/ai-and-software-ecosystem-innovation/merged-pr-counts.csv) and [JSON with queries and retrieval timestamps](/posts/ai-and-software-ecosystem-innovation/merged-pr-counts.json) are included. All 24 searches returned `incomplete_results: false`. For example, the Django count for 2026 can be checked with:

```sh
gh api -X GET search/issues \
  -f 'q=repo:django/django is:pr is:merged merged:2026-01-01..2026-10-31' \
  -f per_page=1 \
  --jq '{total_count, incomplete_results}'
```

Compared with the same period in 2022, before ChatGPT's release, the 2026 counts are up 3.0% for Django, 46.4% for Rails, 32.2% for Rust, and 53.0% for Envoy. Tools such as Copilot already existed in 2022, so this is not an AI-free control group.

The patterns differ. Django remains below its 2021 count, while Rails and Envoy declined in 2025 before rising in 2026. Rust's counts were almost unchanged between 2024 and 2025. Within this sample, I do not see every project suddenly accelerating at the same time.

And **this table cannot be read as a measure of development speed gained through AI.** It measures neither when nor how much AI was used. Headcount, change size, dependency updates, generated changes, branch practices, and merge methods can all affect the counts. Direct changes made without a PR are excluded. It is not a productivity ranking between projects, either.

It shows how the volume of accepted PRs changed in these four projects. I did not get the impression that established infrastructure had collectively ground to a halt, but I also did not find an answer to how many times faster AI had made its development.

## Faster coding does not translate into equally faster releases

To assess AI's effect itself, we need comparative experiments or studies of adoption.

[METR's 2025 randomized trial](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) covered 246 tasks by 16 experienced open-source developers. Tasks took 19% longer when AI was allowed (reported confidence interval: 2% to 39% longer). This concerned familiar, existing repositories and tools available then; it cannot be generalized to building new apps or to current AI overall.

In its [February 2026 follow-up](https://metr.org/blog/2026-02-24-uplift-update/), METR explained that selection biases, including developers and tasks dropping out because people did not want to work without AI, made the newer data unreliable for estimating the current effect. Treating the 19% result as today's conclusion is inappropriate too.

Meanwhile, a [June 2026 research commentary by Demirer and colleagues](https://cepr.org/voxeu/columns/writing-code-versus-shipping-code-productivity-effects-across-generations-ai-coding) estimates cumulative AI adoption effects of roughly 180% more commits but 30% more releases. This is observational working-paper research, not an infrastructure-specific estimate.

The populations and methods differ, so averaging these numbers would make no sense. But to answer my question about whether building a framework itself has become easier, I need to look beyond implementation.

Suppose writing code accounts for 30% of the time needed for a change, with specification, validation, review, and other work taking 70%. Making only the coding stage three times faster brings total time to `0.3 / 3 + 0.7 = 0.8`, a 20% reduction. This is an illustrative assumption, not a measured breakdown of development time.

Infrastructure needs APIs that preserve users' code, long-term compatibility, support for different execution environments, and checks against performance regressions. Implementing new syntax and adopting it as a specification to support for years are quite different tasks.

In a [March 2026 article](https://zenn.dev/yusukebe/articles/3fd5bc6ea341c9), Hono's creator also described AI amplifying existing open-source maintenance burdens. This is one maintainer's account rather than an ecosystem-wide measurement, but it helps illustrate why the costs of proposing changes and accepting them may not fall together.

## New design philosophies have not disappeared

If the question is whether new experiments exist, concrete examples are available. A list of recently noticeable projects must not become a statistic about annual project births, however. These are milestones verified through official announcements or their creators' records.

| Area | Project and verified milestone | What it explores |
|---|---|---|
| Language | [Gleam: 1.0 in March 2024](https://gleam.run/news/gleam-version-1/) | Type checking, a small language specification, and the BEAM and JavaScript runtimes |
| Language | [Mojo: announced in May 2023](https://www.modular.com/blog/a-unified-extensible-platform-to-superpower-your-ai), [1.0 in August 2026](https://www.modular.com/blog/modular-26-5-mojo-1-0-is-here) | Python-like syntax with low-level and accelerator programming |
| Web framework | [Hono: first commit in December 2021](https://zenn.dev/yusukebe/articles/1abed4d99e8893) | A design using web-standard APIs, originating with environments such as Cloudflare Workers |
| Agent infrastructure | [LangGraph: introduced in January 2024](https://www.langchain.com/blog/langgraph) | Controlling agent execution through graphs that include cycles |
| Inference infrastructure | [vLLM: publicly announced in June 2023](https://vllm-project.github.io/2023/06/20/vllm.html) | Memory management for LLM serving through PagedAttention |
| Database | [Limbo: announced in December 2024](https://turso.tech/blog/introducing-limbo-a-complete-rewrite-of-sqlite-in-rust) | Reimplementing SQLite in Rust, with asynchronous I/O and WASM support |

Gleam has [release records](https://gleam.run/news/) from before 2020, and Hono also predates ChatGPT. Treating a 1.0 release, a first commit, and the start of development as interchangeable birthdays could make it look as though new technology had either increased or decreased after AI.

LangGraph and vLLM are also infrastructure for running AI. Demand for them and faster development through generative AI are separate matters. **Being built for AI is not evidence of having been easy to build with AI.**

Even so, this list did not leave me thinking that new experiments with distinct design ideas had disappeared. Moving my attention from competition among web frameworks to inference, execution control, and storage reveals other discussions. My interests may simply be out of step with where new demand is emerging.

These six examples cannot establish that the total number of experiments or the diversity of ideas has increased either. That remains unresolved.

## Do LLMs struggle to propose new hypotheses?

Another question concerns the relationship between LLMs learning existing patterns and the emergence of new design philosophies. Making a familiar architecture easier to implement does not necessarily produce more hypotheses that question its assumptions.

Still, concluding that learned patterns prevent new hypotheses seems a leap. In [Si and colleagues' study](https://arxiv.org/abs/2409.04109), NLP researchers' blind reviews rated an LLM agent's research ideas more novel than human ideas. The authors also reported limits in generation diversity and self-evaluation. Novelty ratings do not establish successful research outcomes.

In [Doshi and Hauser's 2024 experiment](https://pmc.ncbi.nlm.nih.gov/articles/PMC11244532/), short stories using AI ideas received higher individual creativity ratings but became more similar to each other. This concerned creative writing, not demonstrated effects on language or framework design.

The distinction between improving individual output and expanding collective diversity is nevertheless useful. Rather than saying LLMs cannot invent, I would frame my hypothesis as follows: **if many developers ask similar questions and accept the first proposal, implementation volume might rise without broadening the range of designs.** That seems more testable.

For example, I would compare the same requirements under three conditions: design without AI, unrestricted AI design, and AI asked for designs with different underlying assumptions. Alongside completion counts, I would measure distinct execution models and state-management approaches, human blind ratings of novelty, and the proportion passing validation. That would separate proposing ideas from producing workable designs. Designs differing only in names or syntax should not count as different philosophies.

Without those results, convergence in LLM-assisted design remains an interesting hypothesis. It cannot yet be established as the cause of the community changes I have felt.

## There is separate evidence for the feeling of quieter communities

Public conversations can decline independently of development volume.

A [2024 PNAS Nexus study](https://pmc.ncbi.nlm.nih.gov/articles/PMC11421660/) estimated a roughly 25% decline in Stack Overflow posting relative to comparison Q&A sites about six months after ChatGPT's release. It used difference-in-differences analysis of questions and answers; this is not a measurement of the entire developer community in 2026.

Previously, asking a question in public could also expose us to someone else's design choices or frustrations. If the same question gets resolved in a private AI chat, work can move forward without anyone else seeing that conversation.

My hypothesis is that fewer visible public conversations might also mean fewer opportunities to encounter new technologies. Individual developers could be doing more work while finding less stimulation in their communities. I do not think those developments would be contradictory.

A decline in Q&A does not directly establish a decline in discussions about new language designs or in the ideas circulating within communities, however. Those need separate observation.

## The market may be mature, but saturation is not established

If existing frameworks solve many problems, being able to build a new one does not automatically give users a reason to switch. They need to relearn APIs, assemble supporting libraries, and become comfortable with operations and long-term maintenance.

If AI reduces manual coding, the weight of an advantage such as expressing the same thing in fewer lines may change. This connects with my earlier posts on [libraries](../ai-library-design/) and [language choice in the AI era](../programming-languages-in-ai-era/). But whether this has actually increased concentration around existing technologies requires adoption data.

The [Demirer research commentary](https://cepr.org/voxeu/columns/writing-code-versus-shipping-code-productivity-effects-across-generations-ai-coding) reports more new apps without growth in early usage proxied by ratings during their first three months. The authors cannot distinguish quality from discovery and attention constraints. This concerns app markets, not framework-market saturation.

I cannot conclude from these sources that framework or language markets are saturated. It seems more useful to distinguish switching difficulties in mature areas from areas with emerging demand, such as AI infrastructure.

To investigate further, I would first build a population of infrastructure projects first made public between 2020 and 2024, then compare persistence and external adoption over their first 18 months. Projects appearing in the second half of 2025 have not had 18 months of observation yet and cannot go into the same survival-rate table.

At minimum, I would need to decide the following before counting:

- Use a consistent definition of first public availability, separating forks, renames, and 1.0 milestones from new project births.
- Classify frameworks, languages, and middleware, including projects that stopped development.
- Examine external contributors, other projects depending on them, and continued releases at the same elapsed age.
- Separate popularity rankings from design differences. The latter need human classification of ownership, execution models, compatibility, and similar properties.

My counts for four established repositories do not substitute for this investigation. Looking only at existing successes cannot reveal declining entry or failed new projects.

## Closing thoughts

Before investigating, I felt that although AI had made implementation easier, I was not hearing much more from people building the underlying infrastructure. I now think it is better to separate that feeling into several questions.

Public development activity is increasing. The established projects I examined had different PR trends, and their acceleration attributable to AI remains unknown. Experiments with new design ideas continue, but I have not investigated annual births and diversity thoroughly enough to determine whether they have declined.

There were useful observations about reduced public conversation and the work still needed to accept and maintain code over time. Those may also relate to the changes I have felt.

The possibility of LLM proposals converging on similar designs concerns me too. But proposing a hypothesis, making it work, and increasing diversity across many people's output need to be examined separately.

Personally, if AI makes it easier to get started, I would like to see execution models and designs that previously felt too troublesome to try. Languages and middleware still have a long stretch of work beyond the first working implementation. I want to follow how that work changes using measures other than code volume.

Perhaps these worries are unfounded. They may simply reflect the outdated perspective of an engineer with a few too many years behind him, struggling to adapt to a changing era.

Even if today's LLMs have limitations, the progress we have witnessed has been remarkably fast. There are already cases of [AI proposing new solutions to previously unsolved mathematical problems](https://deepmind.google/blog/accelerating-mathematical-and-scientific-discovery-with-gemini-deep-think/). I find it difficult to use today's limitations to draw a boundary around what will be possible tomorrow.

Reading code to understand its structure, or expressing a philosophy through design, may itself become largely meaningless someday. I do not think that what humans can understand and picture in their minds must always take priority.

I only have a vague sense that technology has already become very different from what we knew, and that it will keep changing.

See you next time!
