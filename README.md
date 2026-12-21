# open-class-roster

Manage enrollment and attendance by class code.

## Run and test

Use a clean checkout. CI runs the same commands.

```sh
python -m unittest -v
```

## Example

Run `python app.py` with Python 3.12 from a fresh working directory. Commands use shell-style quoting. Enter one per line.

`enroll CLASS ID | present CLASS ID | absent CLASS`

```text
enroll A x1
enroll A x2
present A x1
absent A
show
backup
quit
```

Expected last application result before show — `["x2"]`. Restart in the same folder to reopen `open-class-roster.json`. Use `backup` to replace the previous snapshot, then `restore` to replace current state with that snapshot. Restore only trusted local files.

## Limitations

One session per class. Use anonymous test identifiers only. One local writer. State and backup are plaintext. Keep private data and credentials out of both files.

[Contribute](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT](LICENSE)
