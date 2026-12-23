---
title: "Part 8: Verifying Agent Output — Don't Trust, Verify"
date: 2026-12-24
slug: verifying-agent-output
lang: en
pair: memeriksa-hasil-kerja-agen
excerpt: "The agent runs on its own and knows its boundaries. Now the quieter question: who checks its output, and how do you do it without turning it into another job."
tags: [tutorial, ai-agent, verification, productivity]
draft: false
series: setup-ai-agent
series_title: Setting Up Your Own AI Assistant, Step by Step
part: 8
---

Part seven ended by pointing here: your agent runs on its own, knows its boundaries — but who checks its output?

This is the step people skip when they first use an AI assistant. They see a neat summary, clean language, and trust it right away. An agent can make mistakes just as neatly as it produces correct results. The more you rely on it, the less you tend to check.

## Three reasons you have to check

Not optional. Here is why.

Language models do not understand content. They arrange the most probable words, not the most correct ones. Ask how many donors gave last month, and the agent might answer with a number that sounds right — and is entirely made up.

Context drifts. Today the agent gets what you mean. Tomorrow, after ten other commands pile up in the history, "meeting summary" might become "summary of last month's meeting." Small shift, easy to miss in the first sentence.

Then there are the tools. Since part five the agent can touch work apps — calendars, notes, archives. A small slip in a command can turn into a real action in a real app. One mistyped line, one message to the wrong group.

The question is not whether the agent can be wrong. It is how soon you notice.

## Three error types that slip through

Not all errors weigh the same. These three get past most eyeballs.

Fact errors: wrong date, wrong name, mismatched number. Easiest to catch — as long as the original source is open beside you. Without it, they pass quietly.

Format errors: the agent fills the wrong column, uses different punctuation, or writes a number in a format another app reads incorrectly. This is why uploads fail without a sound.

Context errors: right content, wrong person. Or wrong time. Hardest to detect automatically, because the sentences themselves look fine.

## Making verification part of the routine

One habit worth building: do not read the agent's output first. Open the source. A file, a calendar, a note — glance at it, then compare.

If the output is a message headed to a group, read it as if you are receiving it. The first sentence often sounds fine. By the third, something usually feels off. That is the cheapest alarm you can install.

For numbers or structured data, ask the agent for two things: the result, and where it got the data. If it cannot name a source, do not use the result. Simple rule, filters out a lot of noise.

For agents running unattended since part six — morning briefs, weekly reports — trusting the output without routine checks is like leaving a key under the doormat. Add one verification step at the end of every automated task.

Something as simple as: the agent checks whether the numbers are plausible. If not, it stays silent and sends nothing.

The pattern: "before sending, make sure A, B, and C hold." An agent with this rule will hold back suspicious results. That beats a wrong message landing in a busy group.

## Closing with a look ahead

Verification is not about distrust. It is about respecting the agent's work enough to make sure the result is worth sending. Small distinction, real difference.

This part completes part seven: there we drew the fence, here we check what goes through it. Two sides of the same coin — security and quality.

With the agent running, bounded, and its output verified, part nine addresses the feature everyone asks about but few set up: long-term memory. How to keep what matters from conversations, so the agent does not start from zero every time you talk to it.