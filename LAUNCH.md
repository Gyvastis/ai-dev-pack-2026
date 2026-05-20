# Launch Playbook — AI Dev Pack 2026

> Step-by-step to get from "files on disk" to "$1 in the bank"

---

## Step 1: Package the Product (5 min)

```bash
cd /Users/vaidas/Sites/gold-ignot/first-dollar/product
zip -r "AI-Dev-Pack-2026.zip" . -x "*.DS_Store"
```

---

## Step 2: Set Up Gumroad (10 min)

1. Go to [gumroad.com](https://gumroad.com) → sign up / log in
2. New Product → **Digital Product**
3. Upload `AI-Dev-Pack-2026.zip`
4. Fill in the listing:

---

### Gumroad Listing Copy

**Title:**
```
AI Dev Pack 2026 — Cursor Rules + Claude Prompts for Serious Developers
```

**Summary (shown in search):**
```
5 production-grade .cursorrules files (Next.js, Go, Python, React, Claude Code) + 40 battle-tested Claude prompts + AI dev cheatsheet.
```

**Description:**
```
Stop writing the same AI prompts from scratch. Stop watching Cursor hallucinate because it doesn't know your stack's conventions.

This pack includes everything I actually use daily:

**5 Cursor Rules Files**
Drop one into your project as `.cursorrules` and Cursor immediately understands your conventions, patterns, and anti-patterns.

- Next.js 15 + TypeScript + Tailwind + shadcn/ui
- Go + Gin/Chi + Clean Architecture
- Python + FastAPI + SQLAlchemy 2.0
- React 19 + TypeScript (Vite/SPA)
- Meta-rules for AI-assisted development

**40 Claude Prompts for Developers**
Real prompts that get real results — organized by task: code review, debugging, writing code, SQL, architecture, docs, and DevOps.

Not generic "write me a function" prompts. Prompts with the right context structure, constraints, and output format that actually produce usable code.

**AI Dev Cheatsheet**
Model selection guide, Cursor shortcuts, feature/debug workflows, prompt quality checklist, Git + AI flow. One markdown file, reference it daily.

---

Built for developers who:
- Use Cursor or Claude Code daily
- Work with Next.js, Go, Python, or React
- Want AI output that fits their actual codebase
- Are tired of rewriting the same prompts

**Single-user license.** Instant download.
```

**Price:** $5 (or "pay what you want" with minimum $1 for discoverability)

**Tags:** cursor, claude, AI, developer-tools, prompts, typescript, golang, python, nextjs, react

**Cover image idea:** Dark terminal screenshot showing a `.cursorrules` file with the pack name as overlay text

---

## Step 3: Promote (same day)

Do these IN ORDER — highest leverage first.

### Reddit Posts

**r/cursor** (most targeted):
```
Title: Made a Cursor rules pack for common stacks (Next.js, Go, Python, React) — free to look at

Hey r/cursor, spent a few hours writing tight .cursorrules for the stacks I use daily.

Sharing the structure in case it's useful for yours:

For Next.js/TypeScript I include: App Router conventions, Server vs Client component decision rules, data fetching patterns, error handling approach, what NOT to do (the "why did cursor do that" moments).

For Go: idiomatic patterns, clean architecture structure, error wrapping conventions, context usage, testing patterns.

Full pack with all 5 stacks + 40 Claude prompts + cheatsheet → [gumroad link] ($5, instant download)

Happy to share the Next.js one for free if you want — just ask.
```

**r/SideProject**:
```
Title: Built an AI dev productivity pack — Cursor rules + Claude prompts. First attempt at selling something.

Made this for myself, figured I'd try selling it.

What's in it:
- 5 .cursorrules files (Next.js, Go, Python, React, Claude Code meta-rules)
- 40 Claude prompts for dev tasks (review, debug, write, SQL, architecture, docs)
- AI dev cheatsheet (Cursor shortcuts, workflow, model selection guide)

Priced at $5 on Gumroad. Link in comments (subreddit rules).

Happy to answer questions or get roasted on the pricing.
```

### X/Twitter Thread
```
Tweet 1:
I wrote 5 production-grade .cursorrules files so you don't have to.

Next.js 15 / Go / Python FastAPI / React / Claude Code meta-rules.

Thread on what's in them and why 🧵

Tweet 2:
The Next.js one covers:
- Server vs Client component rules (the #1 mistake I see)
- Data fetching patterns (no fetching in layout.tsx)
- Error handling approach
- TypeScript patterns (zod + discriminated unions)
- What NOT to do

Tweet 3:
The Go one covers:
- Error handling (wrap with context, don't log AND return)
- Clean architecture structure
- Interface-first for testability
- Context usage (always first param, never in structs)
- Concurrency with errgroup

Tweet 4:
Also included:
→ 40 Claude prompts (organized: review / debug / write / SQL / architecture / docs / devops)
→ A cheatsheet (Cursor shortcuts, model selection, git+AI workflow)

Full pack → [gumroad link] ($5)

Or tell me which single rules file you want most and I'll share it.
```

### IndieHackers Post
```
Title: First attempt at selling a developer tool — AI Dev Pack (Cursor rules + prompts)

Context: I want to make my first $1 online. Started by building something I actually use.

The product: .cursorrules files and Claude prompts for common dev stacks. 5 rules files, 40 prompts, one cheatsheet. $5 on Gumroad.

What I'm trying: posting on Reddit and X, seeing if developer communities respond. No ads, no audience.

Will update this post with results. Let's see if this works.

[gumroad link]
```

---

## Step 4: Track Results

Update ATTEMPTS.md with:
- date/time of each post
- platform
- views/clicks (if visible)
- sales

---

## Stretch: Alternative Platforms

If Gumroad gets no traction in 7 days, also list on:
- **Polar.sh** — developer-native, GitHub-integrated, lower fees (4% + $0.40)
- **Lemon Squeezy** — better margins than Gumroad after first few sales
- **Payhip** — free plan, no monthly fee

---

## Timeline

| Day | Action |
|-----|--------|
| Today | Package, upload to Gumroad, post on r/cursor + r/SideProject |
| Day 2 | Post X thread, IndieHackers |
| Day 3-7 | Respond to comments, tweak description if no traction |
| Day 7 | Evaluate: list on Polar.sh if no Gumroad sales |
