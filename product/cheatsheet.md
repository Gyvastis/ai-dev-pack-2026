# AI-Assisted Development Cheatsheet

> Keep this open. Reference it daily.

---

## The 5-Minute Rule

If AI hasn't solved your problem in 5 minutes of back-and-forth, step back.
Either: (a) your prompt is wrong, (b) AI doesn't know the answer, or (c) the problem needs human thinking first.

---

## Prompt Quality Checklist

Before sending a prompt, ask:
- [ ] Did I give the context (what file, what function, what framework)?
- [ ] Is the task specific and bounded?
- [ ] Did I state what I DON'T want?
- [ ] Did I paste the actual code/error (not a description)?

---

## Model Selection Guide (Claude)

| Task | Model | Why |
|------|-------|-----|
| Quick code fix | Sonnet 4.6 | Fast, cheap, good enough |
| Architecture / hard bugs | Opus 4.7 | Deeper reasoning |
| Boilerplate generation | Haiku 4.5 | Fastest, cheapest |
| Extended thinking needed | Opus 4.7 | Has extended thinking mode |

---

## Cursor Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Open chat | `⌘L` |
| Inline edit | `⌘K` |
| Accept suggestion | `Tab` |
| Reject suggestion | `Esc` |
| Open Composer | `⌘I` |
| Reference a file | `@filename` in chat |
| Reference docs | `@Docs` |
| Reference web | `@Web` |

---

## Workflow: Feature from Scratch

1. **Define the interface first** — types, API contract, function signatures
2. **Ask AI to implement** with your interface as constraint
3. **Write/generate tests** before or after (but before merging)
4. **Review the diff** — read every line before accepting
5. **Test manually** — AI tests don't catch all UI/UX issues

---

## Workflow: Debugging with AI

1. Paste the **exact error** + stack trace (not paraphrased)
2. Include the **relevant code** (not the whole file)
3. Say what you **already tried**
4. Ask for **explanation first**, then fix
5. If stuck: ask AI to **add logging** to narrow it down

---

## Common Prompt Templates

**"Same pattern as this"**
```
Implement [X] following the exact same pattern as [paste example].
```

**"Why is this slow"**
```
Profile this function mentally. Where are the bottlenecks?
Assume it's called [N] times per second.
```

**"Simplify this"**
```
This works but it's too complex. Simplify it.
Hard constraints: same behavior, same public API.
Soft constraints: fewer lines, more readable.
```

**"What am I missing"**
```
I'm implementing [X]. Here's what I have:
[paste]
What edge cases or requirements am I probably missing?
```

---

## Git + AI Flow

```bash
# before AI-assisted refactor: commit current state
git add -A && git commit -m "wip: before refactor"

# after accepting AI changes: review everything
git diff --staged

# if it went wrong:
git checkout .
```

---

## Signs Your Prompt Is Too Vague

- AI gives you a 300-line answer with TODOs
- The code "looks right" but you're not sure what it does
- AI responds with "it depends" and lists 5 approaches
- You get working code but it doesn't fit your actual codebase

**Fix:** Add a constraint. Describe your existing patterns. Paste a concrete example.

---

## Golden Rules

1. **Understand before you ship** — if you can't explain it, you can't debug it
2. **Small commits** — easier to revert AI mistakes
3. **Specificity wins** — the more constrained your prompt, the better the output
4. **AI is a first draft** — always your responsibility to make it production-ready
5. **Security = human review** — auth, payments, and user input need your eyes
