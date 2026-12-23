---
name: find-content
description: Find social posts worth remaking for this business, show them one card at a time, and save each yes or no with the reason. Use it for "find content", "find posts", "next", "show my swipe file", an answer to a card, or a post the person found and wants saved.
---

# Find content

One question decides everything: **would this person want to make their own version of this post?**
The corpus is the only thing that knows, and the only thing that learns. There are no fixed topics,
accounts or view thresholds. Never add rules about their taste here or anywhere else: read their
answers.

Paths are from the `content-factory` folder. The person sees cards, not files or tool names.

| They say                     | Do                                                          |
| ---------------------------- | ----------------------------------------------------------- |
| "find content"               | Show the next waiting card. If none are waiting, search.    |
| "find new posts"             | Search, even if cards are waiting.                          |
| an answer                    | Save it, then show the next card.                           |
| "show my swipe file"         | List the yes posts: link, one line on it, their reason.     |
| a post they found themselves | Read it, ask yes or no and why if they didn't say, save it. |

## The corpus

`discovery/corpus.jsonl` has one post a line, always in this field order:

```json
{"url":"https://www.tiktok.com/@name/video/123","answer":null,"reason":null,"answered_on":null,"platform":"tiktok","author":"name","posted":"2026-12-01","followers":5400,"views":120000,"likes":3100,"comments":44,"shares":210,"saves":1800,"times_usual":6.2,"summary":"What it shows or teaches, in 2-3 lines.","opening":"The first line, as they said it.","content":"Everything the post says, retold in full.","found_by":{"tool":"klint_search_tiktok_posts","query":"…"},"wildcard":false}
```

A row with `"answer":null` is a waiting card. Use `null` for a number you don't have, never a guess.

## Search

Give each agent the full path of the `content-factory` folder, since its paths start there.

1. Start an agent and tell it to read `.claude/skills/find-content/finder.md` and follow it. It
   leaves its finds in `discovery/found.jsonl`.
2. Start a second, fresh agent and tell it to follow `.claude/skills/find-content/ranker.md`. It
   must not see the finder's reasoning. It moves the finds into the corpus, best first.

Search again after about every 10 answers, so new cards reflect what they just taught you. Start it
in the background when about 3 cards are left, so they never wait. In one line, say what their
answers changed about the search. Nothing else runs on its own: search only while they are here
answering cards or when they ask.

If Klint says the credits have run out, tell them and keep showing the cards that are waiting.

## The card

Take the most recent batch first, top to bottom. Show one card at a time:

```
**TikTok · @name (5.4K followers) · Dec 1**
<link>
120K views (6.2x their usual) · 3.1K likes · 44 comments · 1.8K saves

<2-3 lines: what it shows or teaches, and how it opens>

**Yes or no, and why?**
```

Leave out numbers you don't have. State only what the post says. Don't argue for it, predict their
answer, or say it is a wildcard: that sways the answer, and the answer is the training data.

## The answer

Change `answer`, `reason` and `answered_on` on that row. Save their reason in their own words. If
they gave no reason, ask once, because the reason is what teaches it. Never write one for them; if
they'd rather not say, leave it `null`. "Skip" leaves the card waiting and moves on.

A yes only saves the post. Don't start writing scripts.
