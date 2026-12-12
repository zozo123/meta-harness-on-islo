# Meta-harness on Islo: a deterministic simulation

A runnable, **deterministic simulation** of a harness optimization loop, with an illustrative [Islo](https://islo.dev/) backend stub. A simulated agent and a rule-based proposer take five toy tasks from **0/5 to 5/5 in four proposer steps**. This demonstrates orchestration and trace inspection; it does not measure improvement in a real LLM.

- [Project page](https://zozo123.github.io/meta-harness-on-islo-page/)
- [Writeup](docs/POST.md) · [PDF](docs/post.pdf)
- Inspired by [Yoonho Lee's meta-harness](https://yoonholee.com/meta-harness/)
- By [Yossi Eliaz](https://github.com/zozo123) · [Collected works](https://zozo123.github.io/)
- Related projects that run real code: [DeltaOS Gym](https://github.com/zozo123/deltaos-gym) (Harbor tasks
  with tested graders) · [ForgeFS](https://github.com/zozo123/forgefs) (workspaces for concurrent coding
  agents) · [sandboxed-shell](https://github.com/zozo123/sandboxed-shell) (agent shell commands in an
  OpenShell sandbox)

## Run the simulation

Requires Bash and Python 3.10+. No model API, account, or sandbox service is needed.

```bash
bin/meta-harness demo            # resets generated runs and harness versions
bin/meta-harness viz             # serve the dashboard
# open http://localhost:8765/viz/
```

The deterministic simulation progresses **0/5 → 2/5 → 3/5 → 4/5 → 5/5**. The agent changes its output when it finds predefined keywords in the system prompt. The proposer selects from a hardcoded table of task-specific hints using pass/fail results. These are designed behaviors, not learned fixes or a held-out benchmark.

![Deterministic simulation: passing tasks by iteration](docs/figures/bar-chart.png)

## What exists

| Component | Status |
|---|---|
| Local eval → propose → repeat loop | Runnable deterministic simulation |
| Five exact-match toy tasks | FizzBuzz, primes, reverse, sum-evens, palindrome |
| Dashboard | Timeline, heatmap, prompt and stdout/stderr inspection |
| Islo backend | Illustrative, unvalidated stub with placeholder source and output handling |
| LLM proposer and Harbor adapter | Proposed extensions; not implemented |

The simulation tests the control flow and artifact contracts. It provides no evidence about real-agent accuracy, generalization, sandbox isolation, parallel speedup, or real-backend latency.

## Layout

```text
tasks/<name>/         prompt.md + grade.sh per task
harness/v<N>/         system.md + meta.json per harness version
bin/meta-harness      orchestrator (eval | propose | loop | viz | demo)
bin/agent-sim.py      deterministic offline agent stand-in
bin/proposer.py       hardcoded task-hint proposer
viz/index.html        single-file dashboard
runs/                 generated traces; state.json drives the dashboard
islo.yaml             proposed base sandbox configuration
docs/                 writeup, LaTeX sources, figures
```

## Commands

| Command | Purpose |
|---|---|
| `bin/meta-harness eval <h>` | Evaluate all tasks against harness `<h>` |
| `bin/meta-harness propose` | Read the latest results and emit the next harness |
| `bin/meta-harness loop [N]` | Evaluate and propose, capped at 10 iterations |
| `bin/meta-harness demo` | Clear generated state and run a fresh simulation |
| `bin/meta-harness viz` | Serve the dashboard on port 8765 |
| `bin/meta-harness eval-islo <h>` | Invoke the unvalidated backend stub |
| `bin/meta-harness snapshot-base` | Invoke the illustrative snapshot setup |

## Extending it

Before using `BACKEND=islo`, replace the placeholder source in `git_repo_or_local`, validate the CLI contract, implement reliable agent-output capture, and verify task and harness synchronization. The current evaluator iterates over tasks sequentially; parallel sandbox execution is a design target.

To add an LLM proposer, replace `bin/proposer.py` while retaining its output contract: a new `harness/v{N+1}/system.md` and metadata. To evaluate [Harbor](https://github.com/harbor-framework/harbor) workloads, implement an adapter to the `prompt.md` + `grade.sh` task shape ([DeltaOS Gym](https://github.com/zozo123/deltaos-gym) has six Harbor-format tasks to try). Neither extension is demonstrated by the published simulation results.

## Writeup and figures

```bash
make pdf       # requires a local LaTeX toolchain
make figures   # also requires Poppler
```

MIT — see [LICENSE](LICENSE).
