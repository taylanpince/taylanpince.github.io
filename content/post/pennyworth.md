---
title: "Pennyworth, My Personal Operating System for Work"
date: 2026-12-12T11:00:00+01:00
draft: true
slug: pennyworth
description: "I built Pennyworth to manage my own AI agents. After a two-minute demo at Polygon, dozens of colleagues asked how to install it."
tags:
- Software
- AI
- Team Leadership
---

A colleague sends me a Slack message asking me to review a pull request. I follow the link, go through the code, leave a few comments on GitHub and get back to whatever I was doing. A little while later I open my to-do list and there’s a task waiting for me to review the same pull request.

I’d managed to automate adding things to my to-do list. Apparently I also needed to automate taking them off.

## Meeting notes and action items

In October I started building [Pennyworth](https://github.com/taylanpince/pennyworth) on top of [Paperclip](https://github.com/paperclipai/paperclip). I wanted a way to manage my own team of AI agents and pull together the information they’d need from my meetings, email, Slack and GitHub.

One of the first things I got working was processing my meeting transcripts. Pennyworth matches a transcript to an event on my calendar, writes up the meeting notes in Obsidian and adds my action items to a task board.

There’s a fairly important distinction between an action item that came out of a meeting I attended and an action item that I’m responsible for. If I agree to review a proposal once somebody else has written it, both of those commitments belong in the meeting notes. Only one of them should end up on my board.

I started pulling in requests from Slack as well, which is how I ended up with the pull request issue. In quite a few cases I’d already done the review by the time I saw the task.

The [solution](https://github.com/taylanpince/pennyworth/blob/master/docs/DECISIONS.md#d-21-review-requests-close-themselves-from-github) was a little bit of code that periodically checks GitHub. If I’ve submitted a review, Pennyworth closes the task. There’s one small caveat. The timestamp of my review has to be *after* the Slack message. Otherwise, when somebody addresses my comments and asks me to take another look, my previous review immediately takes the new request off my list.

## Ada, Grace and Linus

At some point I added the ability to assign tasks to coding agents. I gave them names and each one was hooked up to a different tool. Ada was running Claude Code, Grace was running Codex and Linus was using OpenRouter.

In November I [looked at a month’s worth of activity](https://github.com/taylanpince/pennyworth/blob/master/docs/DECISIONS.md#d-60-the-crew-as-roles-with-the-engine-a-setting). Out of 324 jobs, I’d assigned 92% to Ada.

A single task can involve quite a few jobs, so I also went through the 113 engineering tasks from the same period. In 34 of them I was asking for a review of somebody else’s code or a spec. Another 13 were investigations and incidents. In the meantime, about 40% of the requests I’d sent to Alfred, my general purpose assistant, involved writing.

I ended up reorganizing the team. Linus now reviews code and specs, Grace handles production issues and Ada works on features. Ursula took over a good chunk of the writing from Alfred. I can pick the model and provider separately, so I can have Ada implement a change using Claude Code and ask Linus to review it using Codex, all within the same task.

## Working with the agents

Each agent has its own set of tools and its own memory. For example, if I’m going back and forth with Ursula on a draft and I ask her to remember a particular preference about my writing style, she’ll have access to it the next time I ask her to write something. There’s really no reason for Grace to get this information every time she’s looking into a production issue.

An agent can also suggest that we keep something in memory. I can see which task triggered the suggestion and edit it before I accept it. I can also set rules that apply to everybody.

Pennyworth has grown into a bit of an operating system for my work. I can go from a conversation in Slack to a task on my board, have a few agents work on it together and ask Ursula to publish a write-up on [Primer](https://github.com/0xPolygon/primer) for the team to review.

There’s even an agent called Lucius whose job is to work on Pennyworth itself. I can ask him to make a change to the board and he’ll open a draft pull request. Linus goes through the changes and I get to do the final review and merge it.

## A two-minute demo at Polygon

I did a two-minute demo of Pennyworth at one of our company all-hands meetings. Afterwards I had dozens of people asking me how they could install it.

Up until then, I’d been building Pennyworth for a grand total of one user, myself. I knew I was on to something when I started getting all these requests, so I went back to work on making it easier for other people to set up and use.

Our CTO liked it enough that he took it on as an official Polygon project and started working on it himself. We now have a whole team getting Pennyworth ready for everyone at Polygon.

If you’re curious, [the code is on GitHub](https://github.com/taylanpince/pennyworth). There’s also a fairly extensive [log of the decisions](https://github.com/taylanpince/pennyworth/blob/master/docs/DECISIONS.md) I’ve made along the way.
