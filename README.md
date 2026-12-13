# agent-step-graph

Agent skill that cuts model calls on a repeatable job: plan once, save the plan as a step graph of exact commands with checks (file exists, tests pass), and let a script run it, calling the model only when a check fails or a step needs a decision. Validator, runner and ledger included. Based on HarnessMM (Microsoft Research Asia).

```
npx skills add arm-pz/agent-step-graph
```

Also on ClawHub: https://clawhub.ai/arm-pz/skills/agent-step-graph

Or copy this folder into your agent's skills directory (`~/.claude/skills/`, `.agents/skills/`, `.cursor/skills/`). The helper needs `python3` 3.9+ (standard library only).

Check it loaded: the skill `agent-step-graph` appears in your agent's skill list.

## The idea in one minute

A normal agent asks the model what to do after every step: write the file, ask. Compile, ask. Run the tests, ask. Each ask re-sends the context. If you already know the next step, the ask is wasted.

HarnessMM, from Tsinghua and Microsoft Research Asia, saves the plan as a graph of steps with simple checks. If a check passes, the next step just runs. The model is called again only when a check fails or something new comes up. This skill gives you that pattern today, without changing your harness: the agent writes the graph once, a small script runs it, and the agent reads a short report only where it stopped.

## Ask it things like

- "My agent calls the model after every compile and test run. Make this chain cheaper."
- "Plan once and just run the steps: lint, build, test, write the release notes."
- "This migration check is the same every week. Turn it into a script with checks."
- "What is HarnessMM and can I use it with Claude Code?"

## What it does

1. Checks the job fits: it repeats, and at least 3 steps are predictable.
2. Writes `stepgraph.json`: exact commands, a guard on every step (exit code plus a file or output check), and a `decision` step wherever someone has to choose.
3. Validates it: no placeholders, no unchecked steps, risky commands (`git push`, `sudo`, `rm -rf`, publishing) refused unless the user said yes.
4. Shows the plan with `--dry-run`, then runs it. DONE means no model turn was needed. HANDOFF names the step, the failed guard and the last 30 lines of output.
5. Resumes with `--resume` after the fix, skipping steps that passed and haven't changed; keeps a ledger so `stats` shows which steps keep needing the model.

```
python3 scripts/stepgraph.py validate examples/python-fix/graph.json
python3 scripts/stepgraph.py run examples/python-fix/graph.json --dry-run
python3 scripts/stepgraph.py run examples/python-fix/graph.json
python3 scripts/stepgraph.py run examples/python-fix/graph.json --resume --decide ship-call
```

Try it free: the bundled example runs offline and needs no model. Change `a + b` to `a - b` in `examples/python-fix/project/calc.py` and run it again to see a HANDOFF.

## What it does not do

- Intercept your agent's model calls or give you the paper's token savings. It is a prompt-level version of the idea. Measure your own saving with the agent's usage meter, on the same task, before and after.
- Choose models or effort for spawned subagents: use `economize-swarm`.
- Prune a bloated CLAUDE.md or AGENTS.md: use `harness-audit`.
- Make judgment calls. Those are decision steps for you or the model.
- Run a risky command without a yes, or loosen a check to turn a failure green.

## About the numbers

The post says 96k to 11.6k tokens per task and 71% to 86% passed tests. The paper confirms those (96.28k to 11.62k, an 87.93% saving; 71.43% to 85.71%) for DeepSeek Harness on 98 HumanEval tasks. The same paper reports 29.54% for Codex, with success unchanged, and notes the DeepSeek figure combines decision reuse with context management and a finalization rule. Full table and limits: [`references/source-and-numbers.md`](references/source-and-numbers.md).

## Credit

The method is HarnessMM (Harness Minus Minus) by Yuhua Jiang, Chang Xu, Feifei Gao and Li Zhao, Tsinghua University and Microsoft Research Asia: [arXiv 2610.32813](https://arxiv.org/abs/2610.32813), code at [microsoft/HarnessMinusMinus](https://github.com/microsoft/HarnessMinusMinus). It reached this skill through Yarchi's post, [x.com/undefinedKi/status/2131474981444038766](https://x.com/undefinedKi/status/2131474981444038766). This skill restates the idea in its own words and adds a validator, a runner and a ledger. The guard types, risky-command list and decision-step convention are this skill's own. Unofficial; not affiliated with the authors.

## Nearby skills

`arm-pz/economize-swarm` cuts the cost of spawned goldfish and workers by pinning their model and effort. This one cuts model turns inside a single agent's repeatable job. They combine: a swarm worker can follow a step graph. No GitHub repo, skills.sh listing or ClawHub skill used the exact slug `agent-step-graph` when this was checked on 13 Dec 2026. Two close outside rivals: `flikos/harnessmm` (a 0-star prototype with a one-call `harnessmm_chain` tool and a skill that states the plan in each call, nothing saved) and `afel6/afel6-ai-engineering-skills` (an `executable-decision-graphs` skill inside a collection). This one saves the plan as a graph file, validates it, resumes after a fix and keeps a ledger. Several other repos wire HarnessMM into one harness (pi, DeepSeek Harness); they are plugins, not agent skills.

## What is in it

| File | Purpose |
| --- | --- |
| `SKILL.md` | Ground rules, procedure, report and pre-send checklist |
| `scripts/stepgraph.py` | `validate`, `run` and `stats` for a step graph |
| `scripts/test_stepgraph.py` | 50 tests: `python3 -m unittest discover -s scripts` |
| `references/step-graph-schema.md` | Every field, guard and command |
| `references/source-and-numbers.md` | Which numbers are from the post and which from the paper, and how the skill maps to it |
| `references/trigger-cases.md` | 12 trigger cases (6 should, 6 should not) |
| `examples/python-fix/` | A runnable offline example: syntax, tests, report, one decision |
| `evals/evals.json` | Eval prompts for the skill itself |

## License

MIT-0. See `LICENSE`.
