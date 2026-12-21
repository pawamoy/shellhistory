# Shell History

[![ci](<https://github.com/pawamoy/shellhistory/workflows/ci/badge.svg>)](<https://github.com/pawamoy/shellhistory/actions?query=workflow%3Aci>) [![documentation](<https://img.shields.io/badge/docs-zensical-FF9100.svg?style=flat>)](<https://pawamoy.github.io/shellhistory/>) [![pypi version](<https://img.shields.io/pypi/v/shellhistory.svg>)](<https://pypi.org/project/shellhistory/>)

Visualize your usage of Bash/Zsh through a web app thanks to Flask and Highcharts!

## Installation

```
pip install shellhistory
```

With [`uv`](<https://docs.astral.sh/uv/>):

pipx install --python python3.6 shellhistory

````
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
````

... and now use your shell normally!

If you want to stop `shellhistory`, simply run `shellhistory disable`.

**Note:** *for performance reasons, you can also use the static, absolute path to the source file. Indeed, calling `shellhistory-location` spawns a Python process which can slow down your shell startup. Get the path once with `shellhistory-location`, and use `. <ABS_PATH>`. In my case it's `. ~/.local/pipx/venvs/shellhistory/lib/python3.6/site-packages/shellhistory/shellhistory.sh`.*

## Usage

Launch the web app with `shellhistory-web`. Now go to [http://localhost:5000/](<http://localhost:5000/>) and enjoy!

You will need Internet connection since assets are not bundled.

### Filtering and splitting

Every chart is served by the same mechanism, so all of them take the same query string. Pick one machine, or one terminal, or one project, and every chart narrows to it; ask for a split, and it comes back as one series per value of that dimension instead of one:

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

The same controls sit in a bar above every chart, so none of this has to be typed by hand.

### What the environment charts know

The shell records the whole chain of processes above it, which turns out to name the terminal emulator, the editor hosting that terminal, the window manager, the display manager, the multiplexer, and whether an `sshd` sits in between. None of that is stored a second time: a whole database holds only a couple of thousand distinct ancestries, so they are read on the fly.

## Some technical info

### How it works

When you enter a command, `shellhistory` will compute values *before* and *after* the command execution. In Bash, it uses a trap on DEBUG and the PROMPT\_COMMAND variable (`man bash` for more information). For Zsh, it uses the preexec\_functions and precmd\_functions arrays (anyone knows where to find the official documentation for these? Some information in `man zshmisc`).

Before the command is executed, we start a timer, compute the command type, and store the current working directory and the command itself.

After the command has finished, we store the return code, and stop the timer.

### Storage

Records go straight into a SQLite database (`~/.shellhistory/db.sqlite3` by default, `$SHELLHISTORY_DB` to override). At the end of each command the shell spawns a small detached writer, `record.py`, which uses nothing but the standard library and never makes the prompt wait on it.

### Secret scanning and redaction

Install [Gitleaks](<https://github.com/gitleaks/gitleaks>), then scan recorded commands locally. Each finding shows the recorded command, its matching rules, and the proposed redaction. Choose **apply** to use the proposal, **redact** to write a replacement command, **keep** to record an intentional exception, or **skip** to leave the command and its scan state unchanged:

```
shellhistory secrets
```

Applied and kept choices are recorded in `secret_scans`, so a reviewed command is not returned by later scans unless you use `--rescan`; skipped commands are returned again. Close the web app and other processes holding the database open before reviewing findings. To redact every finding without prompting:

```
shellhistory secrets --apply
```

Commands are sent to Gitleaks in batches (500 by default). Provider-specific Gitleaks rules are extended with rules for shell options, authorization headers, credentials in URLs, and common short password options. A canary in every batch makes the scan fail rather than silently marking rows clean when Gitleaks or its configuration is broken.

Applied scans record each row as `clean`, `kept`, or `redacted` in `secret_scans`; commands without a record are unscanned. Later scans skip recorded rows, so use `shellhistory secrets --rescan` (or add `--apply`) after upgrading Gitleaks or changing scanner rules. Redaction replaces only the extracted value with `[REDACTED]`; if a finding cannot be mapped back to an exact value, the whole command is redacted instead.

An applied scan enables SQLite secure deletion, vacuums the database, and truncates its write-ahead log. Copies and backups made before the scan remain sensitive, and detected credentials should still be rotated.

The schema has three tables. Everything that stays the same for the whole life of a shell -- host, user, tty, shell, level and the process ancestry -- is written once into `sessions`; `history` holds what changes per command (start, stop, type, return code, working directory, the command itself) and points at its session; `secret_scans` optionally records the latest scan state for a history row. The ancestry string alone is a few hundred bytes and there are only a couple of thousand distinct ones, so repeating it on every row used to account for half the database file.

Values are passed to the writer as separate arguments and bound as query parameters, so nothing in a command line can be mistaken for a field separator or for SQL. That is why no encoding is needed: newlines, colons and quotes are all stored verbatim.

SQLite is configured for many small concurrent writers -- WAL journaling so writers do not block readers, and a busy timeout so a shell that loses the race waits its turn instead of dropping the record. If the database cannot be written at all, the record is appended to `~/.shellhistory/unrecorded.jsonl` rather than lost.

#### Legacy text format

Earlier versions appended to a colon-delimited text file, base64-encoding the paths and ancestry to protect the delimiter, with `;` prefixing continuation lines of a multi-line command:

```
:start:stop:uuid:parents:host:user:tty:path:shell:level:type:code:command
```

`shellhistory-cli --import [FILE]` still reads that format, so archived history files can be loaded. A database created by an older version is converted with `shellhistory-cli --migrate`, which keeps the original alongside as a backup.

### How we get the values

Start and stop time are obtained with `date '+%s%N'`, return code is passed directly with `$?`, working directory is obtained with `$PWD` and command type with `type` for Bash and `whence` for Zsh.

Values for UUID, parents, hostname, and TTY are computed only once, when `shellhistory.sh` is sourced. Indeed they do not change during usage of the current shell process. Hostname and TTY are obtained through commands `hostname` and `tty`. UUID is generated with command `uuidgen`. Also note that UUID is exported in subshells so we know which shell is a subprocess of another, and so we are able to group shell processes by "sessions", a session being an opened terminal (be it a tab, window, pane or else). Parents are obtained with a function that iteratively greps `ps` result with PIDs (see `shellhistory.sh`).

Values for user, shell, and level are simply obtained through environment variables: `$USER`, `$SHELL` (though its use here is incorrect: see [issue 24](<https://github.com/pawamoy/shellhistory/issues/24>)), and `$SHLVL` (also see [issue 25](<https://github.com/pawamoy/shellhistory/issues/25>)).

The last command is obtained with the command `fc`. Using `fc` allows `shellhistory` to have the same behavior as your history: - if commands starting with spaces are ignored, they will be ignored in `shellhistory` as well. - same for duplicates (entering `ls` two or more times saves only the first instance). Note however that if you type the same command as the previous one in an other terminal, it will still be appended, unless you manage to synchronize your history between terminals, which is another story.

Additionally, if you enter an empty line, or hit Control-C before enter, nothing will be appended either. The trick behind this is to check the command number in the current history (see `shellhistory.sh` for technical details).

## Sponsors

**Bronze sponsors**

[![Nixtla](<https://www.nixtla.io/img/logo/full-black.svg>)](<https://www.nixtla.io/>)

---

[![tiangolo](<https://avatars.githubusercontent.com/u/1326112?u=cb5d06e73a9e1998141b1641aa88e443c6717651&v=4>)](<https://github.com/tiangolo>) [![kolenaIO](<https://avatars.githubusercontent.com/u/77010818?v=4>)](<https://github.com/kolenaIO>) [![rstudio-sponsorship](<https://avatars.githubusercontent.com/u/58949051?u=0c471515dd18111be30dfb7669ed5e778970959b&v=4>)](<https://github.com/rstudio-sponsorship>) [![BenHammersley](<https://avatars.githubusercontent.com/u/99436?u=4499a7b507541045222ee28ae122dbe3c8d08ab5&v=4>)](<https://github.com/BenHammersley>) [![samuelcolvin](<https://avatars.githubusercontent.com/u/4039449?u=42eb3b833047c8c4b4f647a031eaef148c16d93f&v=4>)](<https://github.com/samuelcolvin>) [![machow](<https://avatars.githubusercontent.com/u/2574498?u=c41e3d2f758a05102d8075e38d67b9c17d4189d7&v=4>)](<https://github.com/machow>) [![analog-cbarber](<https://avatars.githubusercontent.com/u/7408243?u=fe0e7bf2882d1c9c901a341c2502e1518466527a&v=4>)](<https://github.com/analog-cbarber>) [![trevorWieland](<https://avatars.githubusercontent.com/u/28811461?u=74cc0e3756c1d4e3d66b5c396e1d131ea8a10472&v=4>)](<https://github.com/trevorWieland>) [![femtomc](<https://avatars.githubusercontent.com/u/34410036?u=f13a71daf2a9f0d2da189beaa94250daa629e2d8&v=4>)](<https://github.com/femtomc>) [![butterlyn](<https://avatars.githubusercontent.com/u/53323535?v=4>)](<https://github.com/butterlyn>) [![livingbio](<https://avatars.githubusercontent.com/u/10329983?v=4>)](<https://github.com/livingbio>) [![NemetschekAllplan](<https://avatars.githubusercontent.com/u/912034?v=4>)](<https://github.com/NemetschekAllplan>) [![15r10nk](<https://avatars.githubusercontent.com/u/44680962?u=f04826446ff165742efa81e314bd03bf1724d50e&v=4>)](<https://github.com/15r10nk>) [![rodolphebarbanneau](<https://avatars.githubusercontent.com/u/46493454?u=6c405452a40c231cdf0b68e97544e07ee956a733&v=4>)](<https://github.com/rodolphebarbanneau>) [![RapidataAI](<https://avatars.githubusercontent.com/u/104209891?v=4>)](<https://github.com/RapidataAI>) [![theSymbolSyndicate](<https://avatars.githubusercontent.com/u/111542255?v=4>)](<https://github.com/theSymbolSyndicate>) [![cmarqu](<https://avatars.githubusercontent.com/u/360986?v=4>)](<https://github.com/cmarqu>) [![ChargeStorm](<https://avatars.githubusercontent.com/u/26000165?v=4>)](<https://github.com/ChargeStorm>) [![charmed-kubernetes](<https://github.com/charmed-kubernetes.png>)](<https://github.com/charmed-kubernetes>) [![canonical](<https://github.com/canonical.png>)](<https://github.com/canonical>) [![roboflow](<https://avatars.githubusercontent.com/u/53104118?v=4>)](<https://github.com/roboflow>) [![Cusp-AI](<https://avatars.githubusercontent.com/u/178170649?v=4>)](<https://github.com/Cusp-AI>) [![ofek](<https://avatars.githubusercontent.com/u/9677399?u=386c330f212ce467ce7119d9615c75d0e9b9f1ce&v=4>)](<https://github.com/ofek>) [![activeloopai](<https://avatars.githubusercontent.com/u/34816118?v=4>)](<https://github.com/activeloopai>) [![MarcoGorelli](<https://avatars.githubusercontent.com/u/33491632?u=7de3a749cac76a60baca9777baf71d043a4f884d&v=4>)](<https://github.com/MarcoGorelli>) [![ssbarnea](<https://avatars.githubusercontent.com/u/102495?u=c7bd9ddf127785286fc939dd18cb02db0a453bce&v=4>)](<https://github.com/ssbarnea>) [![ramnes](<https://avatars.githubusercontent.com/u/835072?u=3fca03c3ba0051e2eb652b1def2188a94d1e1dc2&v=4>)](<https://github.com/ramnes>) [![getsentry](<https://github.com/getsentry.png>)](<https://github.com/getsentry>) [![tlambert03](<https://avatars.githubusercontent.com/u/1609449?u=922abf0524b47739b37095e553c99488814b05db&v=4>)](<https://github.com/tlambert03>) [![EricJayHartman](<https://avatars.githubusercontent.com/u/9259499?u=7e58cc7ec0cd3e85b27aec33656aa0f6612706dd&v=4>)](<https://github.com/EricJayHartman>) [![square](<https://github.com/square.png>)](<https://github.com/square>) [![blakeNaccarato](<https://avatars.githubusercontent.com/u/20692450?u=bb919218be30cfa994514f4cf39bb2f7cf952df4&v=4>)](<https://github.com/blakeNaccarato>) [![block](<https://github.com/block.png>)](<https://github.com/block>) [![doublegate](<https://github.com/doublegate.png>)](<https://github.com/doublegate>) [![tiendil](<https://github.com/tiendil.png>)](<https://github.com/tiendil>) [![bsoyka](<https://github.com/bsoyka.png>)](<https://github.com/bsoyka>)

And 4 more private sponsors.

### Past sponsors

[![pydantic](<https://avatars.githubusercontent.com/u/110818415?v=4>)](<https://github.com/pydantic>) [![Quansight-Labs](<https://avatars.githubusercontent.com/u/42948208?v=4>)](<https://github.com/Quansight-Labs>) [![squidfunk](<https://avatars.githubusercontent.com/u/932156?u=0253600adee0250b25f0cca6681da25e839197b3&v=4>)](<https://github.com/squidfunk>) [![logfire](<https://avatars.githubusercontent.com/u/54740855?v=4>)](<https://github.com/logfire>) [![siemens](<https://avatars.githubusercontent.com/u/624020?v=4>)](<https://github.com/siemens>) [![github](<https://avatars.githubusercontent.com/u/9919?v=4>)](<https://github.com/github>) [![schlich](<https://avatars.githubusercontent.com/u/21191435?u=6f1240adb68f21614d809ae52d66509f46b1e877&v=4>)](<https://github.com/schlich>) [![strawberry-graphql](<https://avatars.githubusercontent.com/u/48071860?v=4>)](<https://github.com/strawberry-graphql>) [![willmcgugan](<https://avatars.githubusercontent.com/u/554369?u=1c943ad52c5b7eb8b04a217c69c1f43eeb7c915c&v=4>)](<https://github.com/willmcgugan>) [![medecau](<https://avatars.githubusercontent.com/u/59870?u=f9341c95adaba780828162fd4c7442357ecfcefa&v=4>)](<https://github.com/medecau>) [![okio-ai](<https://avatars.githubusercontent.com/u/126168518?v=4>)](<https://github.com/okio-ai>) [![laenan8466](<https://avatars.githubusercontent.com/u/21331242?v=4>)](<https://github.com/laenan8466>) [![OdinManiac](<https://avatars.githubusercontent.com/u/22727172?u=36ab20970f7f52ae8e7eb67b7fcf491fee01ac22&v=4>)](<https://github.com/OdinManiac>) [![cmclaughlin](<https://avatars.githubusercontent.com/u/1061109?u=ddf6eec0edd2d11c980f8c3aa96e3d044d4e0468&v=4>)](<https://github.com/cmclaughlin>) [![blaisep](<https://avatars.githubusercontent.com/u/254456?u=97d584b7c0a6faf583aa59975df4f993f671d121&v=4>)](<https://github.com/blaisep>) [![cdwilson](<https://avatars.githubusercontent.com/u/14631?v=4>)](<https://github.com/cdwilson>) [![Alphadelta14](<https://avatars.githubusercontent.com/u/480845?u=31105ab93bb57b93246c9f34a7cb5b7206cc3753&v=4>)](<https://github.com/Alphadelta14>) [![leodevian](<https://avatars.githubusercontent.com/u/167141781?v=4>)](<https://github.com/leodevian>) [![lovelydinosaur](<https://avatars.githubusercontent.com/u/647359?u=e576143c4bc15fc44c9bf42f04ff92f4fdc5955f&v=4>)](<https://github.com/lovelydinosaur>) [![wrath-codes](<https://avatars.githubusercontent.com/u/90050913?u=bef82e844613b6ccb314960aea632482e7726e80&v=4>)](<https://github.com/wrath-codes>) [![wu-vincent](<https://avatars.githubusercontent.com/u/8433134?u=6c5797ac4f8b471c720bdc5567ead61a29c4f4f6&v=4>)](<https://github.com/wu-vincent>) [![NyckelAI](<https://avatars.githubusercontent.com/u/78180924?v=4>)](<https://github.com/NyckelAI>) [![matankley](<https://avatars.githubusercontent.com/u/69151308?u=1e60a6427a3d3a3deb34b2f558c8baa42b1a8d68&v=4>)](<https://github.com/matankley>) [![axgkl](<https://avatars.githubusercontent.com/u/9989548?u=72369271dc6c959ac4b6fa433b12184a852a750f&v=4>)](<https://github.com/axgkl>) [![SuperCowPowers](<https://avatars.githubusercontent.com/u/6900187?v=4>)](<https://github.com/SuperCowPowers>) [![ipseitas](<https://avatars.githubusercontent.com/u/171422617?u=3d2af8f411cd195660140279be305d22b7980243&v=4>)](<https://github.com/ipseitas>) [![plotly](<https://avatars.githubusercontent.com/u/5997976?v=4>)](<https://github.com/plotly>) [![cs01](<https://avatars.githubusercontent.com/u/5715368?u=fa936e2b6e847041f343c83d2a7617c94ddc14c7&v=4>)](<https://github.com/cs01>) [![KC3ZVD](<https://avatars.githubusercontent.com/u/182820472?v=4>)](<https://github.com/KC3ZVD>) [![loopj](<https://avatars.githubusercontent.com/u/104009?u=da80977f49379090c2cc4fc906e8b2bae8442475&v=4>)](<https://github.com/loopj>) [![mmacy](<https://avatars.githubusercontent.com/u/13394541?u=249831ba65120ef578c4c94749a08830d4eece5e&v=4>)](<https://github.com/mmacy>) [![chrieke](<https://avatars.githubusercontent.com/u/12833517?u=83e50879588e6ee792bd4783cd12b89bbcbe2c0b&v=4>)](<https://github.com/chrieke>) [![squashed-migrations](<https://avatars.githubusercontent.com/u/78602249?v=4>)](<https://github.com/squashed-migrations>) [![patrick91](<https://avatars.githubusercontent.com/u/667029?u=e35958a75ac1f99c81b4bc99e22db8cd665ae7f0&v=4>)](<https://github.com/patrick91>) [![Investigamer](<https://avatars.githubusercontent.com/u/92750180?u=3fbd2ac0f30e2e27f36a02c82bc9b70594db5741&v=4>)](<https://github.com/Investigamer>) [![PGijsbers](<https://avatars.githubusercontent.com/u/15890747?u=196ad33413bb6ac3f04a1e0c51a3afd57ff625d1&v=4>)](<https://github.com/PGijsbers>) [![ma7dev](<https://avatars.githubusercontent.com/u/17136125?u=2612961eeb65d8d06125af49b27ee191a2c03d26&v=4>)](<https://github.com/ma7dev>) [![EvieePy](<https://avatars.githubusercontent.com/u/29671945?u=d4e0dbe6baacabc42d08c8d53a85b0ac0f15fb65&v=4>)](<https://github.com/EvieePy>) [![RafaelWO](<https://avatars.githubusercontent.com/u/38643099?u=56c676f024667ee416dc8b1cdf0c2611b9dc994f&v=4>)](<https://github.com/RafaelWO>) [![gamer-6969](<https://avatars.githubusercontent.com/u/78274246?v=4>)](<https://github.com/gamer-6969>) [![jonghwanhyeon](<https://avatars.githubusercontent.com/u/1588996?u=dc49a5d887be7132111b6ca3d847eff0c4c05e8a&v=4>)](<https://github.com/jonghwanhyeon>) [![karolzlot](<https://avatars.githubusercontent.com/u/11590960?v=4>)](<https://github.com/karolzlot>) [![KyleKing](<https://avatars.githubusercontent.com/u/3784339?u=59f8cc4f32bd1a7975775b985e3bee10bfc009d4&v=4>)](<https://github.com/KyleKing>) [![mqje](<https://avatars.githubusercontent.com/u/26004843?v=4>)](<https://github.com/mqje>) [![tarsil](<https://avatars.githubusercontent.com/u/11027931?u=854cfdb91508a0663fea4dfddefa31a451cac2aa&v=4>)](<https://github.com/tarsil>) [![Mai0313](<https://avatars.githubusercontent.com/u/21039366?u=289566de49000eb197676adebe4a8d49a3d2b29b&v=4>)](<https://github.com/Mai0313>) [![EdDanileyko](<https://avatars.githubusercontent.com/u/22099635?u=4adcc37fa34581a147ea00036201850ebf2a7ad6&v=4>)](<https://github.com/EdDanileyko>) [![yourkin](<https://avatars.githubusercontent.com/u/178984?u=b43a7e5f8818f7d9083d3b110118d9c27d48a794&v=4>)](<https://github.com/yourkin>) [![bskinn](<https://github.com/bskinn.png>)](<https://github.com/bskinn>) [![mega-jpg](<https://github.com/mega-jpg.png>)](<https://github.com/mega-jpg>) [![niccokunzmann](<https://github.com/niccokunzmann.png>)](<https://github.com/niccokunzmann>) [![vinogradovkonst](<https://github.com/vinogradovkonst.png>)](<https://github.com/vinogradovkonst>) [![ragingenby](<https://github.com/ragingenby.png>)](<https://github.com/ragingenby>) [![ozeranskii](<https://github.com/ozeranskii.png>)](<https://github.com/ozeranskii>) [![xerrion](<https://github.com/xerrion.png>)](<https://github.com/xerrion>) [![dabrowski-adam](<https://github.com/dabrowski-adam.png>)](<https://github.com/dabrowski-adam>) [![matias-ceau](<https://github.com/matias-ceau.png>)](<https://github.com/matias-ceau>) [![brittek](<https://github.com/brittek.png>)](<https://github.com/brittek>) [![carterperez-dev](<https://github.com/carterperez-dev.png>)](<https://github.com/carterperez-dev>) [![Kaveesha-Induwara](<https://avatars.githubusercontent.com/u/72741520?u=a96adc5e2a5b9b4b8800bb707f10ae5f2a9b7c4a&v=4>)](<https://github.com/Kaveesha-Induwara>)

And 22 more private sponsors.

*All my sponsors are displayed here. Their interest in this specific project may vary.*
