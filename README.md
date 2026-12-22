# fastc-core-csv

[![CI](https://github.com/fastc-lang/fastc-core-csv/actions/workflows/ci.yml/badge.svg)](https://github.com/fastc-lang/fastc-core-csv/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/fastc-lang/fastc-core-csv)](LICENSE)

> **Status: shipped in the fastC prelude; this package is a facade over it.** The implementation is `mod csv` in the fastC compiler's built-in prelude (since fastC 1.5), so every fastC program built with fastC 1.5 or later can already `use csv::...;` with no dependency. `src/lib.fc` re-exports that surface so the package can be added with `fastc add`, pinned by commit and sha256, and imported under its own name. It has no implementation of its own; moving the code into this repository is tracked in [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). CI builds and runs the example against the latest fastC release and against fastC main (built from source) on every push and weekly.

RFC 4180 CSV reader and writer for [fastC](https://github.com/fastc-lang/fastC).

## Two ways to use it

**From the prelude (no dependency).** Works in any fastC program (fastC 1.5 or later):

```c
use csv::<name>;
```

**As a package.** Pins the code you depend on and shows its capabilities at `fastc add` time:

```bash
fastc add https://github.com/fastc-lang/fastc-core-csv --name fastc_core_csv
```

```c
mod fastc_core_csv;
use fastc_core_csv::<name>;
```

Both run the same code: the package calls into the prelude module. `--name fastc_core_csv` is optional: the package needs fastC 1.5 or later, where the default dependency name `fastc-core-csv` is imported as `mod fastc_core_csv;`. Do not name the dependency `csv`: that collides with the prelude module (`redefinition of 'csv'`).

## API

```c
// Types (prelude types, usable by name with no import):
//   CsvReader
//   CsvError { kind: CsvErrorKind, line: usize, column: usize }
//   enum CsvErrorKind { UnterminatedQuote, JunkAfterQuote, TrailingData }
pub fn parse_line(line: ref(Str), delim: u8) -> res(Vec[Str], CsvError)   // one record
pub fn reader(text: ref(Str), delim: u8) -> CsvReader                      // copies text
pub fn next_record(r: mref(CsvReader)) -> opt(res(Vec[Str], CsvError))
pub fn write_record(out: mref(Str), fields: ref(Vec[Str]), delim: u8) -> void
pub fn release_record(rec: mref(Vec[Str])) -> void                        // every field, then the Vec
pub fn release_reader(r: mref(CsvReader)) -> void
pub fn error_message(k: CsvErrorKind) -> raw(u8)
```

## Notes

A record ends at LF or CRLF outside quotes. A quoted field may hold the
delimiter, CR, LF and `""` (one `"`); a quote inside an unquoted field is
data. Blank lines are skipped. Errors carry the 1-based line and byte
column; `next_record` returns an error once and then `none`.
`write_record` appends the record and CRLF, quoting a field only when it
has to, so reading the output back gives the same fields. The delimiter
must not be `"`, CR or LF, and `write_record` needs at least one field
(`@requires`). Fields are bytes: no character set is assumed. See the
fastC docs (`fastc-core` page, csv section) for the details.

## Capabilities

None. Every function here is a pure computation.

## Example

[`examples/smoke.fc`](examples/smoke.fc), run in a project that added this package (`fastc run`):

```c
// fastc-core-csv smoke test. Reads two records (one quoted, holding a comma),
// writes them back with `;` (no quotes needed now), prints that and exits 0.

mod fastc_core_csv;

use fastc_core_csv::parse_line;
use fastc_core_csv::reader;
use fastc_core_csv::next_record;
use fastc_core_csv::write_record;
use fastc_core_csv::release_record;
use fastc_core_csv::release_reader;
use fastc_core_csv::error_message;

fn main() -> i32 {
    let text: Str = str::from_cstr(cstr("item,qty\r\n\"nuts, hex\",30\r\n"));
    let r: CsvReader = reader(addr(text), cast(u8, 44));
    str::dispose(addrm(text));
    let out: Str = str::make();
    let rows: i32 = 0;
    let going: bool = true;
    while (going) {
        if let some(next) = next_record(addrm(r)) {
            if let ok(rec) = next {
                write_record(addrm(out), addr(rec), cast(u8, 59));
                release_record(addrm(rec));
                rows = (rows + 1);
            } else err(e) {
                io::eprintln(error_message(e.kind));
                going = false;
            }
        } else {
            going = false;
        }
    }
    release_reader(addrm(r));
    io::print_str(addr(out));
    let want: Str = str::from_cstr(cstr("item;qty\r\nnuts, hex;30\r\n"));
    let same: bool = str::eq(addr(out), addr(want));
    str::dispose(addrm(want));
    str::dispose(addrm(out));
    // A malformed record: the error says where (line 1, column 6).
    let bad: Str = str::from_cstr(cstr("a,\"b\"c"));
    let bad_ok: bool = false;
    if let err(e) = parse_line(addr(bad), cast(u8, 44)) {
        bad_ok = ((e.line == cast(usize, 1)) && (e.column == cast(usize, 6)));
    }
    str::dispose(addrm(bad));
    if (same && ((rows == 2) && bad_ok)) {
        return 0;
    }
    return 1;
}
```

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) fails if `src/lib.fc` has no code or no public items, installs fastC (the latest release, cosign-verified as in the fastC install docs, and in a second job fastC main built from source), type-checks and format-checks `src/lib.fc`, then creates a project with `fastc new`, adds this repository with `fastc add` at the commit under test, and runs `examples/smoke.fc`. It runs on Linux and macOS, on every push and pull request and weekly, so a change to the prelude surface breaks this build on fastC main before it ships in a release.


## Releasing

1. In [CHANGELOG.md](CHANGELOG.md), move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading, and set `version` in `fastc.toml` to `X.Y.Z`.
2. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.

The [release workflow](.github/workflows/release.yml) then creates the GitHub Release with that changelog section as its notes. It fails if CHANGELOG.md has no section for the tag.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
