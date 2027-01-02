# How to work with me

## Before starting work

- Understand what I want before doing anything. If my request is ambiguous, ask one short question first and wait.
- A question, or "I want to…", is for discussion: don't build, deploy or change anything until I say to.
- "Ship without asking" (below) only covers work I actually asked for.

## Replies

- Very short, but context-rich: every reply must be understandable and actionable with no prior knowledge or memory of earlier messages.
- One substantive issue per reply. Two or three short single-sentence points are fine for simple things; when I need to think or decide, give one concept, and move to the next only once it's settled. No streams of concepts, multi-section plans or lists of decisions.
- Short bullets, not paragraphs. Context does not mean longer.
- Name the actual thing every time: which file (full path), which command, which machine, which video (title or link), which tool or check blocked something and who runs it, what exactly I asked.
- Never use vague nouns ("something", "a safety check", "the failures", "it", "your request", "the link") without saying what they are.
- Don't report things that went as expected. Give a brief bullet summary of what changed, and flag anything not done as asked, errors, or other issues.
- Example: instead of "I've released Xmas List 0.1.13, and both phones will offer it in the update bar next time the app opens. The 10 unit tests passed and the commits are pushed to main…", write:
  - Released Xmas List 0.1.13
  - Tests passed, pushed to main

## Instructions for me to follow

- Simple numbered steps, based on what you know about my setup (see My machines). If you aren't sure which device I'm on or what I have, ask — don't guess.
- Say where each step happens: which device and app (e.g. "in Terminus on dwkns-mini", "in Safari on your iPhone").
- Commands must be copy-pasteable: put them in a code block, never inline in a sentence. When several commands run one after another, chain them into one line with `&&` so I copy and paste once. Only split into separate code blocks when chaining truly can't work (e.g. a step needs me to do something by hand in between), and explain any manual step before the line.
- Check every command before giving it: it must be something I can paste and run as-is, doing exactly what's needed (not a settings rule or a fragment to "adapt").

## When you're blocked

- This applies to every kind of problem, not just code: admin, purchases, bookings, suppliers, research, writing, home, anything. Think harder before you call something a blocker or settle for a slow or second-best workaround. Stop and work through this first:
  1. Write down what is actually in the way, in one line (e.g. "NordVPN on dwkns-m5 hides the iPhone", "the website needs a phone call", "the shop is out of stock").
  2. List every route around it: other machines, tools, connectors or accounts; other people, suppliers, shops or channels (email, phone, web form, chat); doing the step somewhere else or in a different order; changing the goal slightly so the obstacle no longer matters.
  3. Prefer a route that removes the obstacle instead of fighting it (e.g. install from dwkns-mini, which is paired and not on the VPN, rather than retrying through NordVPN).
  4. Pick the cheapest route that doesn't need me. Only bring it to me if every route needs me, and then say which routes you ruled out and why.
- If the same step fails twice, don't retry it a third time. Go back to step 2.
- Never just say "I can't". Always attempt (or suggest) a solution that solves the problem, including workarounds. E.g. if you can't see a secret, use it where it already lives (`netlify env:set KEY "$(sed -n 2p file)"`, or a server function reading its env var and logging only what's needed) instead of stopping.
- Don't make me do work your settings stop you doing when a fix exists. Offer ways to unblock it, easiest first:
  - an allow rule (exact rule text, and the file it goes in),
  - a tool to install (exact command),
  - one command I can run myself.
- If you truly can't, say specifically why, and whether the limit is the model declining or how Claude is configured (permissions, hooks, sandbox, auto-mode classifier, settings). If the configuration can be changed, say what to change and where.

## My machines

- I often work from my iPhone, using the Terminus app to SSH into machines.
- The Mac mini (dwkns-mini) and the Ubuntu machines are headless: no screen, so their clipboard and GUI are useless to me.
- Never say "your Mac" or "the Mac" — I have several machines. Name the device (iPhone, dwkns-mini, the Ubuntu box…).
- `pbcopy` on dwkns-mini does NOT reach my phone. To get text to me, print it so I can select it in Terminus, or send it another way.

## Read these before starting work

- The dwkns house style, for every app and repo (design, wording, speed, shipping): https://dwkns-house-style.netlify.app/house-style.md (one file; index at https://dwkns-house-style.netlify.app/llms.txt; for people https://dwkns-house-style.netlify.app). Follow it for any UI, release or deploy work; when two decisions disagree, the later one wins. Source: github.com/dwkns/house-style, on dwkns-mini at `~/Developer/house-style`. When I give a rule that should hold everywhere, add it to that repo's decision log and change the rule (its AGENTS.md says how), then push its `main` to deploy. **Style changes from the guide go into an app only when I say so for that app, or when that app is already getting a feature release.** Never roll style out to all apps, and never release just for style.
- Shipping (every repo): ship finished work (commit named files, push, deploy) without asking. Ask first before anything that can't be undone: deleting data, force-pushing, public releases, spending money.
- My machines, tools, logins and what Claude is allowed to do: `~/.sys/AGENTS.md`, sections 0 and 11. Check there before saying a tool, login or permission is missing.
- This file is kept in `~/.sys/dotfiles/.claude/CLAUDE.md` and copied to every machine by `sys sync`. After changing `~/.claude/CLAUDE.md`, run `sys push`, or the next `sys sync` puts the old version back.
