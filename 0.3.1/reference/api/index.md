# shellhistory

Shell History package.

Visualize your usage of Bash/Zsh through a web app thanks to Flask and Highcharts!

Functions:

- **`get_parser`** –

  Return the CLI argument parser.
- **`import_legacy`** –

  Import a legacy text history file into the database.
- **`location`** –

  Print the path of the shell script to source.
- **`main`** –

  Run the main program.
- **`migrate`** –

  Convert a legacy single-table database to the sessions + history split.
- **`web`** –

  Run the web application.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## import\_legacy

```
import_legacy(path: str | None = None) -> int
```

Import a legacy text history file into the database.

Parameters:

- ### **`path`**

  (`str | None`, default: `None` ) –

  The file to import. Defaults to `$SHELLHISTORY_FILE`.

Returns:

- `int` –

  An exit code.

## location

```
location() -> int
```

Print the path of the shell script to source.

Returns:

- `int` –

  An exit code.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `shellhistory` or `python -m shellhistory`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.

## migrate

```
migrate() -> int
```

Convert a legacy single-table database to the sessions + history split.

Returns:

- `int` –

  An exit code.

## web

```
web() -> int
```

Run the web application.

Returns:

- `int` –

  An exit code.
