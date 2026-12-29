# dbapi maintainer handoff

## Start here

Read [the user guide](README.md) and run `bash test.sh` before making
changes. Work from the directory containing `db.py`. The independent
repository is `theLifeModder/dbapi` on GitHub. Its first standalone release
is tagged `v-0.2.0-independence`. The tag records the separation point.
Keep it on that commit when later releases are made.

The original consumer is MLC, a model launcher and server manager.
The parent repository is `theLifeModder/mlc`, formerly `mlc-cli`. It keeps an
embedded copy. Changes in one repository do not automatically reach the
other. Check which checkout you are in before editing, testing or pushing.

| Check | Standalone dbapi | Embedded application copy |
| --- | --- | --- |
| Data and schema defaults | `example/tables/` and `example/schema.json` | Application tables and its own `schema.json` |
| CLI settings | `DBAPI_DATA_DIR` and `DBAPI_SCHEMA` | Same options plus legacy `MLC_DATA_DIR` and `MLC_SCHEMA` |
| Project helpers | Two directories with only checkout markers | Launcher program in `project/bin/` and integration checks in `project/scripts/` |
| Validation | `bash test.sh` and the guide examples | Also run `bash project/scripts/test-launchers.sh` and the parent suites |
| Dependencies | Python 3.9+, Unix locking, Click 8 for the CLI | The parent has extra runtime dependencies unrelated to dbapi |

For a fresh checkout, use `python3 -m venv .venv`, activate that environment
and run `python3 -m pip install -r requirements.txt` if Click is absent.
This installs a dependency. Installing the project with `pip install .` is
outside the current design. Do not block work on creating a pip package.

## Intent and constraints

The owner needs one reusable dependency for several unrelated projects.
An agent should be able to start with the guide and a fresh directory,
create its own schema, exercise the CLI and use the Python engine without
learning anything about another application. Keep the storage format
easy to inspect with ordinary shell tools. Retain fixed field order and
one line per record. A table is a file. List items share one column. A
relationship is an ID or an ordered list of IDs, never executable code.

The owner reserves `project/bin/` for consumer-specific programs and
modules and `project/scripts/` for consumer-specific scripts. Do not put
application behavior in shared codecs or ship those helpers with stock
dbapi. A project can explicitly import and call the helpers it owns.
There is no runtime plugin scanner. Never execute arbitrary programs
named by a schema or database row.

Prefer small modules organized by responsibility. Keep command parsing,
data operations, and project orchestration separate. Use Python for the
engine and CLI and Bash for shell workflows where useful. The owner
expects informative Git subjects, bodies explaining behavior and tests,
small checkpoints, and regular pushes to the authorized repository.
Maintain this document and the user guide as decisions change. Keep
consumer-specific edits and shared dbapi changes in separate commits.

## How this repository was built

Before extraction the database code lived at `data/API` in MLC. The parent
was inspected from its first commit forward. Five earlier commits touched
that subtree. These are original **parent** short IDs for archaeology.
Their child IDs differ because the trees are rooted here and the messages
are scoped to the database.

| Parent commit | Database change |
| --- | --- |
| `b56f910` | Initial Click commands, fixed-order layouts, schema, reference traversal, dependency file, tests and guide. |
| `59dcbe9` | Removed executable bits from the CLI and test script. Preserve this mode-only change in history. |
| `00e9ef6` | Split the engine into `database.py`, added package import support, directory locking and atomic replacement, and restored executable bits. |
| `5dc4993` | Replaced a deprecated Click stdin helper with `sys.stdin.read()`. |
| `ec92ceb` | Added a scalar model reference, port field, multiline prose, legacy launcher migration, a new table and related tests. |

The preparation commits introduced the project directories and moved
the launcher helper. Its addition and the deletion of the old copy were
committed separately. The smoke suite became independent of the original
tables. The original integration test remains with the embedding project.
The guide and this handoff were prepared before extraction. Changes confined
to parent documentation and parent tests have no place in the child history.

The child timeline was filtered to this directory with `git subtree split`.
Historical messages describing unrelated parent features were rewritten on
the child line. Author identity, dates, file contents and modes are retained.
Check the original subtree tree ID against the corresponding child commit
tree ID when auditing a historical snapshot. Only the independence commit
needs to differ from the last embedded tree. Old snapshots intentionally
show the application-specific code that existed at the time. The release
removes those helpers and the application schema from the distribution,
detaches the startup and write hooks, and selects the example by default.
Do not copy the parent's Git metadata, workflow files, credentials, runtime
data or unrelated commits into this repository.

## Source map

| Path | Responsibility |
| --- | --- |
| `db.py` | Executable Python entry point, Click grammar, input decoding, stdout encoding and top-level errors. |
| `database.py` | Schema loading, filename safety, table iteration, locking, insertion, replacement, relationships, query traversal. |
| `storage.py` | `Layout` for one table, field kinds, defaults, escape rules and validation. |
| `__init__.py` | Marks the directory as a Python package. No public re-exports or initialization side effects. |
| `requirements.txt` | Pins the CLI to the Click 8 major series. No engine dependencies outside the standard library. |
| `example/schema.json` | Portable three-table sample. Use it as a template, never as a restriction on table names. |
| `example/tables/` | Small fictional UTF-8 inputs for the guide and smoke suite. Treat them as fixtures. |
| `test.sh` | Isolated command tests plus a Python engine check against another schema. |
| `README.md` and `doc/README.md` | Short entry point and complete user guide. Both must work from a clone without the original consumer. |
| `project/bin/` and `project/scripts/` | Reserved consumer workspaces. Git needs a placeholder in each directory. |
| `.gitattributes` | Omits `.gitkeep` markers from Git archives while retaining directory entries. |

### Command flow

1. From a shell use `python3 db.py`. From the checkout root `python3 -m db`
   also works. From the parent of a checkout named `dbapi` use
   `python3 -m dbapi.db`. A Python module must be importable in that
   interpreter for `-m` to work. A bare package without `__main__.py`
   does not supply a `python3 -m dbapi` command.
2. Click parses global options before subcommands. Explicit flags win over
   environment variables, which win over defaults based on `__file__`.
   Both paths must already exist and be of the right kind. The selected
   directory determines every table location. The schema is independent
   of the data path. Use both flags in automation to avoid inherited settings.
3. `cli` constructs `Database(data_dir, schema)` and passes it through the
   Click context. `add` consumes one JSON object from an argument or all
   stdin. It does not implement JSON Lines ingestion. `read` emits one JSON
   object per row. `get` takes a table, separate ID and optional field path.
   `query` takes one path beginning with `objects`.
4. `output` prints strings directly. Other values use `json.dumps` with
   Unicode output and strict nonfinite-number handling. A record with
   multiline prose remains one JSON line, but printing just that string can
   span terminal lines. Successful `add` prints nothing.
5. The script wrapper converts `ValueError` and `OSError` into short error
   messages on stderr with a nonzero status. Click handles usage errors.
   Engine callers receive exceptions directly. Schema validation is partial.
   Missing keys, inconsistent defaults and values of wrong container types
   can produce uncaught exceptions. Preserve diagnostic context when
   hardening it. Do not silently replace unreadable data with empty files.

### Python API and lock ownership

`Database` takes two `Path` objects, the table directory and schema file.
The constructor reads JSON once, builds one `Layout` per table and keeps
aliases. Create a new instance after schema edits. Do not use a second
database instance to acquire nested locks on the same directory.

| Call | Contract |
| --- | --- |
| `resolve(name)` | Return the configured filename for an alias or filename. Use this before APIs taking canonical table names. |
| `open_table_path(name)` | Validate the basename and return a path. Existing symbolic links and nonregular files are rejected. This does not create the file or authorize arbitrary names. |
| `lock(write)` | Context manager. Pass `False` for a shared lock and `True` for an exclusive lock. It closes the directory descriptor on exit. |
| `read(table)` | Yield decoded records in file order. Exhaust the iterator inside the appropriate lock for a consistent operation. |
| `lookup(table, key)` | Scan for one ID and raise if absent. |
| `related(target, ids)` | Scan once, index the requested targets and emit the original ID order, including repeats. Missing targets raise. Empty input returns an empty list. |
| `follow(table, record, parts)` | Recursive traversal over a list of remaining path components. Use `get` or `query` for ordinary callers. |
| `get(table, key, path)` | Use a canonical filename, ID and string or `None`. A falsey path returns the full record. |
| `query(path)` | Resolve aliases and traverse from the `objects` root. Returns native Python objects. |
| `add(table, obj)` | Take the exclusive directory lock and insert one row. Do not call under another lock on this directory. |
| `save_locked(table, obj, replace=False)` | Caller must already own the exclusive lock. Default insert rejects an existing ID. Replacement is an upsert of a complete record. Omitted fields take defaults. |
| `replace_lines(path, lines)` | Internal writer. Never pass unchecked external paths to it. |

`fcntl.flock` locks the directory's stable inode since replacing a table
changes its inode. The lock is advisory. A different process writing by
hand can ignore it. `read`, `lookup`, `get` and `query` do not acquire shared
locks automatically. The CLI currently uses those reads without a
multi-table snapshot. A single atomic replacement avoids exposing a
partially rewritten file. A reader walking multiple tables can still see
different generations. Wrap related Python reads in `with db.lock(False)`.
Use `with db.lock(True)` for read-modify-write, keeping all slow operations
outside it. Locking serializes cooperating writers. It supplies no rollback.

`save_locked` encodes the incoming row, reads the table in memory, scans
existing records for malformed lines and duplicate target IDs, preserves
headers and unrelated lines and appends or replaces. It handles a missing
final newline. `replace_lines` creates a temporary file in the same directory,
copies the old permission bits, flushes and fsyncs the file and calls
`os.replace`. Cleanup attempts to remove the temporary file on failure.
The directory itself is not fsynced. Do not promise crash-proof durability,
preservation of ownership or ACLs, or transactions across files. There
are no indexes. Reads generally scan a file and writes rewrite a table.
Use trusted local storage with small datasets and appropriate permissions.

### Schema and on-disk contract

- `delimiter` must be nonempty and contain no CR or LF. Whitespace is
  significant. The conventional separator is ` <:_:> `, including both
  spaces. Every physical row has the same number of fields in schema order.
  Field names come from ordered JSON object keys. Reformatters that sort
  keys can change the on-disk meaning.
- Each table's `id` must be `text`. Row IDs are nonempty strings, unique
  within a table on insertion. Missing text usually becomes empty text.
  Missing lists become empty arrays. The optional `defaults` object is keyed
  first by filename and then by field name. Required information beyond
  ID and type validation belongs to the consuming application.
- `headers` lists exact optional first-line examples indexed by filename.
  A matching first physical line is skipped. Blank lines are skipped.
  A later copy of the header is data and may be invalid. Row errors include
  file and one-based line number. Incompatible schema edits need migrations.
- `Layout.pack` validates values. `encode` rejects unknown fields and
  ambiguous field boundaries. `decode` splits on the delimiter, checks
  column count and restores each field's type. Text excludes raw newlines
  and the full delimiter. List items also exclude empty strings, `::` and
  leading or trailing colons. A single internal colon is fine.
  Sample encodings are `::`, `:one:` and `:one::two:`.
- `prose` uses JSON string escapes without outer quotes. It also escapes
  the initial less-than sign in `<:_:>`. That literal remains in the codec.
  Other separators embedded in prose may be rejected by the boundary
  check. Do not claim all separators round-trip arbitrary prose.
- `port` accepts a decimal integer or string in 1–65535 and returns
  normalized text. A missing value needs a default or it fails validation.
  The embedded launcher's automatic assignment is a separate project rule.
- `ref:FILE` stores one ID. The encoder accepts a string or a dictionary
  containing exactly `$ref` and `id` with the expected target. The decoder
  returns a string. `list:FILE` stores a list of IDs. All targets must
  exist in the schema. Referential integrity is checked on traversal,
  not when adding records. No cascading edits or deletions are implemented.
- The CLI command `get books b1 author` returns `a1`. Adding `.name`
  resolves a scalar target. `objects.shelves.s1.items.author.name` is a
  projection across a list and then a scalar reference. Repeated list
  references nest arrays. An empty list gives no related records.
  Traversing through an empty single ID raises an error.
- `objects` yields a dictionary keyed by filenames. `objects.books`
  returns a collection. `objects.books.b1` returns a record. The alias
  form `objects.shelves.s1.books.b1.authors.a1.name` checks membership
  at each step. A related alias at the end returns a collection. Field
  names win over aliases. If two columns target the same table, the
  alias chooses the first matching column. Prefer explicit field paths
  for unambiguous traversal. Dots in IDs require `get` with a separate ID.

### Application-specific history and compatibility

The original schema described two option tables, two endpoint tables,
launchers, launcher groups and servers. The model catalog later became
the eighth table. Each option row is an ID followed by **one** list of
option strings. Launcher rows originally had nine columns. The migration
adds port and model ID, preserves explicit ports from recognized command
descriptors, assigns available numbers in table order for other rows,
updates the optional header and writes the validated replacement atomically.
It never executes the stored command. The application also keeps a
separate link to its model metadata and handles loading that information.

In the embedded copy `project/bin/launchers.py` owns `command_port`,
`next_port`, `with_port` and `upgrade`. Startup can migrate the launcher file
and create the model table. Default port assignment starts at 8080 or
11434 for the two backend families. The helper only assigns defaults for
its launcher table. `project/scripts/test-launchers.sh` covers the specific
format, aliases, arguments, launcher records and related lookups. Those
behaviors, files and original defaults are absent from the stock release.
Do not import them into the standalone engine to fix an integration test.
Bring generic fixes back to the consumer deliberately, retaining its local
helpers, entry points and schema. Do not overwrite a consumer's database.

## What still needs doing

### Overview of the pre-split audit

A clean extraction verified arbitrary table names, custom separators,
ordered fields, lists, scalar and list references, nested queries, prose,
direct Python imports and an independent CLI. A library with authors,
titles and collections worked without the original application. The
default read failed because it expected an adjacent table directory.
The original smoke script failed copying absent application files. A
write to a new schema failed until its table was created. A non-launcher
table with a `port` field unexpectedly received 8080. The CLI and engine
were usable with manual configuration, but the old README and defaults
were tied to one application. `pip install .` also failed because there
was no build metadata. The owner has since specified a different installer.

The independence milestone addresses the distribution boundary. The
larger source restructure and feature work belong to the next dbapi
conversation. Completed tasks below describe that milestone. Recheck
them against a clean checkout of the tag before changing the program.

### Separation checklist

- [x] Keep the whole database-specific timeline, including the permissions
  change. Filter the path prefix and exclude all parent-only commits.
- [x] Commit creation and deletion of the relocated launcher helper
  separately and keep parent-only edits outside the child timeline.
- [x] Keep the original consumer's programs in `project/bin/` and its
  helper scripts in `project/scripts/`. Leave both empty in release archives.
- [x] Remove the automatic launcher migration, command inspection and
  implicit port assignment from the independent engine. Retain them only
  in the consumer integration.
- [x] Replace the application schema and neighboring table dependency
  with a portable example. Support a supplied schema and data directory.
- [x] Introduce `DBAPI_SCHEMA` and `DBAPI_DATA_DIR`. Keep legacy variables
  in the embedded edition only.
- [x] Replace external test fixtures with an isolated example, test both
  reference types, and check the Python engine against an unrelated schema.
- [x] Write independent setup, CLI, file format, schema and Python instructions.
  Point the repository README to the full guide and maintainer notes.

### Next work, in suggested order

1. **Restructure the source without breaking callers.**
   - [ ] Inventory actual downstream import paths, CLI commands and current
     flags. Capture compatibility tests before moving modules.
   - [ ] Decide a stable package layout for the engine, codec, CLI,
     schemas, tests and examples. Keep the reserved project directories.
   - [ ] Agree on a module entry point for `python3 -m …` and preserve the
     existing `db.py` invocation or provide an explicit transition.
   - [ ] Keep CLI argument parsing out of the engine and move any remaining
     consumer policy to explicit integration hooks owned by the consumer.
   - [ ] Update imports, paths and the two READMEs together. Test from an
     unrelated working directory, a path containing spaces and a fresh clone.
2. **Complete generic schema support.**
   - [ ] Review whether `port` should stay as an optional reusable validator.
     Ensure ordinary consumer fields never receive launcher defaults.
   - [ ] Replace literal prose separator handling with a documented,
     backward-compatible scheme. Test CR, LF, quotes, backslashes, Unicode,
     the default separator, arbitrary separators and reserved list syntax.
   - [ ] Validate schema containers, aliases, types, target names, headers,
     defaults and conflicting definitions with actionable errors.
   - [ ] Define how to handle multiple links to the same target, empty scalar
     references, dotted keys, missing targets and duplicate IDs in hand-edited
     files. Keep field paths and member paths covered by regression tests.
   - [ ] Move the original application's schema outside the shared source
     boundary in its own integration change if the consumer still vendors it.
     Update every consumer path, documentation link and fixture together.
3. **Initialize a database safely.**
   - [ ] Design an explicit initialization operation that reads a schema,
     creates the data directory and missing tables, and handles optional
     headers. No `init` command exists today.
   - [ ] Validate all names before writing. Reject paths escaping the data
     directory and unsafe symlinks. Keep existing files, permissions and
     data intact. Re-running initialization must be harmless.
   - [ ] Test empty, partially populated, malformed, read-only, concurrent
     and interrupted setup. Document migration separately from creation.
4. **Strengthen the standalone test suite.**
   - [ ] Add an independent Python test suite alongside the Bash checks.
     Cover both CLI and engine with fresh temporary directories.
   - [ ] Exercise simultaneous readers and writers, atomic replacement
     failures, missing final newlines, invalid rows, permission preservation
     and cleanup after errors. Decide when CLI reads should take shared locks.
   - [ ] Check packaged archives, empty project directories, executable
     bits, Python versions and actual macOS behavior. Windows requires
     a separate locking and file replacement strategy.
   - [ ] Add CI using only standalone fixtures. Keep downstream application
     tests out of the standalone distribution.
5. **Integrate the owner's installer when its interface exists.**
   - [ ] The original audit suggested `pyproject.toml` and a `dbapi` command.
     The owner superseded pip installation with a separate installer named
     `pybinst` or `binstall`. Keep optional tooling metadata separate from
     the installation decision. Avoid claiming a published package exists.
   - [ ] Agree on the module and command mapping. The installer should write
     a shell wrapper in the active shell's bin directory. The last installer
     argument supplies the command name. The wrapper selects the right
     Python module from options and arguments and forwards arguments intact.
   - [ ] Specify how the wrapper finds a relocated project on the same
     filesystem, handles duplicate names and selects a trusted interpreter.
     Test spaces, shell metacharacters, exit codes and relocation without
     searching and executing untrusted lookalike modules.
   - [ ] Verify the wrapper before documenting an installer command.
     Longer term the installer is intended to support multiple languages.
6. **Finish contributor onboarding.**
   - [ ] Add a focused `AGENTS.md` after the new layout is agreed. Include
     the command matrix, tests, integration boundaries and release procedure.
   - [ ] Keep examples executable and current. Document any new defaults,
     migration steps, compatibility policy and source organization.
   - [ ] Ask the owner about licensing before assigning distribution terms.
     No license is implied by these notes.

### Later roadmap, separate from this migration

- [ ] Define stable native interfaces for multiple languages and verify
  equivalent behavior against common storage and query fixtures.
- [ ] Plan opt-in encryption using established, reviewed libraries,
  including key management, backups and migration of existing plaintext.
  Current data and temporary files are plaintext.
- [ ] Specify an SQL script interface and its supported subset, error
  behavior and relationship to the existing storage and query model.
- [ ] Design database management interfaces for terminals and desktop
  windows. The owner also wants Windows, Linux, iOS and Android support.
  Plan native platform storage and locking first.

## Verification and release routine

- [ ] Run `git status --short` and protect other contributors' edits.
- [ ] Run `bash test.sh` with no parent files or application settings.
- [ ] Run the user guide's Bash blocks in order in a disposable checkout.
  Run the Python block from the checkout's parent with the same environment.
- [ ] Verify `python3 db.py --help`, `python3 -m db --help` and package
  invocation from the parent. Test invalid JSON, unknown tables, missing
  references, absent files and duplicate IDs. Errors must be nonzero.
- [ ] In the embedding project separately run the launcher integration,
  paired Bash and Python checks and application tests. Keep production
  databases and credentials out of fixtures and Git.
- [ ] Inspect `git log --stat` and `git fsck --full`. Ensure no external
  object database or worktree link is required. Extract `git archive` in
  a temporary directory. Check both reserved directories exist and contain
  no files, and run the smoke test there.
- [ ] Push only the intended branch and tag, verify the remote object IDs
  and repeat the smoke test in a fresh clone. Record specific checks and
  any remaining limitations. Do not replace the independence tag.
