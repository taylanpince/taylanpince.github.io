---
title: "Building Primer to Review Documents with AI Agents"
date: 2026-12-12T10:00:00+01:00
draft: true
slug: primer
description: "How a tool I built to share interactive HTML reports from my AI agents became the primary way we review documents at Polygon."
tags:
- Software
- AI
- Team Leadership
---

Back in May, I started building [Primer](https://github.com/0xPolygon/primer) for my own use. I wanted an easy way to share interactive reports, HTML pages and Markdown files with other folks at Polygon. I also wanted to be able to go back and forth with an AI agent while it was doing research or helping me plan the architecture of a project.

For example, if I’m going through a fairly lengthy proposal, I might have a question about a specific assumption the agent made halfway through the document. I’d like to be able to highlight a couple of words and ask “How did you arrive at this number?” That’s pretty much all the context the agent needs if it knows what I’m pointing at.

## Sharing interactive reports

Let’s say I ask an AI agent to go through a bunch of data and generate a report for me. With very little additional effort, I can get it to build a fairly elaborate HTML page with interactive charts. I can play around with the date ranges, filter out some of the data and drill down into individual data points.

Now I’d like to get a couple of people on my team to look at the same report. I can take a screenshot and drop it in Slack, at which point the first person who wants to change the date range has to come back to me. I can also send them the HTML file. That works fairly well until we start discussing the contents of the report.

Essentially, I wanted the commenting functionality in Google Docs applied to an arbitrary HTML file.

The [original spec](https://github.com/0xPolygon/primer/blob/master/docs/prd-primer.md) was fairly limited in scope. I’d upload a self-contained HTML file, get a link back and share it with the team. Anybody with access could play around with the report, select a piece of text and start a discussion about it.

There’s a slightly tricky detail here. I’m uploading a web page with a bunch of JavaScript that I haven’t necessarily read. The interactive bits of the report depend on that JavaScript running in the browser. At the same time I don’t want to give it access to my Primer account.

Primer loads the report in a sandboxed iframe. A little script running inside the frame tells the parent page what I’ve selected and where it is on the screen. Primer can then display a comment next to the selection, while the report itself has no access to my session.

## Getting the agent to read the comments

Once I shared Primer with the team, people started using it religiously. When the feedback and feature requests started coming in, I knew I was on to something.

Looking back at the original spec, I’d explicitly left out the ability for an agent to publish a document. A few weeks later I was working on an [MCP server for Primer](https://github.com/0xPolygon/primer/tree/master/apps/mcp). I also built and published an [agent skill](https://github.com/0xPolygon/primer/blob/master/plugins/primer/skills/primer/SKILL.md) that let agents automatically publish their work to Primer, read the comments and update the document. That’s when things really clicked and usage took off.

To give you an example, let’s say I’m putting together a write-up on our [Agglayer 1.0 release](https://polygon.technology/blog/agglayer-v1). Somewhere in the document the agent mentions that transfers take less than 15 minutes to settle.

That’s accurate if you’re moving funds from a connected chain back to Ethereum. In the other direction it takes less than two minutes. If I highlight the sentence and ask which direction we’re talking about, somebody from the team can reply with the numbers for both directions.

I can now ask the agent to go through the comments and update the document. Everybody who has the original link will see the new version. I can also pull up the two versions side by side and see exactly what changed. The original conversation stays with the version we were discussing, which is handy if the sentence we were commenting on is gone altogether.

## Using Primer at Polygon

Primer is now the primary tool we use for internal reviews across Polygon.

The person reviewing a document doesn’t need to know which agent generated it, or even have an account with the same AI provider. As far as they’re concerned, they’re opening a link in their browser and leaving a comment. I can also have a completely different agent pick up the discussion and work on the next revision.

We’ve [open sourced Primer](https://github.com/0xPolygon/primer). If you’d like to play around with it, the [local setup](https://github.com/0xPolygon/primer#quickstart-run-it-locally) comes with two test users. You can upload a document in one browser window and open it as a reviewer in a private window.
