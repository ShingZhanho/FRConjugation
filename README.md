# FRConjugation

French verb conjugation for Swift, C/C++, Kotlin, C#, Python, and
TypeScript/JavaScript, using spelling rules learned from a manually corrected version of the
Académie française SQLite catalogue. The shared binary covers
7,676 entries (7,616 distinct infinitives), including homonyms, compound forms,
spelling alternatives, participles, and gérondifs.

## Principles

The longest matching infinitive suffix selects a template. Each grammatical
slot selects an edit that trims the infinitive and adds a prefix and ending.
All implementations read the same bundled `catalogue/catalogue.fcr`; normal
builds require neither training nor another language's toolchain.

- **Catalogue queries** return recorded forms and preserve missing forms of
  defective verbs.
- **Raw inference** predicts from spelling rules, including for unknown verbs.
- **Guessing** returns catalogue data for known infinitives, preserving missing forms,
  and predicts only unknown infinitives.
  Predictions are experimental and may be unattested.
- **Common prefixes** identify shared spelling for highlighting across forms,
  excluding auxiliaries and pronouns. They are not grammatical stems.

All verb inputs are trimmed, lowercased, and NFC-normalized before lookup.

Typed APIs expose single forms and collections, grammatical structure, pronouns,
spelling alternatives, homonyms, and lexical metadata. Each language also offers
asynchronous operations. The bundled catalogue is immutable; custom model
loading and cache management are not public APIs.

## Build and use

Run from the repository root. Each linked README describes installation, API
usage, result conventions, and language-specific requirements.

| Language | Requirements | Build | Test |
| --- | --- | --- | --- |
| [Swift](swift/README.md) | Swift 5.6+ | `swift build -c release` | `swift test -c release` |
| [C/C++](native/README.md) | C++17, Make, pkg-config, ICU; C11 for C tests | `make -C native` | `make -C native test` |
| [Kotlin/JVM](kotlin/README.md) | JDK compatible with bundled Gradle | `cd kotlin && ./gradlew build` | Included in build |
| [C#](dotnet/README.md) | .NET SDK; .NET 10 for tests | `dotnet build dotnet/ShingZhanho.FRConjugation -c Release` | `dotnet run --project dotnet/Tests -c Release` |
| [TypeScript/JavaScript](typescript/README.md) | Node.js 20+ | `cd typescript && npm ci && npm run build` | `cd typescript && npm test` |
| [Python](python/README.md) | Python 3.10+ | `python3 -m pip install ./python` | `python3 -m unittest discover -s python/tests` |

Keep symlinks intact in source checkouts. Shared behavioral fixtures live in
[`tests/`](tests/README.md); each implementation reads them using its own
toolchain. Local validation has covered macOS; other platforms require their
own verification.

## Packages

| Language | Package |
| --- | --- |
| Swift | [FRConjugation](https://github.com/ShingZhanho/FRConjugation/releases/latest) |
| C/C++ | [Native archives and source](https://github.com/ShingZhanho/FRConjugation/releases/latest) |
| Kotlin/JVM | [com.jacobshing:frconjugation](https://central.sonatype.com/artifact/com.jacobshing/frconjugation) |
| C# | [ShingZhanho.FRConjugation](https://www.nuget.org/packages/ShingZhanho.FRConjugation) |
| Python | [jacobszh-frconjugation](https://pypi.org/project/jacobszh-frconjugation/) (import `frconjugation`) |
| TypeScript/JavaScript | [@jacobshing/frconjugation](https://www.npmjs.com/package/@jacobshing/frconjugation) |

## Rules and data

The [rule tools](rules/README.md) learn and compile the model from a manually
corrected version of the SQLite database produced by
[verbe-conjugaison-academie-francaise](https://github.com/ShingZhanho/verbe-conjugaison-academie-francaise).
The corrected database is distributed as `verbs.db.xz` with the matching
[release](https://github.com/ShingZhanho/FRConjugation/releases/tag/v5.3.0),
alongside SHA-256 checksums; it is not stored in Git.
The [rule format](rules/FORMAT.md) documents the readable and binary encoding.

### Reproduce the binary

For v5.3.0, use Python 3, `curl`, `xz`, and `shasum` (macOS/Linux). The
following commands download the exact database, verify both its compressed and
uncompressed checksums, and reproduce the readable rules and binary:

```sh
git clone --branch v5.3.0 --depth 1 https://github.com/ShingZhanho/FRConjugation.git FRConjugation-5.3.0
cd FRConjugation-5.3.0
mkdir -p .build/reproduce
release=https://github.com/ShingZhanho/FRConjugation/releases/download/v5.3.0
for file in verbs.db.xz verbs.db.SHA256SUMS; do
    curl --fail --location "$release/$file" --output ".build/reproduce/$file"
done
xz --decompress --keep .build/reproduce/verbs.db.xz
(cd .build/reproduce && shasum -a 256 -c verbs.db.SHA256SUMS)
python3 rules/learn.py .build/reproduce/verbs.db .build/reproduce/catalogue.rules
python3 rules/compile.py .build/reproduce/catalogue.rules .build/reproduce/catalogue.fcr
cmp .build/reproduce/catalogue.rules rules/catalogue.rules
cmp .build/reproduce/catalogue.fcr catalogue/catalogue.fcr
```

Both `cmp` commands succeed without output when the files are byte-for-byte
identical. Verified with Python 3.15.2 on 2026-12-03. The [rule tools guide](rules/README.md) also describes full-catalogue
verification against SQLite.

Version 4.3.0 and earlier used a neural model; see the
[v4.3.0 source](https://github.com/ShingZhanho/FRConjugation/tree/5707eac18bcc748d911ca9f7375317ed563bc6ae).

## Licence

Licensed under the [MIT License](LICENSE).
