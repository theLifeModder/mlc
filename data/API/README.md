# dbapi

Use dbapi to store ordered records in text files and follow references across
tables from Bash or Python. Each project supplies a JSON schema and its own
data directory. The CLI requires Python 3.9+ and Click 8 on Linux or macOS.

From the directory containing `db.py`, try a read-only query on the example
library. It prints `Sam Lee`.

```bash
python3 db.py --schema example/schema.json --data-dir example/tables \
    query objects.shelves.s1.books.b1.authors.a1.name
```

Read the **[user guide](doc/README.md)** for dependency setup, all four
commands, schema design, Python examples, and troubleshooting. Run
`bash test.sh` for an isolated smoke test.

Put your project's helper programs in `project/bin/` and supporting scripts
in `project/scripts/`. Standalone distributions ship both directories empty.
The source layout still needs restructuring. The [maintainer handoff](doc/HANDOFF.md)
records the current implementation and the remaining work.
