---
title: "Build a 4-tier AI model router: free first, the right model for the outcome, security at every step"
---

# Build a 4-tier AI model router: free first, the right model for the outcome, security at every step

*LinkedIn tutorial post · Tuesday 22 December 2026*

This page supports Raja Ali's LinkedIn tutorial post on building `ai-route`, a small tiered AI model router. It explains the three principles behind the design, the four routing tiers and their fallback chains, how the router works under the hood, and gives runnable command-line examples, a metadata-only log example, a minimal standard-library Python starter pattern, and the full copy-paste Reusable Orchestration Prompt.

## The problem

If every draft, summary, unit test and code review goes to one premium model, two things happen. Paid quotas and pay-as-you-go balances drain on work a free model would handle cleanly. And when that one provider rate-limits or goes down, every assistant that depends on it stalls.

A one-script, 4-tier router solves both. It sends each subtask to the lowest tier that fits, and automatically falls through to the next backend when one fails.

## The 3 principles

### 1. Free usage is Priority #1

The routing pathway starts with free usage and escalates only when the outcome genuinely needs it:

1. **Free first**: OpenRouter `:free` models, up to 1,000 free calls a day, are the default front door for drafts, summaries, sorting and quick Q&A.
2. **Expiring monthly credit next**: when the free models rate-limit or the task needs more, the router moves to Ollama Pro, using the $60/month credit that resets monthly and doesn't roll over.
3. **Paid and frontier last**: premium coding agents and frontier models are kept for work that genuinely needs them, protecting your pay-as-you-go OpenRouter balance and premium quotas.

### 2. Outcome-based model selection

Each tier starts with the model best suited to the result you need, then falls back in order:

| Outcome needed | Tier | Model choice |
|---|---|---|
| Speed and cost for drafts, summaries, sorting, quick Q&A | `free` | Free general models first |
| Correct code for scripts, SQL, unit tests, refactors | `code` | Code-specialised models such as kimi-k2.7-code first |
| Catching blind spots in code reviews and second opinions | `review` (+ `--dual`) | Cross-family diversity: two different providers in parallel |
| Hard architecture, subtle bugs, high-stakes reasoning | `deep` | Deep-reasoning models such as deepseek-v4-pro and glm-5.4, then frontier models |

### 3. Security built into every step

- **Read-only, text-only backends**: file contents go in via `-f <file>` or stdin, and router backends return text rather than acting on your systems.
- **No secret exposure**: API keys and tokens are read from the environment and are never printed or logged.
- **Metadata-only logging**: every call appends timestamp, tier, backend, model, status and latency to `~/.local/share/ai-route/usage.jsonl`. No prompts or secrets are stored.
- **Least-privilege escalation**: full repo agents (Claude Code, Codex, Cursor) are used only when multi-file edits, shell execution or PRs are strictly needed.
- **Dual-model verification**: a second model from a different family checks the work, catching hallucinations and unsafe code before it ships.
- **Treat output as untrusted**: review router answers before they are used, especially generated code and configuration.

## The 4 tiers and routing chains

### 1. `free` (default)

- **Command**: `ai-route --tier free "<prompt>"`
- **Use for**: drafts, summaries, sorting, quick Q&A, and routine helper steps.
- **Chain**: OpenRouter `:free` (`openrouter/free` → `z-ai/glm-5.3:free` → `google/gemma-4-31b-it:free`) → Ollama Pro `deepseek-v4.1-flash`.

### 2. `code`

- **Command**: `ai-route --tier code "<prompt>"`
- **Use for**: routine coding, unit tests, refactors, SQL, and scripts.
- **Chain**: Ollama Pro (`kimi-k2.7-code` → `deepseek-v4.1-flash`) → `codex` → `claude`.

### 3. `review` (add `--dual` for parallel cross-checking)

- **Command**: `ai-route --tier review "<prompt>"` or `ai-route --tier review --dual "<prompt>"`
- **Use for**: independent code reviews, sanity checks, and second opinions.
- **Chain**: Ollama Pro (`muse-spark-open` → `deepseek-v4-pro:0813`) → OpenRouter `z-ai/glm-5.3:free` → `claude`.
- **With `--dual`**: runs `ollama:muse-spark-open` (Lane A) and `openrouter:openrouter/free` (Lane B) in parallel.

### 4. `deep`

- **Command**: `ai-route --tier deep "<prompt>"`
- **Use for**: hard architecture, subtle bugs, and high-stakes reasoning.
- **Chain**: Ollama Pro (`deepseek-v4-pro:0813` → `glm-5.4`) → `claude` → `codex`.

## How it works under the hood

- **One front door for every assistant**: your AI assistants and local command-line tools read the same AI Model Router skill. Instead of each one guessing flags or endpoints, they all call `~/.local/bin/ai-route` with a tier, so routing rules and guardrails live in one place.
- **Automatic fast fail-through**: each tier is an ordered list of backends. If the first model rate-limits, times out, or returns an error (402, 429 or 5xx), the router caps retries so it fails fast (about 2 seconds) and immediately tries the next backend in the chain.
- **Clean output and safe logging**: only the winning model's answer goes to stdout. Routing notes go to stderr, so the answer can be piped into other tools. Every attempt appends metadata (timestamp, tier, backend, model, status, latency, prompt length) to `~/.local/share/ai-route/usage.jsonl`, never prompts or secrets.
- **Parallel second opinions (`--dual`)**: for high-stakes reviews, `--dual` runs two completely different providers at the same time, so you catch blind spots from a single model family.
- **Zero infrastructure overhead**: it is one standard-library Python script on your own machine. There is no background server to crash, no proxy to maintain, and one place to edit whenever a better or cheaper model launches.

## Why it works

- **Burns expiring value first**: free daily calls, then the monthly credit that resets and doesn't roll over, while paid balances and premium quotas stay protected for hard tasks.
- **No single point of failure**: free models rate-limit and individual providers go down. Automatic fallback keeps assistants moving instead of stalling.
- **Better quality on reviews**: pairing a different model to review what another model wrote catches bugs and hallucinations that one model misses when checking its own work.

## Runnable command-line examples

```bash
# Free tier is the default: drafts, summaries, quick Q&A
ai-route "Summarise the key risks in this change log"
ai-route --tier free "Draft a short incident update for stakeholders"

# Code tier, reading the file through -f (read-only, text-only)
ai-route --tier code -f parser.py

# Pipe file contents in through stdin instead
cat query.sql | ai-route --tier code "Review this SQL for correctness"

# Review tier with two independent providers in parallel
ai-route --tier review --dual -f auth.py

# Deep tier for architecture and subtle bugs
ai-route --tier deep "Compare these two queue designs for at-least-once delivery"

# Force a specific backend first
ai-route --tier review --model openrouter:z-ai/glm-5.3:free -f auth.py

# Check backends, usage counts and the routing table
ai-route --status

# Show the resolved fallback chain without running anything
ai-route --tier code --dry-run
```

## Example metadata-only log entries

Each line in `~/.local/share/ai-route/usage.jsonl` records one attempt. Here the first free backend was rate-limited and the next one answered:

```json
{"ts": "2026-12-22T09:14:03Z", "tier": "free", "backend": "openrouter", "model": "openrouter/free", "status": "fail", "elapsed_ms": 1840, "prompt_chars": 212, "reason": "HTTP 429"}
{"ts": "2026-12-22T09:14:07Z", "tier": "free", "backend": "openrouter", "model": "z-ai/glm-5.3:free", "status": "ok", "elapsed_ms": 3915, "prompt_chars": 212}
```

The log shows which tier and backend ran, how long it took and whether it succeeded. It never contains the prompt text, the answer, API keys or tokens. `prompt_chars` is only the length of the input. Keep the log directory private (owner-only permissions).

## Minimal Python starter pattern

This generic starter shows the core structure: tier chains with free first, fast fail-through, stdout/stderr separation and metadata-only logging. The backend calls are **mocks**, so it runs offline with no accounts or keys. Replace `call_backend()` with your own provider calls, and read keys from environment variables only.

```python
#!/usr/bin/env python3
"""Minimal tiered AI model router starter (standard library only).

Shows the core pattern: tier chains, free first, fast fail-through and
metadata-only logging. The backend calls below are MOCKS so the script runs
offline with no accounts or keys. Replace call_backend() with your own
provider calls, reading keys from environment variables only.
"""
import json, os, sys, time, datetime as dt

# Each tier is an ordered chain: cheapest and most suitable first, frontier last.
TIERS = {
    "free":   ["openrouter:openrouter/free", "openrouter:z-ai/glm-5.3:free",
               "openrouter:google/gemma-4-31b-it:free", "ollama:deepseek-v4.1-flash"],
    "code":   ["ollama:kimi-k2.7-code", "ollama:deepseek-v4.1-flash", "codex", "claude"],
    "review": ["ollama:muse-spark-open", "ollama:deepseek-v4-pro:0813",
               "openrouter:z-ai/glm-5.3:free", "claude"],
    "deep":   ["ollama:deepseek-v4-pro:0813", "ollama:glm-5.4", "claude", "codex"],
}

LOG_DIR = os.path.expanduser("~/.local/share/ai-route")
LOG_FILE = os.path.join(LOG_DIR, "usage.jsonl")
FAST_FAIL_SECONDS = 2  # give up quickly on a backend that rate-limits or errors


class BackendError(Exception):
    """Raised with a short reason such as 'HTTP 429' or 'timeout'."""


def call_backend(spec, prompt, timeout):
    """MOCK. Replace with a real, read-only, text-only provider call.

    Read API keys from os.environ inside the real call. Never print or log them.
    """
    if spec.endswith("openrouter/free"):
        raise BackendError("HTTP 429 rate limited")  # pretend the first free model is busy
    return "[%s] mock answer (%d chars of input)" % (spec, len(prompt))


def log_attempt(tier, spec, ok, elapsed_ms, prompt_chars, reason=""):
    """Append metadata only: never the prompt, the answer or any key."""
    os.makedirs(LOG_DIR, mode=0o700, exist_ok=True)
    backend, _, model = spec.partition(":")
    entry = {
        "ts": dt.datetime.now(dt.timezone.utc).isoformat(timespec="seconds").replace("+00:00", "Z"),
        "tier": tier, "backend": backend, "model": model or "(default)",
        "status": "ok" if ok else "fail", "elapsed_ms": elapsed_ms,
        "prompt_chars": prompt_chars,
    }
    if not ok:
        entry["reason"] = reason[:120]
    fd = os.open(LOG_FILE, os.O_WRONLY | os.O_APPEND | os.O_CREAT, 0o600)
    with os.fdopen(fd, "a", encoding="utf-8") as fh:
        fh.write(json.dumps(entry) + "\n")


def route(tier, prompt):
    """Try each backend in the tier's chain; return the first good answer."""
    for spec in TIERS[tier]:
        start = time.monotonic()
        try:
            answer = call_backend(spec, prompt, FAST_FAIL_SECONDS)
            ok, reason = bool(answer.strip()), ""
        except BackendError as exc:
            answer, ok, reason = "", False, str(exc)
        except Exception as exc:  # timeouts, 402/5xx, network errors
            answer, ok, reason = "", False, exc.__class__.__name__
        elapsed_ms = int((time.monotonic() - start) * 1000)
        log_attempt(tier, spec, ok, elapsed_ms, len(prompt), reason)
        if ok:
            return answer
        # Routing notes go to stderr so stdout stays clean for piping.
        print("router: %s failed (%s); trying next backend" % (spec, reason), file=sys.stderr)
    raise SystemExit("router: every backend in tier '%s' failed" % tier)


if __name__ == "__main__":
    tier = sys.argv[1] if len(sys.argv) > 1 else "free"   # default tier: free
    if tier not in TIERS:
        raise SystemExit("unknown tier: %s (choose from %s)" % (tier, ", ".join(TIERS)))
    prompt = " ".join(sys.argv[2:]) or (sys.stdin.read() if not sys.stdin.isatty() else "")
    print(route(tier, prompt))  # only the winning answer goes to stdout
```

Run it:

```bash
python3 router_starter.py free "Summarise this"
python3 router_starter.py code < parser.py
```

Example output (answer on stdout, routing note on stderr):

```text
router: openrouter:openrouter/free failed (HTTP 429 rate limited); trying next backend
[openrouter:z-ai/glm-5.3:free] mock answer (14 chars of input)
```

To grow it into the full router, add: real provider calls with short timeouts and capped retries, redaction of any secret-looking strings in error messages, `--dual` with two lanes run in parallel threads, `--model` to put a chosen backend first, `--status` to summarise the log, and `-f` to read a prompt file.

## The full copy-paste Reusable Orchestration Prompt

Drop this into any assistant, system instruction or coding session:

```text
Reusable Orchestration Prompt
You operate with a tiered AI model router (`~/.local/bin/ai-route`) instead of doing all work on one expensive model. For every text, coding, review, or analysis subtask, route it to the lowest tier that fits. Priority #1 is free usage: start at `free` and escalate only when the outcome genuinely needs it.

1. `free` (default) — `ai-route --tier free "<prompt>"`
   Use for: drafts, summaries, sorting, quick Q&A, and routine helper steps.
   Chain: OpenRouter `:free` (`openrouter/free` → `z-ai/glm-5.3:free` → `google/gemma-4-31b-it:free`) → Ollama Pro `deepseek-v4.1-flash`.

2. `code` — `ai-route --tier code "<prompt>"`
   Use for: routine coding, unit tests, refactors, SQL, and scripts.
   Chain: Ollama Pro (`kimi-k2.7-code` → `deepseek-v4.1-flash`) → `codex` → `claude`.

3. `review` — `ai-route --tier review "<prompt>"` (add `--dual` for parallel cross-checking)
   Use for: independent code reviews, sanity checks, and second opinions.
   Chain: Ollama Pro (`muse-spark-open` → `deepseek-v4-pro:0813`) → OpenRouter `z-ai/glm-5.3:free` → `claude`.
   With `--dual`: runs `ollama:muse-spark-open` (Lane A) and `openrouter:openrouter/free` (Lane B) in parallel.

4. `deep` — `ai-route --tier deep "<prompt>"`
   Use for: hard architecture, subtle bugs, and high-stakes reasoning.
   Chain: Ollama Pro (`deepseek-v4-pro:0813` → `glm-5.4`) → `claude` → `codex`.

Rules:
- Never spend paid/premium tokens on work a lower tier handles cleanly.
- Pass file contents via `-f <file>` or stdin (all router backends run read-only/text-only).
- Use full repo agents (Claude Code, Codex, Cursor) only when multi-file edits, shell execution, or PRs are required.
- Use `--model <provider:model>` to force a specific backend first; use `--status` to check health and usage.
- Never print or log API keys or tokens.
- Choose the model by the outcome needed: speed and cost for drafts and summaries, code-specialised models for scripts, SQL and tests, cross-family `--dual` diversity for reviews, deep-reasoning models for architecture and subtle bugs.
- Before anything ships, treat router output as untrusted: review it, and use `--dual` or the `review` tier to catch hallucinations and unsafe code.

How It Works
One front door for every assistant: Your AI assistants and local CLIs read the same AI Model Router skill. Instead of each one guessing flags or endpoints, they all call `~/.local/bin/ai-route` with a tier.
Automatic fail-through: Each tier is an ordered list of backends. If the first model rate-limits, times out, or returns an error (402/429/5xx), ai-route caps retries so it fails fast (~2 seconds) and immediately tries the next backend in the chain.
Clean output + safe logging: Only the winning model's answer goes to stdout. Routing notes go to stderr, and every call appends metadata (timestamp, tier, backend, latency, pass/fail — never prompts or secrets) to `~/.local/share/ai-route/usage.jsonl`.
Parallel second opinions (--dual): For high-stakes reviews, --dual runs two completely different providers at the same time (Ollama Pro's muse-spark-open and OpenRouter's openrouter/free) so you catch blind spots from a single model family.

Why It Works
Burns expiring value first: It uses your 1,000/day free OpenRouter calls first, then your $60/month Ollama Pro credit (which resets monthly and doesn't roll over), while keeping your pay-as-you-go OpenRouter balance and premium Grok/Claude/Codex quotas protected for hard tasks.
No single point of failure: Free models rate-limit and individual providers go down. Automatic fallback means your assistants keep moving instead of stalling.
Zero infrastructure overhead: It's one standard-library Python script on your own machine — no background server to crash, no proxy to maintain, and easy to edit in one place whenever a better or cheaper model launches.
Better quality on reviews: Pairing a different model to review what another model wrote catches bugs and hallucinations that one model misses when checking its own work.
```

---

[Raja Ali on LinkedIn](https://www.linkedin.com/in/rajaali/) · [Cyber Toolkits on Payhip](https://payhip.com/JCyberForceToolkits) · [All resources](https://jacnjill.github.io/make-it-secure-resources/)
