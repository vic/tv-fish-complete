# tv-fish-complete

A fish shell Tab completer. It sends fish's own completion candidates to
[tv](https://github.com/alexpasmantier/television) as a fuzzy picker.

## What it does

When you press Tab, the widget:

1. Reads the current command line up to the cursor.
2. Asks fish for completions with `complete -C`.
3. If there is no candidate, does nothing.
4. If there is exactly one candidate, inserts it.
5. If there are several, opens `tv` inline. You filter and pick one.
6. Inserts the picked value at the cursor, keeping quotes and `~` correct.

Each candidate line keeps its description, aligned in columns. Only the
value before the first tab is inserted.

## Requirements

- fish (tested with 4.9.3)
- `tv` (television) on `PATH`
- `column` (util-linux or BSD) on `PATH`
- `seq` and `wc` on `PATH`

## Install

Copy the file into fish's config tree:

    $ mkdir -p ~/.config/fish/conf.d
    $ cp tv-complete.fish ~/.config/fish/conf.d/tv-complete.fish

The file runs `bind \t __tv_complete` when fish loads it. It must load at
shell start, so `conf.d/` is the right place. Putting it in `functions/`
does not work, because fish only loads functions there on first call.

Open a new shell, or run:

    $ source ~/.config/fish/conf.d/tv.fish

## Use

Type a partial command and press Tab:

    $ git ch<Tab>

- One match: it completes directly.
- Several matches: the `tv` picker opens with the command as its header.
  Type to filter, then press Tab to confirm the highlighted entry.
  Press Esc to cancel.

Quoting:

- Inside `'...'`, the chosen value is escaped for single quotes.
- Inside `"..."`, the value is wrapped in double quotes unless it already
  contains one.
- A leading `~` is kept as `~` after completion.

## Notes

- The widget binds Tab globally. Other fish Tab bindings are replaced.
- `env` and `sudo` prefixes are skipped, so `sudo git ch<Tab>` completes
  the `git` subcommand.
- The picker flags (`--select-1`, `--no-status-bar`, `--inline`) and the
  Tab keybinding are fixed in the source. Edit `tv-complete.fish` to change them.

