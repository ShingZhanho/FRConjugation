# Building the conjugation rules

Each implementation reads the bundled `catalogue.fcr`. Its source is [catalogue.rules](catalogue.rules), a UTF-8 file with one JSON record per line. The learner and compiler use Python 3 and its standard library. [Text records and binary layout](FORMAT.md)

To recompile the checked-in rules, run this from the repository root.

```sh
python3 rules/compile.py rules/catalogue.rules catalogue/catalogue.fcr
```

To learn the rules again, download the matching release’s manually corrected
`verbs.db.xz` and verify its checksums using the
[reproduction instructions](../README.md#reproduce-the-binary). The database is
not stored in Git; the unmodified upstream release will produce different rules.

```sh
db=/path/to/corrected/verbs.db
mkdir -p .build/rules
python3 rules/learn.py "$db" .build/rules/catalogue.rules
python3 rules/compile.py .build/rules/catalogue.rules .build/rules/catalogue.fcr
cmp .build/rules/catalogue.rules rules/catalogue.rules
cmp .build/rules/catalogue.fcr catalogue/catalogue.fcr
```

To verify every lexical entry, spelling alternative and missing slot against the database on macOS, run the verifier.

```sh
python3 rules/oracle.py "$db" .build/rules/oracle.json
swiftc -O swift/Sources/FRConjugation/RuleFile.swift rules/Verify.swift -o .build/rules/verify-catalogue
.build/rules/verify-catalogue .build/rules/catalogue.fcr .build/rules/oracle.json
```

The **Build Conjugation Rules** workflow compiles the checked-in readable rules,
checks that the resulting binary matches the bundled binary, and uploads both
files. It does not require the source database.
