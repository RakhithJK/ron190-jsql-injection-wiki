Injecting a target implies several steps starting from checking the database engine until getting the schemas via dump optimization with syntax tricks and applying peculiar algorithm.

# Identification

## Database engine
1. Fingerprint by error message: querying with any incorrect input to get specific error message from target's engine
1. Fingerprint by incorrect `ORDER BY`: querying with wrong column name to get specific engine error message
1. [Not implemented] Fingerprint by engine specific function: calling a method that works only on a given engine

## Character insertion
Inputs into internal query can take various forms:
* simple quotes: `... where id='{input}'`
* integer: `... where id={input}`
* parenthesis: `... where id=('{input}')`

Consequently the injection prefix must properly match the internal query before proceeding to request any schema. A Boolean check is set to reliably detect the correct form.

In previous examples the corresponding prefix to match are:
* `' {inject}  -- with end comment`
* `1 {inject}`
* `') {inject}  -- with end comment`

## Strategies
Query can take various forms which may or may not work, the goal is to find at least one strategy that works among `Time`, `Blind`, `Multibit`, `Error`, `Stacked` and `Normal`.


# Optimizations
* Query with `GROUP BY` to count rows: a single query gets database names with tables count, a single query gets table names with rows count
* Apply `DISTINCT` on columns: prevents getting useless duplicated data
* Failsafe `N0+1` syntax: sum interpreted by engine as `N1` avoids matching when URL with `N0+1` shows in the response
* Indices calibrator: identify the best `Normal` index when multiple indices are working (eg. `... select 1,2✅,3,4,5✅`)
* Bitwise queries in parallel: chars binary form is queried instead of ASCII form to avoid slower sequential "binary search"

# Menubar
🔄 Work in progress...
# Consoles
🔄 Work in progress...
___
<div align=right>Previous topic: [[Strategies]], Next topic: [[SQL Engine]]</div>