# TechnicalDebt

## add Functional

- [Quick syntax checks](../../tools/check_compile.py) support GCC's bare SARIF destination and `sarif:file=PATH` for `-fdiagnostics-add-output` and `-fdiagnostics-set-output`. Additional SARIF parameters are rejected. The checker strips the plain and named-file forms of `-fdump-tree-original`; other tree dump switches can still write files during a syntax check.
