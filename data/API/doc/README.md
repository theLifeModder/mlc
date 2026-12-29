# Using dbapi

dbapi is a small file database for scripts and Python programs. It stores one
UTF-8 line per record and one file per table. You choose the field order,
field separator, defaults and relationships in a JSON schema. A query can
follow a book to its author or return the authors of all books on a shelf.

## Run from source

Use Python 3.9 or newer on Linux or macOS. The engine uses the standard
library, including Unix `fcntl` locks. The CLI also needs Click 8. Start in
the directory containing `db.py`. If Click is missing, the following creates
an isolated Python environment and installs the CLI dependency.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 db.py --help
bash test.sh
```

The test uses a temporary copy of the supplied library and prints `PASS`.
The dependency step only installs Click. Run dbapi directly as `python3 db.py`,
`./db.py` or `python3 -m db` from that directory. From the directory containing
a checkout named `dbapi`, use `python3 -m dbapi.db`. No system command is
installed by these steps. A separate shell-wrapper installer is planned.

## Try the CLI on disposable data

The [example schema](../example/schema.json) and [tables](../example/tables/)
are ready to copy. Run these blocks in one Bash session. The copy is yours
to edit, and repeating the setup gives you a fresh database.

```bash
export DBAPI_SCHEMA="$PWD/example/schema.json"
export DBAPI_DATA_DIR="$(mktemp -d)"
cp example/tables/*.db "$DBAPI_DATA_DIR/"
python3 db.py read authors
python3 db.py get books b1 author.name
python3 db.py query objects.shelves.s1.books.b1.authors.a1.name
```

Both lookups print `Sam Lee`. Add a second author, a book and a shelf.

```bash
python3 db.py add authors '{"id":"a2","name":"A. Kim"}'
printf '%s\n' '{"id":"b2","title":"Dunes","author":"a2","topics":["wind","sand"]}' |
    python3 db.py add books
python3 db.py add shelves '{"id":"s2","items":["b2","b1"]}'
python3 db.py query objects.shelves.s2.items.author.name
```

The final command prints `["A. Kim", "Sam Lee"]` in shelf order. Each
list reference adds one array level. The lookup `get books b2 author`
returns the stored ID `a2`. Adding `.name` follows it to the author record.

## Command reference

```text
python3 db.py [--data-dir DIR] [--schema FILE] COMMAND ...
```

| Command | Behavior |
| --- | --- |
| `add TABLE [RECORD]` | Append one JSON object from the argument or stdin. Success is silent. Duplicate IDs in the same table fail. |
| `read TABLE` | Emit one JSON object per line in file order. An empty table produces no output. |
| `get TABLE ID [PATH]` | Read a record, a field, or a dotted field path. The ID is a separate argument and may contain dots. |
| `query objects[.TYPE[.ID[.PATH]]]` | Read all tables, a collection, one record or a projection through related records. |

Put global options before the command. Explicit flags override
`DBAPI_DATA_DIR` and `DBAPI_SCHEMA`. The standalone checkout defaults to
`example/tables/` and `example/schema.json` beside the program. An embedded
copy can have different defaults. Always select both paths for real data
to avoid editing the example or another project's files.

`TABLE` accepts a filename or alias. Use aliases in dotted queries because
dots separate path components. `query objects` keys the result by filename.
A related alias can be followed by one of its member IDs. For example,
`objects.books.b1.authors.a1.name` checks that `a1` is the author of `b1`.
A field takes precedence over a related alias with the same name. Use the
field path to disambiguate multiple relationships to one table.

Strings print directly, including embedded newlines. Lists, records and
collections print as JSON. Check the exit status before consuming stdout.
Usage errors and data errors go to stderr and exit nonzero. The CLI provides
no update, delete, database initialization or SQL command at this version.

## Start a new project

Create the directory and each table file before the first write. This
example uses a new directory so it cannot replace existing data.

```bash
work=$(mktemp -d)
mkdir "$work/tables"
touch "$work/tables/notes.db"
cat > "$work/schema.json" <<'JSON'
{
  "delimiter": " <:_:> ",
  "tables": {
    "notes.db": {"id": "text", "title": "text", "tags": "list", "body": "prose"}
  },
  "aliases": {"notes": "notes.db"},
  "defaults": {"notes.db": {"title": "Untitled"}}
}
JSON
export DBAPI_SCHEMA="$work/schema.json"
export DBAPI_DATA_DIR="$work/tables"
python3 db.py add notes '{"id":"n1","tags":["draft","ideas"],"body":"First\nSecond"}'
python3 db.py get notes n1 body
cat "$DBAPI_DATA_DIR/notes.db"
```

The field lookup prints two lines. The file contains a single physical line.

```text
n1 <:_:> Untitled <:_:> :draft::ideas: <:_:> First\nSecond
```

Choose a persistent directory for your own database. Keep its schema with
your project and back up the data before changing layouts. Existing
records need migration if the separator, field order or types change.

### Schema rules

- `delimiter` is a required nonempty string without line breaks. Include
  any surrounding spaces exactly. The example separator is recommended for
  prose. Other separators can conflict with text, list or escape syntax.
- `tables` maps each filename to an ordered object of field names and
  types. Every table requires a nonempty `id` of type `text`. Unknown fields
  are rejected. Duplicate IDs are checked within a table.
- `aliases` maps a short type name to a filename. `defaults` maps filenames
  to field values. Missing lists default to empty and most missing scalar
  fields to empty strings. A `port` needs a valid value or schema default.
- `headers` optionally maps filenames to exact first-line examples to skip.
  The engine does not insert headers. Use plain filenames starting with an
  ASCII letter, digit or underscore. Subsequent characters may also include
  dots and hyphens. Table paths cannot be symlinks or contain directories.

| Type | JSON input and storage |
| --- | --- |
| `text` | A string without line breaks or the full field separator. |
| `prose` | A string that may span lines. JSON string escaping keeps it on one line. The literal `<:_:>` is escaped too. |
| `list` | A JSON array of strings. Stored as `:first::second:`, `:one:` or `::`. Items must be nonempty and cannot contain `::` or begin or end with a colon. The text restrictions also apply. |
| `ref:authors.db` | A single related ID stored as text. An empty string denotes an absent link. |
| `list:books.db` | An ordered list of related IDs. Both reference types use target filenames in the schema. |
| `port` | An integer or decimal string from 1 through 65535, returned as decimal text. |

References are checked when followed. Adding a row with a missing target
can succeed, and a later lookup can fail. Make sure the referenced rows
exist before relying on a query.

## Call the Python engine

Put a checkout named `dbapi` on the Python import path by running from
its parent directory. This example uses the exported paths from the
notes example. Use `pathlib.Path` objects and resolve aliases before
calling methods that take table filenames.

```python
import os
from pathlib import Path
from dbapi.database import Database

db = Database(Path(os.environ["DBAPI_DATA_DIR"]), Path(os.environ["DBAPI_SCHEMA"]))
table = db.resolve("notes")
db.add(table, {"id": "n2", "title": "Second note", "tags": ["draft"]})
with db.lock(False):
    print(db.get(table, "n2", "title"))
    print(db.query("objects.notes.n2.tags"))
    rows = list(db.read(table))
with db.lock(True):
    row = db.lookup(table, "n2")
    row["title"] = "Edited note"
    db.save_locked(table, row, replace=True)
```

`add` takes its own exclusive lock. Do not nest it inside `db.lock`.
`read` returns an iterator. Consume it inside the lock when related reads
must see one consistent state. `save_locked` expects a caller-held write
lock and a complete row. With `replace=True` it replaces a matching row
or inserts one if missing. A write replaces one whole table atomically.
There is no rollback across tables. Use small datasets on a local filesystem.
Store only data appropriate for plaintext files.

## Where your own code belongs

Standalone distributions include two empty directories. Git checkouts have
a `.gitkeep` marker in each so Git can preserve their paths.

| Directory | Put here |
| --- | --- |
| `project/bin/` | Your project's helper programs and Python helper modules, such as a migration specific to your records. |
| `project/scripts/` | Your project's supporting scripts, such as shell import jobs and application-specific tests. |

Call or import helpers explicitly from your project. Copying a file here
does not register a command or cause the database to run it. Keep these
files in the consuming project when updating dbapi. Never ship one
consumer's helper code to another in a generic distribution.

## Troubleshooting and development

| Symptom | Check |
| --- | --- |
| Missing directory or file | Verify both path options, then create the named directory and any missing table files. |
| Unknown table or relation | Check the filename, aliases, target column and case. Use `get` for dotted IDs. |
| Wrong number of fields | Inspect the reported line and compare its separator and order with the schema. |
| Ambiguous list item | Remove empty strings and reserved colon sequences, or use a different field type. |
| Import failure | Keep the source files together. Use the same Python interpreter that has Click installed for the CLI. |

The source tree still needs restructuring. The CLI and engine currently
live at the top level. The next development phase will address packaging
boundaries, schema setup and installer integration. See the
[implementation handoff and checklist](HANDOFF.md) before changing the layout.
