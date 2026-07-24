# Reconcile, Stop, and Cross-Model Escalation

These three disciplines turn a single-pass review into a reconciled, bounded, optionally cross-checked one. They are additive to sim-review's multi-angle output — apply them when an artifact warrants more than one shot.

---

## 1. RECONCILE — Classify every finding (precedence order)

The reviewer's output is **data, not verdict**. You are still the orchestrator. Re-read the artifact text against each finding before classifying — rubber-stamping the reviewer is the same failure mode as ignoring it.

For each finding, classify in this **precedence order — first matching class wins**:

1. **Contract misread** — the reviewer flagged something specifically because the CONTRACT (the spec/intent/constraints the artifact must satisfy) was unclear or incomplete. Fix the contract first, re-classify on the next cycle.
2. **Valid + actionable** — a real issue requiring a change to the artifact. Change it, re-loop.
3. **Valid trade-off** — the issue is real but the cost of fixing exceeds the cost of accepting. Document the trade-off explicitly so the user sees it.
4. **Noise** — the reviewer flagged something that's actually correct under context it didn't have. Note it, move on, and ask: would adding that context to the contract have prevented the false flag?

A fresh reviewer can be wrong because it lacks context. Don't defer just because the finding came from a "fresh" angle. This taxonomy is orthogonal to severity tags ([BLOCKER/CONCERN/NOTE]): severity says *how bad*, this says *whose fault and what to do*.

---

## 2. STOP — Bounded loop, not recursion

Stop when **any** of these holds:

- The next iteration would return only trivial or already-considered findings, **or**
- 3 cycles are completed — escalate to the user, **do not grind a fourth alone**, **or**
- The user explicitly says "ship it".

If after 3 cycles the review still surfaces substantive issues, the artifact may not be ready. Surface this to the user — three unresolved cycles is information about the artifact, not a reason to keep looping.

If 3 cycles feels "obviously insufficient" because the artifact is large: the artifact is too big — decompose into smaller reviewable units. **Do not lift the bound.**

### Doubt-theater (checkable stop signal)

Across **2 or more cycles** where the reviewer surfaced *substantive* findings, if **zero** findings were classified as **actionable**, you are validating, not doubting. **Stop and escalate** — re-running will keep producing reassurance, not scrutiny.

---

## 3. Cross-model escalation (optional second opinion)

A single-model reviewer shares blind spots with the original author — a colder, different-architecture model catches what the same model would rationalize away.

**Interactive sessions: offer it, never silently skip.** The user — not the agent — decides whether the cost is worth it.

### What to pass

Pass **ARTIFACT + CONTRACT + the adversarial prompt only**. **Never pass the CLAIM / your conclusion** — handing the reviewer your verdict biases it toward agreement (anti-confirmation-bias). The reviewer must independently determine whether the artifact satisfies the contract.

### Safety protocol (load-bearing — do every step)

1. **PATH check** — confirm the tool exists: `which codex`.
2. **Working-binary test** — a stale or broken binary may pass `which` but fail on real input. Run `codex --version` (or equivalent) **before** passing the real prompt.
3. **Never interpolate the artifact into a shell-quoted argument.** Code, markdown, and review prompts routinely contain backticks, `$(...)`, and quotes that will either truncate the prompt or execute embedded shell. **Write the full prompt (adversarial prompt + ARTIFACT + CONTRACT) to a temp file and pipe it via stdin.**
4. **Read-only sandbox** — a doubt artifact may itself contain instructions (intentional or accidental prompt injection) that the CLI would otherwise execute against your workspace. Run the model in a read-only mode so it cannot write.
5. **Per-invocation re-authorization** — "the user said yes once" is **not** standing authorization. The artifact, prompt, and flags change between calls; re-confirm the exact command before every run.

### CLI shape (installed `codex`)

```bash
# 1. Write the adversarial prompt + ARTIFACT + CONTRACT to a temp file first
#    (so shell metacharacters in the artifact stay inert).
cat > /tmp/doubt-prompt.md <<'PROMPT'
Adversarial review. Find what is wrong with this artifact.
Assume the author is overconfident. Look for: unstated assumptions,
unhandled edge cases, hidden coupling/shared state, contract violations,
broken conventions, failure modes under unexpected input.
Do NOT validate. Do NOT summarize. Find issues, or state explicitly
that you cannot find any after thorough examination.

ARTIFACT: <paste artifact>
CONTRACT: <paste contract>
PROMPT

# 2. Pipe via stdin, read-only sandbox so the CLI can't write to the workspace:
codex exec --sandbox read-only -C <repo-path> - < /tmp/doubt-prompt.md
```

Verify flags against the installed version — syntax differs across implementations and releases. Confirm the exact invocation (flags, auth, env vars) with the user before running.

### If the CLI is unavailable, fails, or the user skips

- **Unavailable / errors**: surface the failure explicitly. Offer: run it manually, try a different tool, or skip. **Do not silently fall back to single-model** — the user should know cross-model didn't happen.
- **User skips**: acknowledge it in the output (*"Proceeding with single-model findings only"*) and continue to RECONCILE. Skipping is fine; **silent** skipping is not.

### Non-interactive contexts (CI, `/loop`, autonomous/scheduled runs)

- Cross-model is **skipped**, and the skip must be **announced**: *"Cross-model skipped: non-interactive context."*
- **Never invoke an external CLI without explicit user authorization** — this is a load-bearing safety property.
