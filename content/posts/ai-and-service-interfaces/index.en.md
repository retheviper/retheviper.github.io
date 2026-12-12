---
title: "In the AI era, does every service still need its own UI?"
date: 2026-12-12
draft: true
translationKey: "posts/ai-and-service-interfaces"
categories:
  - ai
image: "../../images/ai.webp"
tags:
  - ai
  - web
  - architecture
  - frontend
  - backend
  - mcp
---

Lately, I’ve been using AI connectors to work with several services from one place. I open fewer apps and hunt through fewer menus when I need to find a document or check my schedule. As that starts to feel normal, I find myself wondering how often I really need to open a service’s own interface to use it.

In [How Web App Development Changes in the AI Era](../web-app-development-in-ai-era/), I wrote about what the server should be responsible for when AI starts operating web apps. This time, I want to look at it from the user’s side. Being able to ask AI to build a screen and having fewer app-specific interfaces to learn are two different changes. I’m more interested in the second one.

## CRUD became routine while interfaces evolved

Until a few years ago, when I thought of a web app backend, I often pictured building the same set of create, read, update, and delete endpoints for each table. There was also the [Backend for Frontend (BFF)](https://samnewman.io/patterns/architectural/bff/) pattern, which could combine existing API responses to suit a particular client. [Supabase](https://supabase.com/docs/guides/api) can generate a REST API from a database schema, and [MySQL REST Service](https://dev.mysql.com/doc/dev/mysql-rest-service/latest/restApi.html) can expose selected database objects through REST. With tools like these, there was less routine data-access code to write by hand.

Meanwhile, a lot of thought went into what users see first, how they interact with a screen, and when they get feedback. [Node.js](https://nodejs.org/learn/getting-started/introduction-to-nodejs) helped the JavaScript ecosystem grow by using V8 to run JavaScript outside the browser. I think demand for better browser apps played a part in that growth, too. I see the same concern in the shift of attention from static pages to single-page applications, and in the renewed interest in [server-side rendering (SSR)](https://web.dev/articles/rendering-on-the-web) in modern frameworks. How quickly can users see the content, and how smoothly can they interact with it once it’s there?

## What I want to do and what the interface asks of me

When I open online banking, I usually want to check my balance, look through recent transactions, or make a transfer. To do that, I have to remember which menu lets me select an account and which screen has the date filter. Even if I only want my balance, I may go through a screen promoting loans or investments. The irritation I feel with ads on websites or YouTube comes from a similar place. The service has a goal of its own, and it inserts that goal between me and the article or video I came for.

I once built a desktop app for a website because I found its ads distracting and its search interface awkward. Once I understood which search parameters the frontend sent to the server and what data came back, I could use that data to arrange the search flow and present the results in a way that suited me. Seeing how different the same service could feel made me wonder even more how often I needed to go through the interface it provided.

Interface designers have to make features discoverable for many people, help them predict what will happen when they act, and meet the needs of the business. Users have long been able to rearrange a dashboard or choose another app that fixes a particular frustration. But rearranging a dashboard takes some learning too, and even a more convenient app is built around ways of working someone anticipated in advance.

What I find interesting about connectors is that I can start by saying what I want to do. If a service exposes a capability as a tool through something like the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/specification/2025-11-25/server/tools), the AI can call that capability directly without finding a button on a screen. Even a task that spans several services can start in one place.

## An interface that appears for the task at hand

If I ask to see last month’s transactions and only need a single figure, a short text answer is enough. If I want to go through each transaction, a sortable, filterable table is more useful. Changing the dates in place feels more natural than asking the AI again every time. The conversation can be the starting point, with the display chosen to suit the task.

That led me to research on generative UI. [Generative Interfaces for Language Models](https://aclanthology.org/2026.findings-acl.74/), published in Findings of ACL 2026, compares interactive UIs generated for users’ requests with conventional chat. In Google Research’s [Self-Evolving Systems](https://research.google/pubs/self-evolving-systems-moving-beyond-deterministic-interfaces-to-adaptive-generative-interfaces/) study, 72 people compared interfaces in a digital banking prototype. On the System Usability Scale (SUS), a measure of perceived usability, the fixed interface scored 53.96 and the adaptive generative interface scored 84.38. That result comes from a particular prototype, but it suggests there can be value in adapting the interface to the task within the same service.

There are several ways to deliver such an interface. With [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/), a form or chart prepared by a service can appear inside the conversation. With an approach like [A2UI](https://a2ui.org/), the AI can specify what to show and how to arrange it, and the client can render it using registered components. The recipient and amount can appear in a familiar transfer confirmation, while the information leading up to it can vary with the task.

## More ways in make the backend’s responsibilities clearer

Getting AI to write code makes it easier to build an app with just the information I want to see. That may be all I need to summarize transaction data I already have. When money actually moves, the same permissions and limits need to apply and the result has to go into the same ledger, whether the request comes from the bank’s app or through an AI. If the connection drops before a response arrives and the same request is sent again, the transfer should happen only once.

An AI can use “send it to the same person as last month” to identify possible recipients. Its inference can vary even for the same request. Once the amount and recipient account are confirmed, calling the defined operation directly avoids an extra wait. AI can write that code, and the running service can validate the confirmed input, update state in a transaction, and return the result. The experience is consistent when the same rules apply whichever way the user gets there.

That makes the capabilities the backend exposes more important. If operations such as checking a balance, reviewing transfer details, and executing a confirmed transfer have clear meanings, the bank’s app and the AI can use the same underlying operations. [From Human Interfaces to Agent Interfaces](https://arxiv.org/abs/2603.20300) also explores the idea of designing around capabilities that agents can call and combine. Routine CRUD can become standardized while the service still owns the rules for its shared data and operations.

## Where this leaves me

It’s quicker to scrub a little further along a video timeline or zoom into a photo by hand. In a tool I use every day, there’s value in knowing a control will be in the same place each time. And services that earn revenue from advertising or product promotions may have little incentive to let people get things done without going through their own screens.

Even so, for tasks with a clear goal, such as checking a balance or filing a routine internal request, I expect we’ll spend less time going through fixed screens for each service. I think frontend work will gradually shift from building a dedicated screen for every step toward presenting information clearly when it’s needed and giving people a way to verify it or act on it directly.

I used to start by asking how to arrange the underlying operations so a screen would be easy to build. These days, if the same capability is going to be used from our own interface, another client, and an AI, my first question is what the service itself should promise. The more freedom users have in how they reach a service, the more I think they’ll choose it for what they can count on it to do.

See you next time!
