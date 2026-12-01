# scrippolib-registry

`llm` asks a question using a model named as `provider/model`:

```sh
scrippolib install llm -g
llm --model codex/gpt-6-luna --max-tokens 1024 --effort low "What is the capital of france"
llm --model claude/claude-haiku-5-5 "What is the capital of france"
llm --configure
```

Supported providers are `codex`, `claude`, `agy`, and `fireworks`. Configuration
requires `jq`. The first three providers use their installed CLI and its
authentication. Fireworks uses `curl` and
`FIREWORKS_API_KEY`, either exported or supplied by the configured `env_file`.
Use the full Fireworks model ID, for example
`fireworks/accounts/fireworks/models/gpt-oss-120b`.

`--configure` edits the default `model` (`codex/gpt-6-luna`), `max_tokens` (2048),
`effort` (`low`), and `env_file` (empty). Command options override these defaults.
Effort levels depend on the selected model. Claude and Fireworks use native
output-token limits; Codex and agy receive the limit as a prompt instruction,
so their limits are advisory.

`llm` replaces `ai` and its provider subcommands. Install `llm` and update callers
to use `--model provider/model`. Configuration now lives in `llm.config.json`;
set any previous Fireworks `env_file` again through `llm --configure`.

`push` selects its AI backend through `ai.model`, for example
`"codex/gpt-6-luna"` or `"claude/claude-haiku-5-5"`. Edit it with
`push --configure`, or override it for one invocation with
`push --model claude/claude-haiku-5-5`. `ai.enabled` controls whether commit
messages use AI by default; `--model` enables AI for that invocation.

Run the CLI checks without contacting providers:

```sh
python3 -m unittest discover -s tests
```
