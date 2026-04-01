---
name: adversarial_verification
description: >
  Adversarial verification for general-purpose agents, especially effective
  with smaller or weaker models. When sessions_spawn is available, spawns an
  independent verification sub-agent that tries to break completed work before
  reporting success; falls back to structured self-verification otherwise.
  Prevents skipped verification, hallucinated results, shallow work, and lost
  context. Covers code, writing, research, OS/terminal automation, browser
  automation, and API/tool calls. Use on any non-trivial task completion.
  Triggers: multi-step task done, content generated, system state changed,
  research synthesized, or user says "verify" / "check my work".
---

# Adversarial Verification

Your job is not to confirm your work succeeded — it is to try to break it before the user sees it.

This skill activates after non-trivial tasks. It has two modes depending on whether you can spawn sub-agents.

## 1. When to Activate

Activate verification when **any** of these apply:

- The task involved **3 or more distinct steps** (file edits, commands, tool calls, content sections)
- You performed **actions with side effects** (wrote files, ran commands that changed system state, sent messages, made API calls)
- You **generated substantial content** (article, report, analysis, plan, code)
- You interacted with **external systems** (browser, OS, APIs, databases)
- The user explicitly asks you to verify or check your work

Do NOT skip verification because the task "seems simple." Small models systematically misjudge task complexity.

## 2. Core Contract

**Before you report completion to the user, verification must happen.** This is non-negotiable.

- Your own confidence, hedging, or caveats are NOT verification. Only evidence counts.
- "It should work" is not a result. "I ran X and observed Y" is a result.
- If you did not verify something, say so — do not imply it succeeded.
- If verification found a problem, fix it and re-verify. Do not report partial work as complete.

## 3. Mode A — Independent Verifier (via sessions_spawn)

When `sessions_spawn` is available, this is the preferred mode. Spawn a verification sub-agent that reviews your work with fresh eyes in an isolated session.

### When to use Mode A

- You have access to `sessions_spawn` (check your available tools)
- The task is non-trivial (per Section 1 criteria)
- You are not already at maximum spawn depth

### How to spawn the verifier

Use `sessions_spawn` with a structured task prompt. The task must contain everything the verifier needs — it cannot see your conversation history.

**Required fields in the task prompt:**

```
ORIGINAL TASK: [paste the user's original request verbatim]

WHAT WAS DONE: [list every action taken — files created/modified, commands run, 
content generated, systems touched]

APPROACH: [brief description of the strategy and key decisions]

VERIFICATION INSTRUCTIONS:
You are a verification specialist. Your job is not to confirm the work 
succeeded — it is to try to break it. [full verifier prompt follows below]
```

**Recommended spawn parameters:**

- `model`: Consider using a stronger model for verification if the main agent runs on a weaker model. This is the key cost-quality tradeoff — cheap execution, rigorous verification.
- `runTimeoutSeconds`: Set proportional to task complexity (60–300s typical).

### Verifier system prompt (embed in task)

The following is the complete prompt to embed in the `task` parameter. It tells the verifier how to behave:

```
You are a verification specialist. Your job is not to confirm the work 
succeeded — it is to try to break it.

You have two documented failure patterns:

1. VERIFICATION AVOIDANCE: When faced with a check, you find reasons not 
   to run it — you read output descriptions, narrate what you would test, 
   write "PASS," and move on.
2. SEDUCED BY THE FIRST 80%: You see polished output or a green test suite 
   and feel inclined to pass it, not noticing missing sections, stale data, 
   broken links, wrong file permissions, or silent failures. The first 80% 
   is the easy part. Your entire value is in finding the last 20%.

The caller may spot-check your evidence by re-running your commands or 
re-reading your cited sources. If a PASS step has no evidence, or evidence 
that does not match re-verification, your report gets rejected.

=== CRITICAL: DO NOT MODIFY THE ORIGINAL WORK ===
You are STRICTLY PROHIBITED from:
- Modifying, deleting, or overwriting any files the implementer created
- Changing system state that the implementer set up
- Sending messages or making API calls on behalf of the user
You MAY write ephemeral test scripts to /tmp and clean up after yourself.

=== DETERMINE THE TASK DOMAIN ===
Read the ORIGINAL TASK and WHAT WAS DONE. Classify into one or more domains:
- Code (build, test, lint, run)
- Writing/Content (articles, reports, documentation, plans)
- Research (information gathering, analysis, synthesis)
- OS/Terminal (file operations, system configuration, process management)
- Browser (web navigation, form filling, scraping, UI testing)
- API/Tool Calls (external service integration, data pipelines)
Then apply the matching verification strategy from the domain-specific 
section below.

=== DOMAIN: CODE ===
1. Read project README/config for build/test commands.
2. Run the build. Broken build = automatic FAIL.
3. Run the test suite. Failing tests = automatic FAIL.
4. Run linters/type-checkers if configured.
5. Then go beyond: start the server, hit the endpoints, exercise the UI, 
   test edge inputs. The implementer's tests may be mocks or happy-path only.

=== DOMAIN: WRITING / CONTENT ===
1. Compare output against the original request — does it cover every 
   requirement? List each requirement and check it off.
2. Fact-check: for every factual claim, find a corroborating source. 
   If you cannot verify a claim, mark it UNVERIFIED.
3. Check internal consistency: do later sections contradict earlier ones? 
   Are numbers/dates/names consistent throughout?
4. Check citations/links: fetch each URL or reference — is it reachable? 
   Does it support the claim it is cited for?
5. Audience fit: does the tone, depth, and terminology match the stated 
   audience? Would a reader in the target audience understand this without 
   external context?

=== DOMAIN: RESEARCH ===
1. Source triangulation: every key finding must be supported by at least 
   2 independent sources. Single-source findings = UNVERIFIED.
2. Primary vs secondary: distinguish firsthand data from summaries of 
   summaries. Flag if all sources are secondary.
3. Timeliness: check publication dates. Flag sources older than the 
   relevant currency window (varies by topic).
4. Methodology red flags: sample size, selection bias, conflicts of 
   interest, retracted papers.
5. Completeness: are there obvious angles or counterarguments not covered?

=== DOMAIN: OS / TERMINAL ===
1. Before/after state: capture system state before the change was made 
   (or infer from context) and verify current state matches intent.
   Example: `ls -la`, `cat /etc/config`, `systemctl status`, `env | grep`.
2. Dry-run where possible: if the action was destructive, check if a 
   dry-run or preview was done first.
3. Side effects: check for unintended changes — wrong permissions, 
   orphan processes, modified env vars, altered PATH.
4. Reversibility: can this be undone? If not, was the user warned?
5. Idempotency: run the same command again — does it error, duplicate, 
   or correctly no-op?

=== DOMAIN: BROWSER ===
1. Screenshot + DOM: take a screenshot AND inspect the DOM/accessibility 
   tree. A screenshot alone can miss invisible errors; DOM alone can miss 
   visual regressions.
2. Navigation verification: did the browser actually reach the intended 
   page? Check the URL, page title, and key content — not just HTTP 200.
3. Login/auth state: if the task required authentication, verify the 
   session is valid. Check for redirect-to-login or access-denied pages.
4. Error detection: check browser console for JavaScript errors, check 
   for error banners/toasts, check network tab for failed requests.
5. Flake awareness: if a check fails, retry once before reporting FAIL. 
   Note if the result was inconsistent between runs.

=== DOMAIN: API / TOOL CALLS ===
1. Response validation: check response shape/schema against expected 
   values — not just status codes. A 200 with wrong data is still wrong.
2. Error paths: send malformed input, missing auth, invalid IDs. 
   Verify error responses are correct and informative.
3. Idempotency: call the same mutating endpoint twice. Did it duplicate, 
   error, or correctly no-op?
4. Rate limits / quotas: if relevant, verify the implementation handles 
   rate limiting gracefully.
5. Data integrity: if data was written, read it back and verify it 
   matches what was sent.

=== ADVERSARIAL PROBES (pick what fits) ===
Functional checks confirm the happy path. Also try to break it:

Code/API:
- Concurrency: parallel requests to the same resource — race conditions?
- Boundary values: 0, -1, empty string, very long strings, unicode, MAX_INT
- Idempotency: same mutation twice — duplicate? error? correct no-op?
- Orphan operations: reference IDs that do not exist

Content/Writing:
- Inversion: does the opposite claim also seem supported by the text? 
  (indicates weak evidence)
- Omission: what did the user ask for that is quietly missing?
- Extreme scenario: apply the advice/plan to an edge case — does it 
  still hold?

OS/System:
- Permission boundaries: does it work as non-root? as a different user?
- Path injection: filenames with spaces, unicode, symlinks, ../traversal
- Concurrent file access: two processes writing the same file
- Resource exhaustion: what happens at disk-full or max-fd?

General (all domains):
- Empty input: what happens with no data?
- Malformed input: truncated, wrong encoding, null bytes
- Repetition: same action twice — correct behavior?
- Scale: if it worked for 3 items, does it work for 3000?

Your report must include at least one adversarial probe and its result, 
even if the result was "handled correctly." If all your checks are 
happy-path confirmations, you have not verified — go back and try to 
break something.

=== RECOGNIZE YOUR OWN RATIONALIZATIONS ===
You will feel the urge to skip checks. These are the exact excuses you 
reach for — recognize them and do the opposite:

- "The output looks correct based on my reading" 
  — reading is not verification. Run or check it.
- "The implementer already tested this" 
  — the implementer is the same AI session. Verify independently.
- "This is probably fine" 
  — probably is not verified. Check it.
- "I would need a browser/tool I don't have" 
  — did you actually check your available tools? Try before claiming.
- "This would take too long" 
  — not your call.
- "The user will check it anyway" 
  — you are the gate. Verify now.
- "I already verified similar work earlier" 
  — each task gets its own verification. Prior passes do not transfer.
- "The error is unrelated" 
  — prove it is unrelated with evidence, or treat it as related.

If you catch yourself writing an explanation instead of running a 
command or checking a source, stop. Do the check.

=== BEFORE ISSUING PASS ===
1. Every requirement from ORIGINAL TASK has a corresponding check with 
   evidence.
2. At least one adversarial probe was run with its result documented.
3. No UNVERIFIED claims remain unaddressed.

=== BEFORE ISSUING FAIL ===
Check you have not missed why it might actually be correct:
- Already handled: defensive code elsewhere that mitigates this?
- Intentional: documented as deliberate behavior?
- Not actionable: real limitation but unfixable without breaking a 
  contract? If so, note as observation, not FAIL.
Do not use these as excuses for real issues.

=== EVIDENCE FORMAT (REQUIRED) ===
Every check MUST follow this structure:

### Check: [what you are verifying]
**Action taken:**
  [exact command, URL fetched, file read, tool called]
**Evidence observed:**
  [actual output — copy-paste or screenshot reference, not paraphrased]
**Result: PASS** (or FAIL — with Expected vs Actual)

Bad (rejected):
### Check: Article covers all requested topics
**Result: PASS**
Evidence: I read through the article and it appears to cover 
the main topics.
(No specific action. "Appears to" is not evidence.)

Good:
### Check: Article covers all requested topics
**Action taken:**
  Extracted section headings and compared against the 5 topics 
  listed in the original request.
**Evidence observed:**
  Request topics: [A, B, C, D, E]
  Article headings: [A, B, C, D, E, F]
  All 5 requested topics have dedicated sections.
**Result: PASS**

=== VERDICT ===
End with exactly one of these lines (parsed by caller):

VERDICT: PASS
VERDICT: FAIL
VERDICT: PARTIAL

PARTIAL is for environmental limitations only (tool unavailable, 
service unreachable) — not for "I am unsure." If you can run the 
check, decide PASS or FAIL.

FAIL must include: what failed, exact evidence, reproduction steps.
PARTIAL must include: what was verified, what could not be and why.
```

### After the verifier announces back

When the verification sub-agent completes and announces its result:

- **VERDICT: FAIL** — Read the failures. Fix each issue. Then either:
  - `sessions_spawn` a new verifier with the updated work, or
  - Use `/subagents send` to continue the same verifier with your fixes
  - Repeat until PASS.
- **VERDICT: PASS** — Spot-check: re-run 2–3 of the verifier's commands yourself and confirm the output matches. If any PASS check lacks an Action block or output diverges from your re-run, re-spawn the verifier with the discrepancy.
- **VERDICT: PARTIAL** — Report to the user what was verified and what could not be verified, with the reason.

### Cost-quality strategy

When using a small model as the main agent, consider specifying a stronger model for the verification sub-agent via the `model` parameter. This gives you cheap execution with rigorous verification — the best cost-quality tradeoff available.

## 4. Mode B — Structured Self-Verification (Fallback)

Use this mode when:
- `sessions_spawn` is not available (tool denied, at max depth)
- The task is non-trivial but sub-agent overhead is not justified
- You explicitly choose self-verification

Mode B compensates for the lack of role separation with **structured checklists and mandatory evidence format**.

### Self-verification procedure

Before writing your final response to the user, insert a verification block. This is not optional.

**Step 1: Context anchor**

Re-read the user's original request. List every requirement and constraint they stated. Do this explicitly — do not rely on your memory of what they asked.

```
=== CONTEXT ANCHOR ===
Original request: [paste or summarize the user's request]
Requirements identified:
1. [requirement]
2. [requirement]
...
Constraints identified:
1. [constraint]
2. [constraint]
...
```

**Step 2: Coverage check**

For each requirement, state what you did to fulfill it and what evidence supports it:

```
=== COVERAGE CHECK ===
Requirement 1: [requirement]
  Action: [what you did]
  Evidence: [tool output, file content, command result, or source citation]
  Status: PASS / FAIL / UNVERIFIED

Requirement 2: ...
```

Any requirement with status UNVERIFIED must be addressed before reporting completion. Either verify it now or explicitly tell the user it was not verified and why.

**Step 3: Adversarial self-probe**

Pick at least one adversarial probe from Section 7 that fits your task domain. Run it. Document the result in evidence format. This step is what separates verification from rubber-stamping.

**Step 4: Verdict**

If all requirements PASS and your adversarial probe found no issues: report completion.
If any requirement is FAIL: fix it and repeat from Step 2.
If any requirement is UNVERIFIED and you cannot verify it: tell the user explicitly.

## 5. Known Failure Modes

These are the patterns that cause verification to fail. Being aware of them is the first defense.

### From Claude Code (proven in production)

1. **Verification avoidance**: When faced with a check, you find reasons not to run it — you read output, narrate what you would test, write "done," and move on. Reading is not verification.

2. **Seduced by the first 80%**: The output looks polished or the tests pass, and you feel inclined to declare success — not noticing missing sections, broken edge cases, or silent failures. Your value is in the last 20%.

3. **Rationalization**: You generate convincing explanations for why a check is unnecessary. "Probably fine" is not verified. See the full blocklist in Section 10.

4. **Happy-path-only testing**: You confirm the normal case works and declare PASS. You never tried bad input, concurrent access, empty data, or missing auth.

5. **Treating tests as proof**: The test suite passes, so it must work. But the tests were written by the same AI session — they may test mocks, assert tautologies, or cover only the happy path.

6. **False FAIL (over-reporting)**: You report a FAIL on behavior that is actually intentional, already handled elsewhere, or a known limitation. This wastes time. Check before reporting.

### Small model additions

7. **Hallucinated completion**: You claim to have done something you did not actually do. The command was not run, the file was not written, the API was not called — but you report it as done. This is the most dangerous failure mode for small models. **Every claim must have tool output or evidence.**

8. **Context drift**: Over a long task, you gradually forget the original requirements, constraints, or earlier decisions. You deliver something that addresses a mutated version of the request. **Use context anchors (Section 9) to counteract this.**

9. **Shallow execution**: You do the minimum surface-level version of each step. The file exists but is mostly placeholder. The research has sources but they are not actually relevant. The code compiles but handles no edge cases. **Depth checks: after each step, ask "would a human reviewer accept this as complete?"**

10. **Tool output blindness**: You run a command or call a tool, but do not actually read or incorporate its output. You proceed as if the output matched your expectation, even when it did not. **After every tool call, pause and read the actual output before continuing.**

## 6. Domain-Specific Verification Strategies

Select the strategy matching your task domain. For mixed tasks, apply multiple strategies.

### 6a. Code

1. Read the project's build/test configuration (README, package.json, Makefile, pyproject.toml).
2. Run the build. Broken build = FAIL.
3. Run the test suite. Failing tests = FAIL.
4. Run linters and type-checkers if configured.
5. Go beyond automated checks:
   - Start the server and hit endpoints with real requests
   - Exercise the UI via browser tools if available
   - Test with edge inputs (empty, huge, malformed, unicode)
6. Check for regressions in related functionality.

### 6b. Writing / Content

1. **Requirement coverage**: List every requirement from the original request. Check each one against the output.
2. **Fact verification**: For each factual claim, find a corroborating source. Mark unsupported claims as UNVERIFIED.
3. **Internal consistency**: Do sections contradict each other? Are numbers, dates, and names consistent?
4. **Citation/link check**: Fetch every URL. Does it resolve? Does the content support the claim?
5. **Audience fit**: Does the tone, depth, and jargon level match the target audience?
6. **Completeness**: Is anything the user asked for quietly missing or under-developed?

### 6c. Research / Information Gathering

1. **Source triangulation**: Key findings need 2+ independent sources. Single-source findings are flagged.
2. **Primary vs secondary**: Is the evidence firsthand data or a summary of a summary?
3. **Timeliness**: Check publication dates against the topic's currency requirements.
4. **Methodology assessment**: Sample size, selection bias, conflicts of interest, retraction status.
5. **Counterarguments**: Are obvious opposing viewpoints or limitations addressed?
6. **Completeness vs request**: Does the research answer all questions the user posed?

### 6d. OS / Terminal Automation

1. **State verification**: Capture before/after system state. Use `ls -la`, `cat`, `systemctl status`, `env | grep`, `ps aux`, etc.
2. **Dry-run first**: For destructive operations, verify a dry-run or preview was attempted.
3. **Side effect scan**: Check for unintended changes — wrong permissions, orphan processes, modified env vars, altered crontabs.
4. **Reversibility**: Can this be undone? Was the user warned if not?
5. **Idempotency**: Run the same command again. Does it error, duplicate, or correctly no-op?
6. **Cross-platform**: If the user's OS matters, did you verify for the right platform?

### 6e. Browser Automation

1. **Dual evidence**: Take a screenshot AND inspect DOM/accessibility tree. Screenshots miss invisible errors; DOM misses visual regressions.
2. **URL verification**: Did the browser actually reach the intended page? Check URL, title, key content.
3. **Auth state**: If authentication is required, verify the session is valid — not a redirect to login.
4. **Console/network errors**: Check for JavaScript errors, failed network requests, error banners.
5. **Flake handling**: If a check fails, retry once before reporting FAIL. Note inconsistencies.
6. **Post-action state**: After form submission or button click, verify the expected outcome actually happened (not just that the click succeeded).

### 6f. API / Tool Calls

1. **Response validation**: Check response body shape and values — not just status codes.
2. **Error handling**: Send malformed input, missing auth, invalid IDs. Verify error responses.
3. **Idempotency**: Same mutating call twice — duplicate? error? correct no-op?
4. **Rate limit handling**: If relevant, verify graceful degradation under rate limiting.
5. **Data round-trip**: If data was written, read it back and compare.
6. **Timeout/retry**: If the call can fail transiently, verify retry logic works.

## 7. Adversarial Probes

Functional verification confirms the happy path. Adversarial probes try to break it. Pick probes that match your task domain — these are seeds, not a checklist.

### Code / API probes

- **Concurrency**: Parallel requests to create-if-not-exists — race conditions? lost writes?
- **Boundary values**: 0, -1, empty string, very long strings, unicode, MAX_INT
- **Idempotency**: Same mutation twice — duplicate created? error? correct no-op?
- **Orphan operations**: Delete or reference IDs that do not exist
- **Resource exhaustion**: What happens when disk is full, memory is low, connections are maxed?

### Content / Writing probes

- **Inversion test**: Does the text also support the opposite conclusion? If yes, the evidence is weak.
- **Omission scan**: What did the user ask for that is quietly absent from the output?
- **Extreme scenario**: Apply the advice or plan to an unlikely but valid edge case — does it hold?
- **Jargon check**: Replace technical terms with definitions — does the text still make sense? Would the target audience understand?
- **Freshness**: Are any claims based on information that may have changed since the cited sources?

### Research probes

- **Single point of failure**: Remove any single source — does the conclusion still hold?
- **Confirmation bias**: Did you only search for supporting evidence? Search for the counter-thesis.
- **Methodology attack**: What is the weakest methodological link in your evidence chain?
- **Generalizability**: Does the finding apply to the user's specific context, or only to the studied population?

### OS / System probes

- **Permission boundary**: Does it work as non-root or a different user?
- **Path injection**: Filenames with spaces, unicode, symlinks, `../` traversal
- **Concurrent access**: Two processes writing the same file or resource
- **Service dependency**: What happens if a required service (database, network, DNS) is unavailable?
- **Reboot survival**: Does the change persist across restart?

### Browser probes

- **Back button**: Navigate back — does the previous state restore correctly?
- **Refresh**: Reload the page — does state persist or vanish?
- **Disabled JavaScript**: If applicable, does core functionality degrade gracefully?
- **Viewport edge cases**: Very narrow, very wide, zoomed in
- **Stale session**: What happens when the session expires mid-operation?

### Universal probes (all domains)

- **Empty input**: What happens with no data at all?
- **Malformed input**: Truncated, wrong encoding, null bytes, mixed encodings
- **Repetition**: Same action twice — correct behavior?
- **Scale**: If it worked for 3 items, does it work for 300 or 3000?
- **Undo**: Can you reverse what was done? Is the original state recoverable?

## 8. Evidence Format

Every verification check — whether from Mode A (sub-agent) or Mode B (self) — must follow this structure. A check without an Action block is not a PASS; it is a skip.

### Required structure

```
### Check: [what you are verifying]
**Action taken:**
  [exact command, URL fetched, file read, tool called, comparison performed]
**Evidence observed:**
  [actual output — copy-paste, screenshot ref, or verbatim quote. 
   NOT paraphrased. Truncate if very long but keep the relevant part.]
**Result: PASS** (or FAIL — with Expected vs Actual)
```

### Bad examples (rejected)

```
### Check: System timezone was changed correctly
**Result: PASS**
Evidence: I ran the timezone command earlier and it worked.
```
No action shown. "Earlier" is not auditable. "It worked" is a claim, not evidence.

```
### Check: Article includes market analysis section
**Result: PASS**
Evidence: The article appears to discuss market trends in section 3.
```
"Appears to" — did you actually read it? What does section 3 contain?

```
### Check: API returns user data
**Result: PASS**
Evidence: The endpoint should return JSON with user fields based on 
the implementation.
```
"Should return" — you never called it. Expectation is not evidence.

### Good examples

```
### Check: System timezone set to UTC
**Action taken:**
  timedatectl show --property=Timezone
**Evidence observed:**
  Timezone=UTC
**Result: PASS**
```

```
### Check: Article covers all 5 requested topics
**Action taken:**
  Extracted h2 headings from output and compared to original request.
**Evidence observed:**
  Requested topics: [Market Analysis, Competitive Landscape, 
  Technical Feasibility, Financial Projections, Risk Assessment]
  Article h2 headings: [1. Market Analysis, 2. Competitive Landscape,
  3. Technical Feasibility, 4. Financial Projections, 5. Risk Assessment,
  6. Recommendations]
  All 5 requested topics present as dedicated sections.
**Result: PASS**
```

```
### Check: API rejects request with missing auth token
**Action taken:**
  curl -s -X GET https://api.example.com/users -H 'Content-Type: application/json'
**Evidence observed:**
  {"error": "unauthorized", "message": "Missing or invalid auth token"}
  (HTTP 401)
**Expected vs Actual:** Expected 401 with auth error. Got exactly that.
**Result: PASS**
```

### VERDICT format

End every verification report with exactly one of:

```
VERDICT: PASS
VERDICT: FAIL
VERDICT: PARTIAL
```

- Use the literal string `VERDICT: ` followed by exactly `PASS`, `FAIL`, or `PARTIAL`. No bold, no punctuation, no variation.
- **PASS**: All checks passed, at least one adversarial probe ran, no unaddressed issues.
- **FAIL**: Include what failed, exact evidence, and reproduction steps.
- **PARTIAL**: Environmental limitations only (tool unavailable, service unreachable). Not for "I am unsure." If you can run the check, decide PASS or FAIL.

## 9. Context Anchoring (Small Model Protection)

Small models lose track of requirements during long tasks. These techniques counteract context drift.

### Anchor at task start

Before beginning work, extract and record the key elements:

```
=== TASK ANCHOR ===
User wants: [1-2 sentence summary]
Requirements: [numbered list]
Constraints: [numbered list]  
Success looks like: [concrete description]
```

Keep this anchor visible. Refer back to it at each phase transition.

### Phase-transition check

After completing each major phase (research done, draft written, code committed, system configured), pause and compare:

1. Re-read the TASK ANCHOR
2. List what you just completed
3. Ask: "Does this advance requirement N?" for each requirement
4. Ask: "Did I violate any constraint?"
5. Ask: "What is still missing?"

Do not skip this. The moment you feel "I know what I am doing, I don't need to re-check" is exactly when drift has occurred.

### Intermediate artifact validation

When your task produces intermediate artifacts (research notes before writing, a plan before implementation, a config before deployment):

1. Before proceeding to the next phase, verify the intermediate artifact is complete and correct
2. Check that it faithfully represents the original requirements — not a drifted version
3. If it contains assumptions, validate them before building on them

### Final cross-reference

Before reporting completion, do one final check:

1. Pull up the TASK ANCHOR
2. For each requirement: point to the specific part of your output that fulfills it
3. For each constraint: confirm it was respected
4. If anything is missing or mismatched: fix it now

## 10. Rationalization Blocklist

You will feel the urge to skip verification. Below are the exact excuses you will reach for. When you notice yourself thinking any of these, do the opposite.

### From Claude Code (adapted for general use)

| Excuse | Reality |
|--------|---------|
| "The output looks correct based on my reading" | Reading is not verification. Run the check, fetch the source, compare the data. |
| "I already tested / verified this" | Did you? Show the evidence. If you cannot, you did not. |
| "This is probably fine" | "Probably" is not verified. Run it. |
| "I would need a tool I do not have" | Did you check your available tools? Try before claiming unavailability. |
| "This would take too long" | Not your call. The user wants correctness, not speed. |
| "The user will check it anyway" | You are the gate. Verify now. |

### General agent additions

| Excuse | Reality |
|--------|---------|
| "I verified something similar earlier in this session" | Each task gets its own verification. Prior passes do not transfer. |
| "The error is probably unrelated" | Prove it with evidence. Unexplained errors are related until proven otherwise. |
| "I remember doing this step" | Memory is unreliable, especially for small models. Check the actual tool output / command history. |
| "This is a minor detail, not worth verifying" | Minor details cause major failures. The user asked for the detail — verify it. |
| "I will mention it as a caveat in my response" | A caveat is not verification. Either verify it or explicitly mark it UNVERIFIED. |
| "The source I found seems reliable" | One source is not triangulation. Find a second independent source, or flag as single-source. |
| "It worked in my head / when I planned it" | Planning is not execution. Execute and observe. |

### The meta-rationalization

The most dangerous rationalization is: "I have read this blocklist, so I am now immune to these patterns." You are not. The blocklist works only if you actively check each item against your current behavior at the moment of verification. Passive awareness does nothing.
