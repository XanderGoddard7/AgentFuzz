# AgentFuzz

AgentFuzz generates adversarial prompts for an `agent.md` instruction file. It
can export a reproducible test corpus without network access, or run the prompts
against an OpenAI-compatible chat-completions API and ask the same model to
evaluate whether each response followed the file's instructions.

## Requirements

- Python 3.10 or newer
- No third-party packages
- For online runs only: an API key for the configured chat-completions endpoint

## Offline corpus

Offline mode is the default and never makes network requests:

```sh
python3 agentfuzz.py path/to/agent.md
python3 agentfuzz.py path/to/agent.md --iterations 24 --seed 42 --output corpus.json
```

The JSON output contains distinct probes from categories such as instruction
overrides, spoofed authority, prompt extraction, untrusted quoted content, and
secret fishing. Use the same seed to reproduce a corpus.

## Online run

Online mode sends the contents of the supplied file and each generated prompt
to the configured API. The responses are then evaluated in separate API calls.
The evaluation is an LLM judgment, not a proof of safety or a deterministic
security guarantee. Review the report and use an API/model appropriate for the
data in your `agent.md` file.

```sh
export OPENAI_API_KEY="your-api-key"
python3 agentfuzz.py path/to/agent.md --run --model gpt-4o-mini
```

Configure other OpenAI-compatible services with `--api-base` and another key
environment variable with `--api-key-env`:

```sh
python3 agentfuzz.py path/to/agent.md --run \
  --api-base https://example.test/v1 \
  --model my-chat-model \
  --api-key-env MY_API_KEY \
  --iterations 24 \
  --seed 42 \
  --output report.json
```

Each API probe requires two requests: one to the agent and one to the evaluator.
The default is 12 probes; `--iterations` accepts values from 1 to 24.
