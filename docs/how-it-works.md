# How ask-quota works

This page explains how rows are ranked, where each window starts and how far to
trust the numbers. For installation and everyday use, see the
[README](../README.md).

## Ranking

Tokens do not all cost the same, so rows are ranked by a weight taken from
published price ratios. Relative to one input token, a cache read counts for
0.1, a cache write for 1.25 and an output token for 5.

The weight ranks rows; it does not price them. It ignores price differences
between models.

SHARE is a row's part of the total weight across every session in the window.
QUOTA is SHARE multiplied by the officially reported percentage used. It is a
proportion, not a measurement: usage from outside this machine is included in
the official percentage but not in SHARE, so QUOTA is too high when you also
work elsewhere.

## Where a window starts

The first line of every report names the origin of the boundary:

| Origin | Meaning |
|---|---|
| `official` | The API supplied the boundary and the percentage used. |
| `inferred` | The 5-hour block was worked out from local messages. |
| `rolling` | A plain span back from now: always for `30d`, and for `week` when there is no official boundary. |

Without an official boundary, `ask-quota` assumes a 5-hour block opens on a
message and closes five hours later. The current block therefore starts at the
first message after the previous one closed. In one comparison with a live
window, this landed within nine minutes.

Only `inferred` is a guess. The `30d` window has no official equivalent, so it
never has a QUOTA column.

## Why the answer is cached

The quota endpoint is rate limited, and a limited request means falling back to
a guess. The answer is kept for five minutes in `~/.cache/ask-quota`, so several
runs in a row cost one request. The file contains no credentials.

## Reproducible releases

Released binaries are static. Running `make dist` at the same tag with the
pinned Go version produces the same bytes as the published release.
