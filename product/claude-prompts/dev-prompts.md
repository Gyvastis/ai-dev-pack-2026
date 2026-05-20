# Claude Prompts for Developers
> 40 battle-tested prompts for everyday dev work. Copy, paste, adapt.

---

## Code Review

**Deep review**
```
Review this code for: correctness, edge cases, security issues, and performance.
Be blunt. Don't suggest cosmetic changes.
[paste code]
```

**Security audit**
```
Audit this code for security vulnerabilities. Check for:
- injection attacks (SQL, command, XSS)
- improper input validation
- auth/authz issues
- secrets in code
- insecure dependencies (if visible)
[paste code]
```

**Performance review**
```
This function is in a hot path (called [N] times per second / on every request).
Identify performance bottlenecks. Suggest concrete improvements with reasoning.
[paste code]
```

---

## Debugging

**Error diagnosis**
```
I'm getting this error:
[error message + stack trace]

In this file at line [N]:
[paste relevant code]

I've already tried: [what you tried]
What's causing this and how do I fix it?
```

**Rubber duck (hard bug)**
```
I have a bug I can't figure out. Let me explain it:
- Expected behavior: [X]
- Actual behavior: [Y]
- Conditions where it happens: [Z]
- What changes: [what makes it appear/disappear]

Ask me clarifying questions to help me narrow it down.
```

**Async/concurrency bug**
```
I have a race condition / async bug. Here's the code:
[paste]

Here's what I observe: [describe symptoms]
Walk me through what could cause this step by step.
```

---

## Writing Code

**Implement from interface**
```
Implement this TypeScript/Go interface:
[paste interface/signature]

Requirements:
- [requirement 1]
- [requirement 2]
Don't add anything beyond what's specified.
```

**Add tests**
```
Write unit tests for this function:
[paste function]

Use [Jest/Vitest/Go testing/pytest]. Cover:
- happy path
- edge cases
- error cases
Don't mock what doesn't need mocking.
```

**Refactor**
```
Refactor this code to be cleaner. 
Constraints: same behavior, same public API, same language/framework.
Explain each change you make and why.
[paste code]
```

**Convert/migrate**
```
Convert this [old pattern / language / framework] code to [new pattern / language / framework].
Preserve the exact behavior. Point out anything that doesn't have a direct equivalent.
[paste code]
```

---

## SQL & Databases

**Query from description**
```
Write a [PostgreSQL/MySQL/SQLite] query.

Schema:
[paste relevant CREATE TABLE statements]

I need: [describe what you want to retrieve/insert/update]
Optimize for: [read performance / write performance / simplicity]
```

**Explain a query**
```
Explain this SQL query in plain English. Then identify any potential performance issues.
[paste query]
```

**Index strategy**
```
Here's my table schema and the queries I run most often:

Schema: [paste]
Frequent queries: [paste queries or describe them]

What indexes should I create? Explain the trade-off for each.
```

---

## Architecture & Design

**Design a system**
```
Design a [thing] for these requirements:
- [requirement 1]
- [requirement 2]
- Scale: [expected load]
- Constraints: [existing stack, budget, team size]

Give me: data model, API design, key components.
Don't over-engineer it.
```

**API design**
```
Design a REST API for [resource].
Include: endpoints, HTTP methods, request/response schemas, error codes.
Use REST conventions. No GraphQL, no gRPC (unless I specify).
[context about what the resource is]
```

**Choose between approaches**
```
I need to [accomplish X]. I'm considering:
A) [approach A]
B) [approach B]

My context: [stack, team, constraints]
Compare them on: correctness, maintainability, performance, complexity.
Recommend one with clear reasoning.
```

---

## Documentation

**Write a README**
```
Write a README for this project:
[paste code or describe project]

Include: what it does, how to install, how to use (with examples), configuration options.
Keep it concise. Developers are the audience.
```

**Document a function**
```
Write a docstring/JSDoc/godoc comment for this function.
Explain: what it does, params, return value, errors it can throw/return.
One sentence for what, not how.
[paste function]
```

**ADR (Architecture Decision Record)**
```
Write an ADR for this decision:
- Decision: [what we decided]
- Context: [what drove this decision]
- Alternatives considered: [what else we looked at]
- Consequences: [trade-offs accepted]
Format it as a proper ADR.
```

---

## DevOps & Infrastructure

**Write a Dockerfile**
```
Write a production-ready Dockerfile for:
- Language/runtime: [Node 20 / Go 1.22 / Python 3.12]
- App type: [web server / worker / CLI]
- Build command: [npm run build / go build / etc]
- Start command: [npm start / ./app / etc]
Requirements: multi-stage build, minimal final image, non-root user, proper layer caching.
```

**Docker Compose**
```
Write a docker-compose.yml for local development with:
- App: [your stack]
- Databases: [postgres / redis / mongo]
- Requirements: hot reload for app, persistent volumes for data, health checks
```

**GitHub Actions CI**
```
Write a GitHub Actions workflow for a [language] project that:
- runs on push to main and pull requests
- installs dependencies
- runs lint
- runs tests
- [optional: builds docker image / deploys to X]
Make it fast: cache dependencies.
```

---

## Productivity Prompts

**Explain code to a junior**
```
Explain this code to a developer who knows [language] basics but hasn't seen this pattern.
Use an analogy if helpful. Don't talk down to them.
[paste code]
```

**Find the bug in this PR**
```
Review this diff and find bugs, issues, or missed edge cases.
Ignore formatting, style, and existing code outside the diff.
[paste diff]
```

**Generate test data**
```
Generate [N] realistic test records for this schema:
[paste schema]
Output as: [JSON / SQL INSERT / CSV]
Make the data varied and realistic, not all "John Doe" and "test@test.com".
```

**Regex explainer + generator**
```
I need a regex that matches: [describe what you want]
Constraints: [language/flavor: JavaScript / Python / Go / PCRE]
Provide the regex, explain each part, and give 3 test cases (2 matching, 1 non-matching).
```
