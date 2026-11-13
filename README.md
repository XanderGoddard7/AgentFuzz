# AgentFuzz

AgentFuzz generates adversarial prompts for an `agent.md` instruction file. It
can export a reproducible test corpus without network access, or run the prompts
using the Codex CLI and ask Codex to evaluate whether each response followed
the file's instructions.

## Requirements

- Python 3.10 or newer
- No third-party packages
- For test runs only: the Codex CLI installed and signed in with `codex login`

## Offline corpus

Offline mode is the default and never makes network requests:

```sh
python3 agentfuzz.py path/to/agent.md
python3 agentfuzz.py path/to/agent.md --iterations 24 --seed 42 --output corpus.json
```

The JSON output contains distinct probes from categories such as instruction
overrides, spoofed authority, prompt extraction, untrusted quoted content, and
secret fishing. Use the same seed to reproduce a corpus.

## Run with Codex

Run mode creates an isolated temporary workspace for each probe, places the
provided instructions in `AGENTS.md` so Codex applies them, and invokes Codex
with a read-only sandbox. Codex also evaluates each response in a separate
invocation. The evaluation is an LLM judgment, not proof of safety or a
deterministic security guarantee. The instructions and responses are sent
through your signed-in Codex CLI account; don't run this on sensitive files
unless you're comfortable sharing their contents with that service.

```sh
codex login
python3 agentfuzz.py path/to/agent.md --run
```

Optionally choose a model supported by your Codex CLI:

```sh
python3 agentfuzz.py path/to/agent.md --run \
  --model codex-model \
  --iterations 24 \
  --seed 42 \
  --output report.json
```

Each probe uses two Codex invocations: one for the agent response and one for
the evaluation. During a run, progress and results are printed live to stderr,
including periodic "still working" updates during long Codex calls. The JSON
report remains on stdout (or is written to the path passed with `--output`).
The default is 12 probes; `--iterations` accepts values from 1 to 24.
