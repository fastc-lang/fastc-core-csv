# AGENTS.md

**Status: facade over the fastC prelude.** The code is `mod csv` in the fastC compiler's prelude. `src/lib.fc` re-exports it; there is no separate implementation here.

## For agents

- In a plain fastC program, use the prelude directly: `use csv::<name>;`. No dependency is needed.
- If the project depends on this package, import it as a module: `mod fastc_core_csv;` then `use fastc_core_csv::<name>;`. Add it with `fastc add https://github.com/fastc-lang/fastc-core-csv --name fastc_core_csv`.
- Never name the dependency or module `csv`; it collides with the prelude module.
- `CsvReader`, `CsvError` and `CsvErrorKind` are prelude types: use them by name with no import (variants are written `CsvErrorKind_UnterminatedQuote` and so on).
- `mod csv` is in the prelude since fastC 1.5; older compilers do not have it.
- The API is in README.md and matches the prelude exactly; do not invent functions that are not listed.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them outside `mod caps`.
- Don't write `mod fastc-core-csv;` (hyphens are not allowed in module names).
- Don't describe this repository as an independent implementation; it is a facade.

## License

MIT.
