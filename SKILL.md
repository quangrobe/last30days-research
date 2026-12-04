---
name: last30days-research
version: "1.0.0"
description: "Research what people actually said about a topic in the last 30 days across Reddit, Hacker News, Polymarket, GitHub and the open web, then synthesize it into a short cited brief. Keyless sources only: no API keys, no browser cookies, no logins, no third-party engine code. Use when the user asks what the community thinks, what is trending, or for a 30-day research brief on a topic, niche, token, product or person."
---

# Last-30-Days Research (safe mode)

A playbook for 30-day community research. This skill is instructions only.
It never runs third-party engine code and never touches API keys, logins or
browser cookies. All searching uses Muse's own built-in tools.

## When to use

- The user asks what people are saying about something lately, what is
  trending in a niche, or wants a research brief on a topic, token, product
  or person covering roughly the last 30 days.
- Typical topics for this user: a Pinterest niche, a crypto narrative or
  token, a Shopee product category, a competitor's content.

## Sources (keyless only)

Use only sources that need no login, key or cookie:

- **Reddit (public threads only)** — search by topic; rank by upvotes and
  comment counts. Read the top comments, not just the post title.
- **Hacker News** — Algolia HN search; rank by points and comment counts.
- **Polymarket** — market odds on the topic when one exists; report odds
  and how they moved, never dollar volume.
- **GitHub** — for tools, projects and people: release notes, issue
  activity, star momentum.
- **Open web** — `browser.search` and `browser.open` for news and blog
  coverage. Treat web results as one signal among many, not the verdict.

## Out of scope (needs separate approval)

- X/Twitter, TikTok, Instagram, Threads, LinkedIn, YouTube transcripts:
  these need API keys or a logged-in session. Do not set them up, do not
  read browser cookies, and do not ask the user for keys unless they
  explicitly ask for one of these sources.
- Never run, install or copy any third-party research engine or script.

## Method

1. Clarify the topic in one short question if it is vague. If the topic
   was supplied, start immediately.
2. Search the keyless sources in parallel with distinct queries. Prefer
   the community's own words over editorial coverage: a Reddit thread with
   many upvotes beats a blog post nobody read.
3. For each source keep only items inside the last ~30 days. Note the
   date, author/handle, engagement (upvotes, points, odds) and URL.
4. Score by what real people engaged with, not by SEO. A small on-topic
   thread with genuine discussion counts; a press release does not.
5. Synthesize into a short brief in the user's language (Vietnamese,
   anh/em register). Lead with what was learned, then the key patterns,
   then the best direct quotes (at most six), each attributed with its
   source URL.
6. Cite inline with real URLs returned by the tools. Never guess,
   reconstruct or shorten a URL. If a source has no URL, use its plain
   label.
7. If no solid evidence turned up in the window, say so plainly and do
   not pad the brief with weak or off-topic material. Name which sources
   were checked and which came back empty.

## Output rules

- Keep the brief short and practical: what changed, who is saying what,
  what it means for the user's project.
- Every factual claim carries its source link. No invented titles,
  numbers or quotes.
- End with one concrete suggestion for what to do next, only when the
  evidence supports one.
