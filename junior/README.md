# DevOps Engineer Homework

This starter contains three intentional issues. Allow approximately one hour
to troubleshoot them, verify your changes, and submit your work.

## Requirements

- Bash on Linux, macOS, WSL, or Git Bash on Windows.
- Git and a GitHub account with permission to run GitHub Actions.
- No cloud account, credentials, or additional packages are needed.

Run the commands below from the repository root in Bash.

## Task 1: Fix a failing script (15 minutes)

```bash
bash task-1-script/random-data.sh
```

Correct the failure and explain what the script is doing.

## Task 2: Resolve a configuration issue (15 minutes)

```bash
bash task-2-configuration/show-service.sh
```

This script runs from the repository root but fails from another directory.
Make it work regardless of the caller's working directory. Successful runs
must print `Service: sample-worker` and `Environment: test`.

To reproduce the other-directory behavior:

```bash
repo_root="$(pwd)"
(cd .. && bash "$repo_root/task-2-configuration/show-service.sh")
```

Also verify that a missing configuration produces a useful error and a nonzero
exit code. Restore the configuration after testing.

## Task 3: Repair the automated check (20 minutes)

Review `.github/workflows/check-scripts.yml` and the GitHub Actions logs.
Fix the workflow so both corrected scripts run successfully. Keep the push
and pull request triggers, and ensure a script failure fails the workflow.

## Submission (10 minutes)

- Create your own repository from this starter, or fork it if permitted.
- Make your fixes on a branch, commit and push them, and open a pull request
  against your repository's default branch. Leave it open for review.
- Add a short findings section to this README describing each issue, how you
  identified it, your fix, and the commands or checks used to verify it.
- Provide your repository URL, pull request URL, and a successful Actions run
  URL. For private repositories, grant reviewers access.
- Do not include credentials, secrets, or employer information.

Stop after approximately one hour. If anything remains unresolved, submit
your progress, what you tried, and what you would investigate next.

## Findings

I started with the workflow (Task 3), since CI couldn't check anything until
it pointed at the right scripts. Once that was fixed, checkout passed and the
next run surfaced the first real error, in the Task 1 step:

```
task-1-script/random-data.sh: line 10: echo Combined count: 28: command not found
Error: Process completed with exit code 127.
```

### Task 1: `random-data.sh`

The script makes 10 random bytes, base64-encodes them, and prints both
counts plus their sum.

That error above was sneaky. Line 10 looked fine, and even the log shows
what seems to be a normal space after `echo`. After debugging it for a bit I
wasn't sure this was being treated as a "space" anymore, so I checked the actual bytes with
`sed -n '10p' task-1-script/random-data.sh | xxd`. The gap was `e2 a0 80`,
an invisible Unicode Braille blank, so bash read `echo` and the text as one
command name.
After that, `ehho` on line 13 and `$bytes-base64` on line 12 were plain
typos.

With those fixed it ran, but the numbers were still off: I ran it a few times to be sure but byte count was usually 11 and only sometimes 10. The raw bytes were kept in a variable, which silently drops NUL bytes, and passed in with `<<<`, which adds a newline. Now `openssl rand` pipes straight into `base64`, only the text is stored, and the byte count comes from decoding it back into `wc -c`.

After that results were consistenly 10, 16 and 26.

### Task 2: `show-service.sh`

The script looked for `service.conf` in whatever directory you ran it from,
so it failed everywhere except inside `task-2-configuration/`, even from
`junior/`. It now finds its own folder through `${BASH_SOURCE[0]}` and loads
the config from there.

I checked it with the README's command from the parent directory and again
from `/`. Then I moved `service.conf` away: the script printed
`Error: configuration file not found: ...` and exited. I put the
file back afterwards.

### Task 3: `check-scripts.yml`

Three things kept the workflow from running:

- `actions/checkout@v9` doesn't exist. The latest major version is `v7`. This error was very clear in the CI.
- Both steps pointed at scripts that don't exist (`count-files.sh` and
  `check-service.sh`). I found these just by cross checking the file names to be sure.
- The second step had no `working-directory`, so it ran from the repo root. This came in last after testing for task 2.

I found these by comparing the workflow's paths with the repo and also checking the latest version of checkout, which pointed to 7 rather.
