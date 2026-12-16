---
title: "Porting My Compose Desktop App to Rust"
date: 2026-12-16
draft: true
translationKey: "posts/compose-to-rust"
categories:
  - rust
  - compose
image: "../../images/rust.webp"
tags:
  - kotlin
  - compose
  - rust
  - gpui
  - ai
  - benchmark
---

I have a desktop app I built for my own use. These days I’ve been adding to it little by little with the help of AI.

I’ve been quite happy using it day to day, though I’d always noticed that it took a beat to open. Then one day I happened to check Activity Monitor and saw that this one app was using nearly 3 GB of memory. Even for an app that handles images, did it really need that much?

I decided to see how much I could cut down on both startup time and memory use. This is a record of how that went.

## An app I built for myself

As I mentioned in [an earlier post](../ai-and-service-interfaces/), there’s an image site I use quite often. The ads bothered me, and searching for images, downloading them, and keeping track of what I’d downloaded was a hassle. So I built a desktop app for my own use.

This was back when I was still writing the code myself. I knew Kotlin well, I was curious about [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/), and I wanted to use the app on both Mac and Windows. That’s how I settled on Compose.

All I wanted at first was a way to download images in batches. Then I thought it would be nice to look at the images I’d just downloaded, so I added a viewer. At that point, opening a separate web browser just to pick out images to download started to feel like a chore, so I added a browser too. As I used the app, I kept adding things I wanted, including library management, automatic updates, favorite searches, and filters.

## How far could I get with Compose?

I started with the Compose app. I had SQLite and Compose initialize in parallel and skipped some checks that had been running on every launch. The biggest improvement came from the JDK 25 AOT cache. In a separate test I ran at the time, the app took 2.27 seconds to accept keyboard input. Changing how it initialized brought that down to 2.00 seconds, and adding the AOT cache brought it down to 1.23.

I was pretty happy with startup time by then. On the memory side, I reduced the amount of spare memory the JVM kept around and shrank the GPU cache. In one test, browsing through 96 images took memory use to 1.3 GiB, down from 1.5–1.6 GiB. Peak usage hadn’t changed at that point.

I went on to keep images at just the resolution needed for the list and clear the page cache when I closed the viewer. Still, I didn’t want to decode the same image every time I looked at it. If I set aside some memory for caching images, how much of the rest was going toward things like running the JVM?

## What if I rewrote it in Rust?

A few years ago, I doubt I’d have rewritten an entire app in another language just to satisfy my curiosity. These days, when I want to add a feature, I already have AI read the existing code and implement it. With a working app to go by, how much work would I have to do myself to get a second one built?

I’d read about [Discord’s early access release of Phoenix, a Rust rewrite of its desktop app](https://discord.com/blog/discord-patch-notes-december-14-2026) and [Amazon S3 gradually rewriting performance-critical parts of its request path in Rust](https://aws.amazon.com/jp/blogs/aws/twenty-years-of-amazon-s3-and-building-whats-next/). I’d been wanting to try it with my app. Just then, [GPT-6.3 Astra brought persistent mode to Codex](https://openai.com/index/introducing-gpt-6-3-astra/), so I decided to see if I could match the features and usability of the existing app and benchmark the two versions.

## The part of the port that came easily

I limited the port to macOS and used [GPUI](https://gpui.rs/) for the UI. Previously, there was only so much Codex could get through in a single turn. In persistent mode, it launched both apps, compared screenshots, tried out the functionality, and kept making adjustments on its own.

When I opened the comparison Codex put together, I found 30 pairs of screenshots showing the two apps side by side. It had also tested scrolling through lists, turning pages in the viewer, and opening and closing windows repeatedly. Getting most of my everyday features working with the controls I was used to turned out to be surprisingly straightforward.

In the past, even to display a single image, I’d have started by looking into which Rust library to use. Then I’d have gone through the documentation to see what APIs it offered, what the library took care of for me, and which errors I’d have to handle myself. This time I could leave everything from choosing libraries to implementing features and comparing their behavior to the AI. That left me with far fewer decisions to make myself.

Both apps had a library view, but the Rust version couldn’t use my existing SQLite database. It had created a new database with a different table structure. Even after I had Codex make the two apps share a database, I kept seeing new thumbnails being generated. I already had them on disk as WebP files. The Rust app was making a second set as PNGs in another directory.

I’d been adding features a little at a time since the days when all the app did was download files. I took it for granted that after an update I could still use yesterday’s data. When I asked for the same features, I never spelled out that the new app had to read and write the existing database and cache.

I had the Rust app reuse the WebP thumbnails on disk as well as the database. Now I could switch between the two apps and browse the same library.

### Scrolling through the same list a few times

Each time I scrolled through the same list in the Rust app, memory usage went up. With a set of test images, Metal allocations started at 135 MiB and climbed to 252 MiB, 369 MiB, and then 486 MiB on successive passes. I was looking at the same images every time.

Removing an image from the app’s cache left its GPU texture in GPUI. My implementation needed an explicit call to `drop_image()`. With that change, Metal allocations held steady at 123 MiB across all three passes.

## Running the benchmarks

Partway through the port, I compared the AOT-enabled Compose app with the Rust app on an M2 Pro Mac with 32 GB of memory. These results predate the increase in the cache limit. I used 16,384 test JPEGs, blocked network access, and started a fresh process each time, leaving the OS file cache intact.

| Metric | Kotlin / Compose | Rust / GPUI |
|---|---:|---:|
| Time to first window | 831 ms | 250 ms |
| Time from opening the library to seeing thumbnails | 220 ms | 100 ms |
| Memory use (physical footprint) | 335.6 MiB | 83.9 MiB |
| Installed size | 245.4 MiB | 31.6 MiB |

I launched each app five times with an existing index. Time to first window is the median of all five runs. Thumbnail time and memory use are medians for the runs where I could verify that thumbnails appeared, five for Compose and four for Rust. I measured memory about 4.2 seconds after sending the keyboard shortcut to open the library.

The Rust app took about a third as long to open a window and used about a quarter of the memory shortly after launch. The nearly 3 GB I mentioned at the start was a reading I took during everyday use. These measurements can’t tell me how much memory the Rust app would use after a similar stretch of use, or how much of the difference between the two apps came from the JVM.

What surprised me most was that even the thumbnails appeared sooner in the Rust app. When I used both apps, Rust was the one where I often felt I was waiting for images.

## Why did the Compose app feel faster?

### What happened before I opened the library?

For one thing, the 100 ms figure leaves out a run where I couldn’t verify that the thumbnails appeared. Including runs with a fresh index, I could verify they appeared within 3.8 seconds in ten out of ten runs for Compose and eight out of ten for Rust. The window was inactive on both occasions when I couldn’t verify it. I never pinned down the cause.

At the time, the Rust app started scanning the disk in the background at launch. The Compose app waited until I opened the library. Starting the timer when I opened the library gave the Rust app credit for work it had already done. When I put off watching for file changes along with the scan, though, files added while I had another tab open stopped showing up. I ended up starting the file watcher at launch and saving the full scan for when I opened the library.

### Waiting for the rest of the images in the browser

The browser was one place where images seemed to load faster in the Compose app during everyday use. It turned out the Rust app fetched the details for six items at a time but sent only two image requests at a time. I could have run benchmarks against local images all day without finding that out.

I let the app send up to six image requests at once and tried it against a local HTTP server with a 150 ms delay. The time until the fourth thumbnail response started dropped from 316 ms to 154 ms. The first response had already been coming in at 155 ms, so there was hardly any difference there. When I looked at the list, I was still waiting for the rest of the images long after the first one appeared.

### Scrolling back to an image I’d just seen

There was a catch to the earlier fix for GPU textures. Discarding images the moment they went off screen meant reading them from disk again when I scrolled back up. That’s when I realized how often I scroll back up for another look at an image.

So I started keeping recently displayed images in the cache for a while. The Rust app felt much faster, but it also started crashing a lot. Sometimes I’d be scrolling through the browser. Other times I’d just be sitting there waiting for the thumbnails to appear when the window would suddenly disappear.

Using the crash logs, I reproduced the problem. When an image scrolled off screen and the app kept it in the cache, the code could try to release the same Metal texture more than once. While the thumbnails were loading, the screen updated as each image came in, even if I didn’t touch a thing. That explained why the app could crash while I was just waiting. After I changed when the app released the textures, I could no longer reproduce the crash with the same steps.

[GPUI is still pre-1.0](https://gpui.rs/docs/reference/versioning/), and the model may have had fewer examples to learn from. That’s speculation on my part. What I could establish from the logs was that the port sometimes failed to release a texture and sometimes tried to release the same one more than once.

Later, I raised the thumbnail cache limit from 32 MiB to 160 MiB. After scrolling down 20 rows and back, the app went from reusing three of the six thumbnails to reusing all six. It uses more memory, and I much prefer it this way.

### Using the app during downloads

When I tried downloading images, the app rejected an existing folder on macOS because two identical-looking folder names used different Unicode normalization forms. Retrying just a few images could also reset the progress indicator. I was surprised how much could differ behind a download button that looked and worked the same up to the moment I clicked it.

The thumbnails flickering during downloads had another cause. When I downloaded several images, each new file changed the folder’s modification time. The library took that as a reason to reread even the first image, which had long since finished downloading. I changed it to check whether the source file for the thumbnail itself had changed.

## The original app got faster too

One surprise was that the Compose app wrote about 1.7 MiB to disk every time it started, even when nothing in the library had changed. It was extracting several native libraries to temporary files on every launch. Once I bundled them with the app at build time and loaded them directly, disk writes fell from 1,780 KiB to 32 KiB. The first window appeared in 699 ms, down from 831 ms.

I’d been quite happy with startup time once I got the AOT cache working. I doubt I’d have looked any further if I hadn’t had the Rust app’s disk writes right there to compare.

I wouldn’t ordinarily build a second app just to double-check what a perfectly usable app was doing at startup. AI has made it feasible for me to try investigations I’d have passed up because of the effort involved. I wonder how many things like this we’ve overlooked in codebases that predate AI coding tools. When I read about someone discovering a vulnerability that’s been there for years, I wonder if the lower cost of investigating has something to do with that too.

## Closing thoughts

It feels great to have a window open right away without waiting for the JVM to start. Once I’m looking through images, though, there are still plenty of times when the Compose app feels faster. I also found it easier to get the Compose app to a point where I could rely on it. Getting this Rust version running on Windows will probably take another round of trial and error. The Compose app runs even on Linux, and I can’t recall making any major adjustments for it.

In [Which Programming Languages Suit the AI Era?](../programming-languages-in-ai-era/), I wrote that the cost of learning a language would probably matter less when choosing one. Having ported an entire app, I’m more convinced of that than ever.

Yet until I tried the port, it never occurred to me to spell out that I needed to keep using my existing data or that an image should reappear immediately when I scrolled back to it. I relied on both behaviors every day.

It’s easy to overlook things like that if I choose a language on CPU and memory figures alone. Even within the Rust app, the version I preferred was the one that used more memory for a bigger cache.

Whenever something seemed off, I could open the original app and try the same thing. Given how many differences turned up even with that reference, I’d be more careful choosing what to build with from scratch. Next time I build a similar app, I’d like to go beyond timing the first image. Before settling on a language and framework, I’d try scrolling back and forth through the list during a download on each operating system I want to support.

See you next time!
