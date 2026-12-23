# Setup Content Discovery

Build an AI agent that finds posts worth remaking for your business, and gets better at it every
time you say yes or no.

You run setup once. Claude researches your business, then shows you real posts from Instagram,
TikTok, YouTube and X, one card at a time. You answer yes or no and say why. Every answer is saved
in your **corpus**, and Claude reads the whole corpus before each new search.

## What you need

- **The Claude desktop app** on a paid Claude plan. This runs in the **Code** tab. No coding needed.
- **A free [Klint](https://tryklint.ai) account.** Klint is how Claude searches social media. New
  accounts get free credits, with no credit card.

## Set it up

**1. Connect Klint to Claude** (one time)

- In the Claude app, open **Customize → Connectors**. Click **+ Add**, then **Add custom connector**.
- Name: `Klint` · URL: `https://mcp.tryklint.ai/mcp`
- Choose **Sign in now**, click **Add**, and sign in or create your account.

**2. Open a folder**

Make a new, empty folder called `content-factory`. In the Claude app, open the **Code** tab and
choose that folder.

**3. Paste this**

```text
Install the setup-content-discovery skill from https://github.com/david-roberts-94/shareable-marketing-skills/tree/main/setup-content-discovery and run it.
```

Say yes when Claude asks to download the files and use Klint, then give it your website and your social accounts.
No accounts yet? Your website is enough.

## Use it

Open your `content-factory` folder in the Code tab and type `/find-content`. You can also say:

- **"find new posts"** to search again
- **"show my swipe file"** to see every post you said yes to
- **"save this one"** with a link to a post you found yourself

The reason matters more than the yes or no. "No, it's boring" teaches it little. "No, this is for
accountants, not for the people who hire them" teaches it a lot.

## What it costs

In our test, setup and the first 12 cards used about 140 Klint credits, and each later search about
100. A new account's free credits cover setup and several searches. Klint never charges you
automatically.

## What's in your folder

```text
content-factory/
  CLAUDE.md               tells Claude how the folder works
  business.md             what Claude learned about your business (correct it any time)
  discovery/
    corpus.jsonl          every post you were shown, your answer, and your reason
    searches.jsonl        what each search found, so weak ones aren't repeated
  .claude/skills/
    find-content/         the skill you use from now on
```

Back up `corpus.jsonl`. It is the one file you can't get back.

## Instructions for Claude

Copy everything in this folder's `skill/` folder to `~/.claude/skills/setup-content-discovery/`,
keeping its subfolders. Replace an older copy if there is one. Then read the `SKILL.md` you copied and follow it.

Made by [David Roberts](https://www.instagram.com/davi.d_roberts/), co-founder of
[Klint](https://tryklint.ai).
