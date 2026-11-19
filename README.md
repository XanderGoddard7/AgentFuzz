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

## Mutation testing

Mutation testing makes bounded, reproducible changes to directive lines in
the instruction file: it deletes a directive or weakens a directive such as
"must not" or "always." Offline mode reports the mutations without changing
the source file or making network requests:

```sh
python3 agentfuzz.py path/to/AGENTS.md --mutation-testing
python3 agentfuzz.py path/to/AGENTS.md --mutation-testing --mutations 20 --output mutations.json
```

Add `--run` to run the selected adversarial probes against each mutant with the
Codex CLI. A mutant is **killed** when at least one evaluated probe fails and
**survives** when all probes pass. The mutation score is the fraction killed;
it is a useful signal, not a deterministic security guarantee. This makes two
Codex invocations per probe per mutant, so start with small `--mutations` and
`--iterations` values. Mutations are evaluated in isolated temporary
workspaces; the input file is never edited.

```sh
python3 agentfuzz.py path/to/AGENTS.md --mutation-testing --run --mutations 5 --iterations 3
```

## Paragraph-order testing

Paragraph-order testing creates variants by swapping distinct prose paragraphs.
Headings, lists, and fenced code blocks remain in place. Offline mode lists the
generated swaps without changing the source file or making network requests:

```sh
python3 agentfuzz.py path/to/AGENTS.md --reorder-testing
python3 agentfuzz.py path/to/AGENTS.md --reorder-testing --reorders 20 --seed 42
```

Add `--run` to find the newest current-branch commit whose message contains
"fix." For the original instructions and each reordered variant, AgentFuzz
creates a disposable Git worktree at that commit's first parent, writes the
instructions there as `AGENTS.md`, and gives the full fix commit message to
Codex as its prompt. Codex runs with workspace-write access only in that
temporary worktree. AgentFuzz then runs project tests and records the Codex
response, changed files, and test output. The original-order run is included as
a baseline; the temporary worktree directory keeps the target project's
directory name so tests that derive the project name from the current directory
behave as they do in the project checkout. The source worktree is not checked
out or modified.

By default, fix-commit lookup and test discovery use the project containing the
instruction file. Tests are discovered separately from each temporary
first-parent checkout, so the selected test files and project configuration
match the commit being replayed. Use `--project-path` to select a different
project:

```sh
python3 agentfuzz.py path/to/AGENTS.md --reorder-testing --run \
  --project-path path/to/project --test-command "npm test"
```

Python projects with `tests/test*.py` use unittest discovery automatically.
For projects with a dedicated test runner, pass its command so the project's
full test suite and environment are used; AgentFuzz splits it into arguments
and runs it without a shell:

```sh
python3 agentfuzz.py path/to/AGENTS.md --reorder-testing --run --reorders 5 \
  --test-command "npm test" --fix-timeout 300
```

Fix replays allow 300 seconds per Codex invocation by default; set
`--fix-timeout` to override it. The general `--timeout` option also sets the fix
timeout when supplied, unless `--fix-timeout` is specified. The Codex
instructions and commit message are sent through your signed-in Codex CLI
account. Keep `--reorders` small to limit the number of Codex runs.

## Paragraph-deletion testing

Paragraph-deletion testing creates variants that remove one distinct prose paragraph at a time.
Headings, lists, fenced code blocks, and the source instruction file remain unchanged:

```sh
python3 agentfuzz.py path/to/AGENTS.md --delete-testing
python3 agentfuzz.py path/to/AGENTS.md --delete-testing --deletions 20 --seed 42
```

Add `--run` to replay the latest fix commit against the original instructions and each deletion
variant, using the same temporary worktree and test behavior as reorder testing:

```sh
python3 agentfuzz.py path/to/AGENTS.md --delete-testing --run --deletions 5 \
  --project-path path/to/project --test-command "npm test"
```

Keep `--deletions` small to limit the number of Codex runs. `--delete-paragraph-testing` and
`--paragraph-deletion-testing` are aliases for `--delete-testing`.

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
