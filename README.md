![escalator](docs/banner.webp)

# escalator

**Pay for the strong model only when the cheap one failed.** A local model drafts the patch, your tests decide, a stronger model fixes what is still red.

[![tests](https://img.shields.io/github/actions/workflow/status/decentralizeallengineering/escalator/tests.yml?label=tests&labelColor=000000)](https://github.com/decentralizeallengineering/escalator/actions) [![release](https://img.shields.io/github/v/release/decentralizeallengineering/escalator?color=f0dfae&labelColor=000000)](https://github.com/decentralizeallengineering/escalator/releases) [![python](https://img.shields.io/badge/python-3.9%2B-f0dfae?labelColor=000000)](https://github.com/decentralizeallengineering/escalator#readme) [![license](https://img.shields.io/badge/license-Apache--2.0-f0dfae?labelColor=000000)](LICENSE)

![A cheap model fails the tests twice, a strong model is called once and passes](docs/result.png)

## How it works

1. A local model drafts a patch for one task row, as SEARCH/REPLACE edit blocks applied in a throwaway git worktree.
2. Your gate command (tests) runs, and a diff rule check refuses protected paths and oversized diffs.
3. A cheap reviewer reads the diff and answers `OK` or `REJECT: reason`.
4. Failures are fed back to the draft model for a few tries. If it is still red, a stronger model fixes it once.
5. Only a green, reviewed result is committed, on a branch `esc/<id>`. Nothing is pushed or merged: you land it.

Task text is passed to every model as quoted data, not as instructions.

## Install

Python 3.9+ and git. Put `bin/` on your `PATH` (the scripts find `lib/` next to them).

## Configure

Copy `escalator.example.json` to `escalator.json` (or `~/.config/escalator/config.json`, or set `ESCALATOR_CONFIG`).
Each model is a "stage": either `{"url": ".../v1", "model": "name", "api_key_env": "VAR"}` for any OpenAI-compatible server, or
`{"cmd": "shell command"}` that gets the prompt on stdin and prints the reply (the `fix` command runs inside the worktree and may edit files
directly, like an agent CLI; `$ESCALATOR_WORKTREE` is set). Other keys: `repo`, `base_branch`, `gate_cmd`, `protected` globs, `max_diff_lines`, `tries`, `rules`.

The task file (`tasks`) is plain markdown or JSON, see `tasks.example.md` and `tasks.example.json`: an `id` column or key,
the task `text`, optional `files` to edit (otherwise the file hitting most keywords is used), optional `status` (`closed` rows are skipped).

## Example

```
escalate T1                       # one task: draft, gate, review, fix on red; prints a JSON result line
escalate-batch 3 --dry-run        # list the open tasks
escalate-batch 3 --limit 10       # run them 3 at a time (draft and review only; add --fix to allow the strong model)
```

`escalate-batch` records `results.tsv` in the log directory, skips finished tasks, and supports `--shard k/n` for several lanes.

## Also here

| folder | what it does |
|---|---|
| [`qsum`](qsum) | The local model also reads long logs for you: it copies the important lines, and every quoted line is checked against the input. |

## Tests

`python3 -m unittest discover -s tests` runs the whole pipeline in a temporary repo with shell-command stub models.

## License

Apache-2.0, see `LICENSE` and `NOTICE`.
