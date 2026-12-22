# ask-quota

See which tasks consumed your Claude Code quota.

Quota tools give you a single number, such as `58% used`. `ask-quota` reads the
Claude Code transcripts on your machine and breaks that number down by session
or by project:

```
$ ask-quota week --group-by project
window week: since 2026-08-09T12:59:59+07:00 (official, 58% used)
SHARE  QUOTA  OUT   CACHE_W  CACHE_R  PROJECT                TASK
22.9%  13.3%  500k  3.4M     188.7M   shop/feat-checkout     6 sessions
17.1%  9.9%   460k  2.2M     141.1M   shop/feat-dashboard    6 sessions
10.1%  5.8%   217k  1.0M     89.1M    api/feat-dashboard     4 sessions
8.7%   5.1%   189k  779k     78.3M    shop/hotfix-booking    1 session
8.3%   4.8%   165k  621k     76.7M    shop/fix-admin         4 sessions
```

Here, one project used an estimated 13 of the 58 points consumed that week. (Project
names are changed.)

**It only sees this machine.** Work done on another machine, in the web app or
by cloud agents uses the same quota but does not appear in the report.

## Install

Linux is the supported platform. The binary has no runtime dependencies.

Download the latest release (for ARM, replace `amd64` with `arm64`):

```sh
curl -fLO https://github.com/dendydandees/ask-quota/releases/latest/download/ask-quota-linux-amd64
curl -fLO https://github.com/dendydandees/ask-quota/releases/latest/download/checksums.txt
sha256sum -c checksums.txt --ignore-missing
install -Dm755 ask-quota-linux-amd64 ~/.local/bin/ask-quota
```

Or install with Go. Use 1.26.12 or newer, because older toolchains build known
TLS vulnerabilities into the binary:

```sh
go install github.com/dendydandees/ask-quota/cmd/ask-quota@latest
```

## Use

```sh
ask-quota                             # top 5 sessions of the current 5-hour block
ask-quota week                        # the current 7-day window
ask-quota 30d --top all               # everything from the last 30 days
ask-quota week --group-by project     # merge sessions that ran in the same directory
ask-quota --json | jq                 # machine-readable
```

Run `ask-quota --help` for every flag. `make install` from a clone also installs
the man page.

## Read the report

- **SHARE** is the row's percentage of all local usage in the window. Only the
  top rows are shown, so they usually add up to less than 100%.
- **QUOTA** estimates how many points of your real quota the row used. It
  appears only when the official percentage is available.
- **OUT**, **CACHE_W** and **CACHE_R** are output, cache-write and cache-read
  tokens.

If QUOTA is missing from a `5h` or `week` report, the reason is printed on
stderr. For an expired sign-in, run `claude` once to renew it. `30d` never has a
QUOTA column.

[How ask-quota works](docs/how-it-works.md) explains the ranking and where each
window starts.

## Before you share or automate

- **Reports contain your prompts.** The default view shows the start of each
  session's first prompt, and `--json` adds the transcript path.
- **An empty window prints a sentence, not JSON,** even with `--json`. The exit
  code is still 0.
- **Transcripts are read only from `~/.claude/projects`.** `CLAUDE_CONFIG_DIR`
  changes where the sign-in is read, not where transcripts are read.

## Privacy

Transcripts never leave your machine. The only network request asks
`api.anthropic.com` for your quota, using the token Claude Code already stores.
The token is never changed or logged, and the answer is cached for five minutes.

To make no network requests, set `ASK_QUOTA_OFFLINE=1`. You lose the QUOTA
column and the official window boundaries.

## Develop

```sh
make build    # writes dist/ask-quota
make test
make lint
make audit    # checks for known vulnerabilities
```

CI also fails if a third-party module is added. Changes are listed in the
[changelog](CHANGELOG.md).

## License

[MIT](LICENSE)
