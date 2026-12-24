![escalator](docs/banner.gif)

# escalator

Runs a coding task on a cheap model first. Your tests decide. If they still fail, a stronger model gets one try.

The number in the picture is the run with stand-in models in `test_escalates_on_red` (`tests/test_escalator.py`): two failed tries, one call to the strong model, tests pass.

Linux, Python 3.10+ and git. Apache-2.0.

## Try it

No model is needed: here the cheap model has no idea and the strong one is a shell command.

```
git clone https://github.com/decentralizeallengineering/escalator
export PATH="$PWD/escalator/bin:$PATH"
git init -b main demo && cd demo
echo old > a.txt && git add a.txt && git commit -m start
echo '- [ ] T1: Change the word old to new (files: a.txt)' > tasks.md
cat > escalator.json <<'END'
{"gate_cmd": "grep -q new a.txt",
 "draft":  {"cmd": "echo no idea"},
 "review": {"cmd": "echo OK"},
 "fix":    {"cmd": "echo new > a.txt"}}
END
escalate T1
git show esc/t1
```

## How it works

1. A local model drafts a patch for one task row, as SEARCH/REPLACE edit blocks applied in a throwaway git worktree.
2. Your gate command (tests) runs, and a diff rule check refuses protected paths and oversized diffs.
3. A cheap reviewer reads the diff and answers `OK` or `REJECT: reason`.
4. Failures are fed back to the draft model for a few tries. If it is still red, a stronger model fixes it once.
5. Only a green, reviewed result is committed, on a branch `esc/<id>`. Nothing is pushed or merged: you land it.

Task text is passed to every model as quoted data, not as instructions.

## When to use something else

- [swarmboard](https://github.com/decentralizeallengineering/swarmboard): when your agents edit files themselves, tasks depend on each other, or all results must land on one branch. Take escalator when the cheap model can only answer with text, and you want one branch per task.
- [aider](https://aider.chat): when you sit at the keyboard. It applies the same kind of edit blocks in a session with you.

## Configure

Write a task file first; the default name is `tasks.md`. Then copy `escalator.example.json` to `escalator.json` (or `~/.config/escalator/config.json`, or set `ESCALATOR_CONFIG`).
Each model is a "stage": either `{"url": ".../v1", "model": "name", "api_key_env": "VAR"}` for any OpenAI-compatible server, or
`{"cmd": "shell command"}` that gets the prompt on stdin and prints the reply (the `fix` command runs inside the worktree and may edit files
directly, like an agent CLI; `$ESCALATOR_WORKTREE` is set). Other keys: `repo`, `base_branch`, `gate_cmd`, `protected` globs, `max_diff_lines`, `tries`, `rules`.

The task file (`tasks`) is plain markdown or JSON, see `tasks.example.md` and `tasks.example.json`. Each task has an `id` column or key,
the task `text`, optional `files` to edit (otherwise the file hitting most keywords is used), optional `status` (`closed` rows are skipped).

## Commands

```
escalate T1                       # one task: draft, gate, review, fix on red; prints a JSON result line
escalate-batch 3 --dry-run        # list the open tasks
escalate-batch 3 --limit 10       # run them 3 at a time (draft and review only; add --fix to allow the strong model)
```

Each task is worked on alone, so two branches of one batch can still conflict when you merge them.
`escalate-batch` records `results.tsv` in the project's folder under `logs`, skips finished tasks, and supports `--shard k/n` for several lanes.

## Limits

- Models and tests run with your rights. A worktree is not a sandbox.
- Files that your tests write are not committed. Files that the `fix` command leaves behind are, unless `.gitignore` names them.

## Also here

| folder | what it does |
|---|---|
| [`qsum`](qsum) | The local model also reads long logs for you: it copies the important lines. With `--verify` every quoted line is checked against the input. |

## Tests

`python3 -m unittest discover -s tests` runs the whole pipeline in a temporary repo with shell-command stub models.

## License

Apache-2.0, see `LICENSE` and `NOTICE`.
