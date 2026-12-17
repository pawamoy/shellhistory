# Shell History

[![ci](https://github.com/pawamoy/shellhistory/workflows/ci/badge.svg)](https://github.com/pawamoy/shellhistory/actions?query=workflow%3Aci)
[![documentation](https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat)](https://pawamoy.github.io/shellhistory/)
[![pypi version](https://img.shields.io/pypi/v/shellhistory.svg)](https://pypi.org/project/shellhistory/)

Visualize your usage of Bash/Zsh through a web app thanks to Flask and Highcharts!

## Installation

```bash
pip install shellhistory
```

With [`uv`](https://docs.astral.sh/uv/):

pipx install --python python3.6 shellhistory
```

## Setup

`shellhistory` needs a lot of info to be able to display various charts.
The basic shell history is not enough. In order to generate the necessary
information, you have to enable the shell extension.

At shell startup, in `.bashrc` or `.zshrc`, put the following:

```bash
# only load it for interactive shells
if [[ $- == *i* ]] && command -v shellhistory-location &>/dev/null; then
    . $(shellhistory-location)
    shellhistory enable
fi
```

... and now use your shell normally!

If you want to stop `shellhistory`, simply run `shellhistory disable`.

**Note:** *for performance reasons, you can also use the static,
absolute path to the source file.
Indeed, calling `shellhistory-location` spawns a Python process
which can slow down your shell startup.
Get the path once with `shellhistory-location`, and use `. <ABS_PATH>`.
In my case it's `. ~/.local/pipx/venvs/shellhistory/lib/python3.6/site-packages/shellhistory/shellhistory.sh`.*

## Usage

Launch the web app with `shellhistory-web`.
Now go to [http://localhost:5000/](http://localhost:5000/) and enjoy!

You will need Internet connection since assets are not bundled.

### Filtering and splitting

Every chart is served by the same mechanism, so all of them take the same
query string. Pick one machine, or one terminal, or one project, and every
chart narrows to it; ask for a split, and it comes back as one series per
value of that dimension instead of one:

| Parameter | What it does |
| --- | --- |
| `split=host` | one series per machine — also `user`, `shell`, `level`, `status`, `type` |
| `split=env` | one series per place the shell was typed — also `terminal`, `editor`, `wm`, `multiplexer`, `location`, `display_manager`, `container` |
| `host=corsair` | keep only that value; works for every dimension above |
| `path=/home/me/dev/thing` | keep only the commands run under that directory |
| `cmd=git` | keep only the command lines starting with that |
| `since=2024-01-01`, `until=2024-12-31` | keep only that span |
| `granularity=day` | the bucket of the charts reported over time: `day`, `week`, `month`, `year` |
| `normalize=1` | report each series as a share of its own total, so a busy machine and a quiet one can be compared |

The same controls sit in a bar above every chart, so none of this has to be
typed by hand.

### What the environment charts know

The shell records the whole chain of processes above it, which turns out to
name the terminal emulator, the editor hosting that terminal, the window
manager, the display manager, the multiplexer, and whether an `sshd` sits in
between. None of that is stored a second time: a whole database holds only a
couple of thousand distinct ancestries, so they are read on the fly.

## Some technical info

### How it works

When you enter a command, `shellhistory` will compute values
*before* and *after* the command execution.
In Bash, it uses a trap on DEBUG and the PROMPT_COMMAND variable
(`man bash` for more information).
For Zsh, it uses the preexec_functions and precmd_functions arrays
(anyone knows where to find the official documentation for these?
Some information in `man zshmisc`).

Before the command is executed, we start a timer, compute the command type,
and store the current working directory and the command itself.

After the command has finished, we store the return code, and stop the timer.

### Storage

Records go straight into a SQLite database (`~/.shellhistory/db.sqlite3` by
default, `$SHELLHISTORY_DB` to override). At the end of each command the shell
spawns a small detached writer, `record.py`, which uses nothing but the standard
library and never makes the prompt wait on it.

### Secret scanning and redaction

Install [Gitleaks](https://github.com/gitleaks/gitleaks), then scan recorded
commands locally. Each finding shows the recorded command, its matching rules,
and the proposed redaction. Choose **apply** to use the proposal, **redact** to
write a replacement command, **keep** to record an intentional exception, or
**skip** to leave the command and its scan state unchanged:

```console
shellhistory secrets
```

Applied and kept choices are recorded in `secret_scans`, so a reviewed command
is not returned by later scans unless you use `--rescan`; skipped commands are
returned again. Close the web app and other processes holding the database open
before reviewing findings. To redact every finding without prompting:

```console
shellhistory secrets --apply
```

Commands are sent to Gitleaks in batches (500 by default). Provider-specific
Gitleaks rules are extended with rules for shell options, authorization headers,
credentials in URLs, and common short password options. A canary in every batch
makes the scan fail rather than silently marking rows clean when Gitleaks or its
configuration is broken.

Applied scans record each row as `clean`, `kept`, or `redacted` in `secret_scans`;
commands without a record are unscanned. Later scans skip recorded rows, so use
`shellhistory secrets --rescan` (or add `--apply`) after upgrading Gitleaks or
changing scanner rules. Redaction replaces only the extracted value with
`[REDACTED]`; if a finding cannot be mapped back to an exact value, the whole
command is redacted instead.

An applied scan enables SQLite secure deletion, vacuums the database, and
truncates its write-ahead log. Copies and backups made before the scan remain
sensitive, and detected credentials should still be rotated.

The schema has three tables. Everything that stays the same for the whole life
of a shell -- host, user, tty, shell, level and the process ancestry -- is
written once into `sessions`; `history` holds what changes per command (start,
stop, type, return code, working directory, the command itself) and points at
its session; `secret_scans` optionally records the latest scan state for a
history row. The ancestry string alone is a few hundred bytes and there are
only a couple of thousand distinct ones, so repeating it on every row used to
account for half the database file.

Values are passed to the writer as separate arguments and bound as query
parameters, so nothing in a command line can be mistaken for a field separator
or for SQL. That is why no encoding is needed: newlines, colons and quotes are
all stored verbatim.

SQLite is configured for many small concurrent writers -- WAL journaling so
writers do not block readers, and a busy timeout so a shell that loses the race
waits its turn instead of dropping the record. If the database cannot be written
at all, the record is appended to `~/.shellhistory/unrecorded.jsonl` rather than
lost.

#### Legacy text format

Earlier versions appended to a colon-delimited text file, base64-encoding the
paths and ancestry to protect the delimiter, with `;` prefixing continuation
lines of a multi-line command:

```
:start:stop:uuid:parents:host:user:tty:path:shell:level:type:code:command
```

`shellhistory-cli --import [FILE]` still reads that format, so archived history
files can be loaded. A database created by an older version is converted with
`shellhistory-cli --migrate`, which keeps the original alongside as a backup.
### How we get the values

Start and stop time are obtained with `date '+%s%N'`, return code is passed
directly with `$?`, working directory is obtained with `$PWD` and command
type with `type` for Bash and `whence` for Zsh.

Values for UUID, parents, hostname, and TTY are computed only once, when
`shellhistory.sh` is sourced. Indeed they do not change during usage of the current
shell process. Hostname and TTY are obtained through commands `hostname` and
`tty`. UUID is generated with command `uuidgen`. Also note that UUID
is exported in subshells so we know which shell is a subprocess of another, and
so we are able to group shell processes by "sessions", a session being an opened
terminal (be it a tab, window, pane or else). Parents are obtained with a
function that iteratively greps `ps` result with PIDs (see `shellhistory.sh`).

Values for user, shell, and level are simply obtained through environment
variables: `$USER`, `$SHELL` (though its use here is incorrect:
see [issue 24](https://github.com/pawamoy/shellhistory/issues/24)),
and `$SHLVL` (also see [issue 25](https://github.com/pawamoy/shellhistory/issues/25)).

The last command is obtained with the command `fc`.
Using `fc` allows `shellhistory` to have the same behavior as your history:
- if commands starting with spaces are ignored, they will be ignored
  in `shellhistory` as well.
- same for duplicates (entering `ls` two or more times
  saves only the first instance). Note however that if you type the same command
  as the previous one in an other terminal, it will still be appended,
  unless you manage to synchronize your history between terminals,
  which is another story.

Additionally, if you enter an empty line,
or hit Control-C before enter, nothing will be appended either.
The trick behind this is to check the command number in the current history
(see `shellhistory.sh` for technical details).

## Sponsors

<div id="premium-sponsors" style="text-align: center;">

<div id="bronze-sponsors"><b>Bronze sponsors</b><p>
<a href="https://www.nixtla.io/"><picture><source media="(prefers-color-scheme: light)" srcset="https://www.nixtla.io/img/logo/full-black.svg"><source media="(prefers-color-scheme: dark)" srcset="https://www.nixtla.io/img/logo/full-white.svg"><img alt="Nixtla" src="https://www.nixtla.io/img/logo/full-black.svg" style="height: 60px; "></picture></a><br>
</p></div>
</div>

---

<div id="sponsors"><p>
<a href="https://github.com/ofek"><img alt="ofek" src="https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/samuelcolvin"><img alt="samuelcolvin" src="https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/tlambert03"><img alt="tlambert03" src="https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ssbarnea"><img alt="ssbarnea" src="https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/femtomc"><img alt="femtomc" src="https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://raw.githubusercontent.com/tiangolo/fastapi/master/docs/en/docs/img/logo-margin/logo-teal.png" style="height: 200px; "></a>
<a href="https://github.com/cmarqu"><img alt="cmarqu" src="https://avatars.githubusercontent.com/u/360986?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/kolenaIO"><img alt="kolenaIO" src="https://avatars.githubusercontent.com/u/77010818?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ramnes"><img alt="ramnes" src="https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/machow"><img alt="machow" src="https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/BenHammersley"><img alt="BenHammersley" src="https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/trevorWieland"><img alt="trevorWieland" src="https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/MarcoGorelli"><img alt="MarcoGorelli" src="https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/analog-cbarber"><img alt="analog-cbarber" src="https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/rstudio-sponsorship"><img alt="rstudio-sponsorship" src="https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/butterlyn"><img alt="butterlyn" src="https://avatars.githubusercontent.com/u/53323535?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/livingbio"><img alt="livingbio" src="https://avatars.githubusercontent.com/u/10329983?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/NemetschekAllplan"><img alt="NemetschekAllplan" src="https://avatars.githubusercontent.com/u/912034?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/EricJayHartman"><img alt="EricJayHartman" src="https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/15r10nk"><img alt="15r10nk" src="https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/activeloopai"><img alt="activeloopai" src="https://avatars.githubusercontent.com/u/34816118?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/roboflow"><img alt="roboflow" src="https://avatars.githubusercontent.com/u/53104118?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/RapidataAI"><img alt="RapidataAI" src="https://avatars.githubusercontent.com/u/104209891?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/rodolphebarbanneau"><img alt="rodolphebarbanneau" src="https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/theSymbolSyndicate"><img alt="theSymbolSyndicate" src="https://avatars.githubusercontent.com/u/111542255?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/blakeNaccarato"><img alt="blakeNaccarato" src="https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/ChargeStorm"><img alt="ChargeStorm" src="https://avatars.githubusercontent.com/u/26000165?v=4" style="height: 32px; border-radius: 100%;"></a>
<a href="https://github.com/Cusp-AI"><img alt="Cusp-AI" src="https://avatars.githubusercontent.com/u/178170649?v=4" style="height: 32px; border-radius: 100%;"></a>
</p></div>

And 4 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*
