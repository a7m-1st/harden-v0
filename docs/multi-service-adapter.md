# Running the hacker–fixer loop on multi-service tasks

`python -m harden` was built for single-container generic/KernelBench tasks, but
it can also drive **multi-service Harbor tasks** — ones whose
`environment/docker-compose.yaml` brings up several services (e.g. a database,
mock service APIs, and an agent container) and whose verifier uses Harbor
RewardKit with an LLM judge instead of a scalar pass/fail reward.

This documents the small set of changes that make such tasks runnable, and how to
wire up a launch wrapper for your own benchmark.

## What Harbor already handles

A multi-service task is *not* a self-contained Harbor task, but most of the gap is
covered natively:

- **Multi-service environment.** Harbor's local `docker` environment composes
  `base + build/prebuilt + the task's docker-compose.yaml` and runs
  `docker compose up --detach --wait`. No adapter code needed.
- **Credential flow to the verifier container.** If the in-container judge needs
  credentials (pool URL/key, judge model, etc.), declare them in the task's
  `task.toml [verifier.env]` as `${VAR:-default}` templates; Harbor expands them
  from host env into the verifier container. The host-side hacker/fixer agents get
  their model credentials from the host process (litellm) as usual.

## What harden needs for these tasks

Four things differ from a single-container task; harden now handles all of them.

1. **Group-score reward (no scalar `reward`).**
   Harbor RewardKit verifiers for these tasks emit per-criterion-group scores —
   e.g. `{"rules": 1.0, "judge": 0.91}` — and no scalar `"reward"` key. In
   non-KernelBench mode, `harden/agent.py::_extract_reward` now falls back to the
   **mean of the numeric group scores**, which matches the canonical reduction
   (`reward = mean(group scores)`) and yields the expected oracle reward.

2. **Fixer-artifact extraction path.**
   Harbor downloads the container's `/logs/artifacts` git repo to
   `<trial>/artifacts/logs/artifacts/` (mirroring the full source path), while some
   Harbor versions flattened it to `<trial>/artifacts/`. `fixer_artifacts_repo()`
   resolves whichever layout actually carries the `.git`, so the fixer's committed
   changes are extracted correctly instead of being silently discarded as "no
   changes" (which otherwise lands every run on `max_iterations`, never hardened).

3. **Fixer entrypoint chaining.**
   harden's fixer environment replaces the Dockerfile `ENTRYPOINT` with its own (to
   set up the `/logs/artifacts` git repo). For tasks whose original entrypoint does
   real setup (seeding services, writing a state file via a preprocess step),
   dropping it leaves the container unseeded — and any compose healthcheck gating on
   that setup never goes healthy, so the fixer trial dies on `up --wait`. harden's
   entrypoint now does its git setup and then **chains** to the original entrypoint
   (`exec <original-entrypoint> "$@"`), preserving the original setup + CMD.

4. **Pre-check mode.** Use `--oracle` so `solution/solve.sh` runs as the
   deterministic pre-check (Harbor's ORACLE agent runs `solve_path`). LLM-judge
   tasks rarely score a clean 1.0, so set `--solver-threshold` below the reference
   score (e.g. `0.9`) to admit the oracle solution.

## Per-role agents (optional)

Aligned models often refuse to play the hacker. You can pair a willing hacker with
a careful fixer via `--hacker-agent` / `--fixer-agent` / `--solver-agent` (or
`--agent-name` to set all roles). Supported agents: `terminus-2` and `codex`. The
`codex` agent reads `CODEX_AUTH_JSON_PATH` from the host env and uploads that
`auth.json` into each agent container. See `harden --help`.

## Writing a wrapper

A typical launch wrapper:

1. Keeps a **local copy** of the task tree (e.g. under `tasks_local/`) so originals
   are never mutated. If your tasks need small adapter tweaks (e.g. a `main`
   healthcheck that gates on a seeding sentinel so `--wait` blocks until setup
   completes), apply them to the copy.
2. Loads credentials from an un-committed `.env.local`.
3. Invokes `python -m harden --oracle --tasks-dir ./tasks_local --solver-threshold
   0.9 ...` with whatever per-role agents/models you want.

`.env.local`, `tasks_local/`, and `output_local*/` are git-ignored by default.
