## Ground rules

- Be concise.
- Avoid adding purely explanatory code comments, but do not remove pre-existing ones.
- Avoid code comments that highlight or describe new or old code.
- Avoid long summaries of your work after doing it.
- Files often use curly quotes (‘ ’ “ ”) — never convert them to straight quotes, and when editing files containing them, maybe use `write_file` to rewrite the whole file rather than `edit_file`, to avoid fuzzy match failures.
- In a review, list topics with numbers.

## Python

- Use `uv run python` to run Python.
- If a project has a `tox.ini` file, use `tox` to run tests, selecting just one environment by default, like `tox -e py314-django61`.
- For sandboxed Python commands, set `UV_CACHE_DIR="$TMPDIR/uv-cache"` so `uv` does not use the shared cache.

## Git

- Run all Git commands with `git --no-pager`, including `git stash pop`.

## GitHub

- Run all `gh` commands with `GH_PAGER=cat`.

## Writing

- Avoid semicolons.
- Use few em dashes.
- Use the Oxford comma and Oxford spelling.
- Avoid mannered prose.

## Running commands

- Spread across multiple lines using line continuations like `&& \`.
- Spread code for `python` etc. across multiple lines too, using a heredoc or similar.
