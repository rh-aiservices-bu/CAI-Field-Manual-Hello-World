---
title: Agent quickstart
description: "Hand the manual to your AI agent: page actions, the setup prompt, and the markdown outputs."
weight: 20
icon: fa-solid fa-robot
---

Every field manual on this site is written for two readers at once: you, reading HTML filtered to your version and ops mode, and your AI agent, reading the same page as markdown.

## Two readers, one page

Human and agent share the same source. You see the rendered page with your RHAIE version, ops mode, name, and cluster substituted in. The agent sees every variant labeled and every token at its shipped default. [Definition]({{< relref "/hello-world/what-is-a-field-manual/definition" >}}) states the contract; this page is where you use it.

## One page to your assistant

Open any manual page and find the page menu: the `▾` caret next to the title. The keyboard route is `⌘K` (or `Ctrl+K`) → type to filter → look in the **Page actions** group.

| Action | What it does |
|---|---|
| **Copy markdown** | Copies this page's markdown to your clipboard. Paste it into any chat. |
| **View markdown** | Opens the raw `index.md` for this page in a new tab. |
| **Open in ChatGPT** | Opens ChatGPT with a prompt pointing at this page's URL. ChatGPT fetches the markdown and answers from it. |
| **Open in Claude** | Same prompt, for Claude. |
| **Open Gemini** | Opens the Gemini app. It does not pre-fill a prompt — paste the page URL yourself. |
| **View edit history** | Opens the GitHub history for this page. |

> **Status gate:** open the palette (`⌘K`) and start typing the page title or `>` — you should see the row in the **Page actions** group. Close with <kbd>Esc</kbd>.

Screenshots and selector behavior are walked through on [Showcase]({{< relref "/hello-world/what-is-a-field-manual/showcase" >}}).

## The whole manual, one file

Per-page markdown works one page at a time. For the whole manual at once:

- **Site index** — [`llms.txt`]({{< relref "/" >}}) lists every page and every full-text bundle.
- **This manual, one bundle** — [`hello-world/llms-full.txt`]({{< relref "/hello-world" >}}) is the flattened markdown for every chapter in the Hello World manual, including this one.

> **Status gate:** open `llms.txt` and you should see this manual listed under Documentation index and Full-text bundles. Open `hello-world/llms-full.txt` and search for "Agent quickstart" — this page is in the bundle.

Every markdown output carries **every** variant block labeled and every customize token at its shipped default (`guest`, `.ocp.abcd.sandbox1234.opentlc.com`). Only the rendered HTML filters and substitutes — the agent always sees the complete picture.

## An agent that sets itself up

The last Page action hands the entire repo to an AI agent that runs on your machine:

1. Open the command palette (`⌘K`) and choose **Feed it to my AI Agent**.
2. Click **Copy prompt** in the dialog, then paste it into Claude Code or Codex in an empty directory.
3. The agent clones `https://github.com/rh-aiservices-bu/CAI-Field-Manual-Hello-World.git`, reads `README.md`, skims the chapter indexes in `content/hello-world/` so it knows what the manual covers, works from the markdown directly, and only builds or serves the site when a task needs rendered output; it then reports what the manual covers and **asks what to do next**.

You made one paste. The manual did the rest. The prompt text itself is not duplicated on this page — its single source is the dialog — so it cannot drift.
