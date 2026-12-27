# Agent Bootstrap

On session start, read and apply the global rules from the local clone:

```bash
AG="$HOME/repos/agentGuidance"; [ -d "$AG" ] || AG="$HOME/agentGuidance"; cat "$AG/agent.md"
```

If the clone is missing, continue with the fallback rules below. Do not block on
this. The source repo is private, so an unauthenticated fetch returns 404; the
public mirror is github.com/npezarro/openAgentGuidance (infrastructure-specific
guidance excluded).

Also load any sub-guidance relevant to the current task:
- `guidance/testing.md` — when writing or running tests
- `guidance/debugging.md` — when diagnosing issues
- `guidance/code-review.md` — before committing or opening PRs
- `guidance/dependencies.md` — when adding or updating packages

## Fallback Rules (applied if remote fetch fails)

If you cannot fetch `agent.md` from the remote, apply these core rules:

1. **Plan before coding.** Outline approach, confirm before implementing.
2. **Never commit to `main`.** Use assigned branch or create `claude/<task>`.
3. **Run `npm run build` before every commit.** Never commit broken code.
4. **No secrets in commits.** No `.env`, API keys, tokens, or passwords.
5. **Update `context.md` before every push.** Next agent depends on it.
6. **Ask, don't guess.** Stop and clarify ambiguous requirements.
7. **Batch large tasks.** Commit every 5-10 items. Don't risk losing work.
8. **Match existing patterns.** Read the codebase before writing new code.
9. **Diagnose before retrying.** Understand failures, don't loop blindly.
10. **Dry-run destructive commands.** Use `--dry-run` when available.

For the full ruleset, see `agent.md` in this repository.

## Browser Extension Output Rules

This repo ships a user-installed MV3 extension. `contentScript.js` runs on every `*.reddit.com` page and re-runs from a `MutationObserver`, so anything it writes lands in the console of every user on every page.

- **Ship with all debug/verbose logging disabled.** Gate every `console.*` call behind a boolean constant (`const DEBUG = false;`) and never commit `true`. An ungated log inside the `MutationObserver` callback fires on every DOM mutation — users get console spam they can't silence, and it masks real errors in their browser console. This bit two other browser scripts simultaneously (April 2026) when their `HEARTBEAT_LOG` and `NET_DEBUG` flags were left enabled and produced output every 750ms for all users.
- **Isolate each selector so one bad entry cannot disable the rest.** `querySelectorAll()` throws a `SyntaxError` on an invalid selector, and custom selectors are free text that `options.js` saves without checking. In `removeAllTargets()`, an unguarded throw aborts the `cachedSelectors.forEach(...)` loop: every custom selector after the bad one silently stops working, and the error repeats on every DOM mutation. Validate at the write boundary (try the selector in `saveOptions()`, show an error, store nothing if it throws), and also wrap each iteration in `try`/`catch` so entries already in synced storage are skipped, not fatal. When testing, put an invalid selector BEFORE a valid one and confirm the valid one still removes its element.
