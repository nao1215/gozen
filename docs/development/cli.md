# CLI developer notes

The CLI is the single `gozen` binary ([ADR 0016](../decisions/0016-single-cli.md)). Installation, requirements, conventions (GNU options, exit status), and every command with its options are described for users on the site: [Commands](https://nao1215.github.io/gozen/commands/). The options follow [ADR 0018](../decisions/0018-gnu-options-and-help.md), and the command tree and the diagnostic codes [ADR 0024](../decisions/0024-command-tree-and-diagnostic-codes.md). The production-support commands are in [Production tools](production-tools.md).

## Commands

The tree lives in `cmd/gozen/main.go` (`tree`): a group holds commands, a leaf runs. The help pages are `groups` and `pages` in `cmd/gozen/help.go`, keyed by the command path. `run` shares its options and help groups with the internal player entry in `internal/screen/play/entry.go`; it requires a directory operand instead of `--dir`. `prompt` registers its operation through `internal/promptgen/command.New`; the root parses its flags once. `mosaic` and `models` register operations through `internal/mosaic/command.New`. The root parses once; help describes those same registered flags without loading inputs.

| Group | Commands | What they share |
| --- | --- | --- |
| `new` | (a leaf) | create a game directory from a template |
| `run` | (a leaf) | play a game directory; `--dev` enables author tools |
| `check` | (a leaf) `--only structure\|layout`, `--format text\|json\|jsonl` | the game directory |
| `sim` | `battle`, `dive`, `floors`, `design`, `campaign`, `routes`, `breed`, `script`, `batch` | play by the rules without a window |
| `trace`, `notes` | (leaves) | inspect traces and F9 notes |
| `capture` | (a leaf) | PNG/GIF jobs in one graphics loop |
| `book` | (a leaf) | |
| `export` | (a leaf) | create a desktop or web package with a prebuilt runtime |
| `release`, `trial` | (leaves) | create a new output tree |
| `prompt`, `mosaic`, `models`, `faces`, `puppet` | direct operations and their specialized actions | pictures; cgo, ONNX Runtime and models for mosaic inference and faces |
| `theme` | `add`, `list` | bundled dungeon themes |
| `version`, `help` | | `gozen help` takes the words of a path, or a code |

An old name (`curve`, `memos`, `art`, ...) is an unknown command; no alias table is kept.

## Diagnostic codes

A diagnostic can end with a code, `[GZN1101]`; `gozen check --format json` carries it in each diagnostic as `code`. The first digit is the exit value, the next two the family:

| Family | Exit | What to fix |
| --- | --- | --- |
| `GZN01xx`, `GZN02xx` | 0 | warnings of check; warnings of a measurement or a record |
| `GZN11xx` to `GZN19xx` | 1 | the definitions, fonts, simulation, traces, output paths, capture, packaging, art tools, I/O |
| `GZN21xx` to `GZN25xx` | 2 | the command shape, a value, a combination, a named path or ID, help |

The registry is `internal/base/diag`: `register` is the only way to make a code and needs a summary, a detail and a fix. Rules:

- One code per fix, not per call site. Reword a message freely; never renumber a code.
- `cliio.Invalid(code, …)` is an argument error (exit 2); `code.Errorf(…)` or `code.Wrap(err)` marks a failure (exit 1); a definitions check passes the code to `errorf` or `warnf`.
- After adding or changing an entry, run `go run ./internal/dev/errgen` to rewrite `website/content/errors.md`. The tests of `internal/base/diag` fail when the page is stale, when a code is not raised from non-test code, when its first digit disagrees with its package, and when no scenario of `e2e/atago` asserts it with the matching `exit_code` (a code that needs cgo, a display or the network is listed in `untested` with the reason).
- `gozen help GZN1101` prints the entry.

When testing, run the built binary directly. The exit status of `go run` itself can differ from the CLI's exit status, so the E2E does not use it.

Every `--help` has the same shape: the name, a one-line description and the version on line 1; `[Usage]` and a description; `[Commands]` (for the top level, the groups, `prompt` and `mosaic`); `[Examples]` that really work; `[Options]` grouped by kind; notes, where `Requirements:` is written once on the top page, on a group page for what its commands share, and on a leaf only when it differs; and finally the links Documentation, Report an issue and GitHub Sponsors. The examples are written with `e2e/atago/fixtures/game` (troop `lesson`, dungeon `grotto`) as `game`. Help does not require any of the prerequisites. A neutral example of the configuration is `e2e/atago/fixtures/game/{trial,designeval}.yaml`.

## E2E

The latest atago release is used.

```sh
go install github.com/nao1215/atago@latest
make e2e
# Only on Linux with a display environment prepared
xvfb-run --auto-servernum --error-file=/dev/stderr make e2e-graphics
```

atago itself can need a newer Go toolchain than Gozen. When installing, enable Go's automatic toolchain selection or use stable. The lower bound of Gozen does not change.

On Windows PowerShell, the normal E2E runs with the following steps. The cgo build that includes inference needs a [C compiler](https://nao1215.github.io/gozen/production-tools/). Checks without inference can run after setting `$env:CGO_ENABLED = '0'` first.

```powershell
New-Item -ItemType Directory -Force bin, build/atago | Out-Null
go build -trimpath -buildvcs=false -ldflags=-compressdwarf=false -o bin/gozen.exe ./cmd/gozen
if ($LASTEXITCODE -ne 0) { throw "gozen build failed" }
$env:PATH = (Join-Path $PWD bin) + [IO.Path]::PathSeparator + $env:PATH
Push-Location build/atago
try {
    atago run --ci --parallel 4 --skip-tag graphics,web ../../e2e/atago
    if ($LASTEXITCODE -ne 0) { throw "CLI E2E failed" }
} finally { Pop-Location }
```

The normal specs do not depend on a shell. For every `gozen` subcommand they check the form of help, GNU-style options, exit status, stdout/stderr, determinism, whether anything is written, generated files and protection against overwriting. The capture specs with the `graphics` tag run separately. The capture specs run the actual CLI with multiple jobs, PNG/GIF outputs and failure recovery. Capture does not launch a child game process.

For macOS, the direct steps are the same build command without `.exe`, `bin` added to PATH, and the same atago command run from `build/atago`. The cli-e2e job of CI runs the same steps on Windows and macOS; a local Linux run does not confirm them. For the check before publication, follow the [release checklist](release-checklist.md).

`make e2e-web` builds the common WASM runtime and runs the browser export
scenario with Chrome, Python 3 and `go-licenses`. It checks a choice, a save,
a page reload and a second save under a subdirectory URL. The ordinary CLI
suite excludes `web`; the Website and Release Smoke workflows run it separately.

## Structured result migration

[ADR 0042](../decisions/0042-command-and-output-contract.md) defines the target
command and output contracts. The shared I/O and argument errors now live in
`internal/base/cliio`; protected output paths remain in `cmd/internal/cli`.
`cliio.Report.Finish` handles exit values and fatal diagnostics. A failed stdout
or stderr write exits 1, including when reporting invalid arguments. A failed
result already written to stdout uses `cliio.ErrReported` to avoid a duplicate
diagnostic.

`new`, `check`, `export`, `capture`, `trace`, `theme list`, `help`, `prompt`, `prompt lint`, `models list`, `models fetch`, `mosaic` and its subcommands, and the `sim` commands other than `sim script` and `sim batch` support `--format text|json|jsonl`; `book` adds `markdown`. JSON emits one
version-1 envelope with `command`, `status` and `data`. JSONL theme lists emit
ordered `item` records and one terminal `summary`; creation emits one summary.
Both machine formats send fatal diagnostics to stderr as JSONL, preserving the
existing GZN codes and exit values. Other commands retain their documented
formats until their migration batch; do not assume the new envelope everywhere.

`sim batch` always emits JSONL: a version-1 `item` per case, with the case's
`exit`, `stdout` and `stderr` inside `data`, followed by a `summary` with
`succeeded` and `failed` counts. A failed case does not stop later cases;
any failed case makes the batch exit 1. Fatal input or processing errors go
to stderr and may prevent the terminal summary.

The real-binary contracts live in `e2e/atago/new.atago.yaml`,
`e2e/atago/theme.atago.yaml` and the existing `errors.atago.yaml`. They cover
argument order, a leading-dash directory, format framing, structured diagnostics,
creation, validation and overwrite refusal. `internal/base/diag/usage_test.go` checks
both textual assertions and JSON `$.code` matchers against each code's exit value.
The registry and existing code meanings are unchanged.

## Capture comparison

`gozen capture GAME --config captures.yaml --out current --against previous`
compares jobs by ID with `previous/shots.json`. The output directory must be new.
Without `--against`, no images are decoded for comparison and no screen structure
is serialized. With it, each successful shot retains the last sampled stage-3
`screen` structure; an older capture without this field still supports pixels.

`shots.json` remains an array. Comparison rows add `changed`, `change`
(`unchanged`, `changed`, `new`, `removed`), `diff_pixels`, `diff_ratio`, and
`diff_bbox` (`[x,y,width,height]`, or null for no changed pixels). Pixel equality
uses decoded premultiplied RGBA bytes. Size-only regions count as different.
GIFs compare each full frame in order; counts and ratios span all frame pixels,
while the box and `<id>.diff.png` highlight are their spatial union. Frame count,
delay or loop changes also set `animation_changed`. No tolerance or quality
threshold is applied. Capture-generated full-frame GIFs are supported. Before
decoding, comparison rejects GIFs exceeding 300 frames, 921600 pixels per frame
or 64 Mi pixels in total, matching the capture generation budgets.

When both shots have structure, `structure_diff` lists texts and controls added,
removed or changed. Exact matches are paired first, then remaining entries at
the same rectangle are paired as changes. This is a geometric correspondence,
not a persistent UI identity. GIF structure describes its last sampled frame.
A first comparison against an older output establishes structure for the next run.

New and removed jobs are changed rows. Removed jobs have `status: "removed"`
and do not count as failed or successful captures. `--only` compares the selected
set, so omitted previous jobs appear removed. Previously removed rows are ignored
on the next comparison. Missing or invalid previous manifests/images are I/O or
processing failures, not image differences.

The HTML shows changed rows first, with copied previous images, current images
and pink highlights; unchanged rows are collapsed. Copies keep the report portable.
Text stdout prints counts; JSON/JSONL summaries add `comparison` with `changed`
(including new/removed), `unchanged`, `new`, and `removed`. Capture failures retain
their existing exit behavior; any number of differences alone still exits zero.
