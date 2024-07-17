Injecting a target implies several steps starting from getting character insertion, then checking the database engine, until getting the schemas via dump optimization with syntax tricks and sometimes applying peculiar algorithm.

# Identification

## Character insertion
Input to internal query can take various forms but its identification is required even before knowing the database vendor :
* simple quotes : `... where id='{input}'`
* integer : `... where id={input}`
* parenthesis : `... where id=('{input}')`

Consequently the injection prefix must properly match the internal query before proceeding to request any schema. A Boolean check is set to reliably detect the correct form.

In previous examples the respective `{input}` prefix are :
* `' {inject}  -- with end comment disabling remaining '`
* `1 {inject}  -- optional end comment, nothing to disable`
* `') {inject}  -- with end comment disabling remaining ')`

## Database vendor
Each database engine uses its own SQL syntax making the injection process unreliable without first identifying the vendor. For this purpose several techniques will reveal the engine during the identification :
1. Fingerprint by error message : query with any incorrect input to get specific error message from target's engine
1. Fingerprint by incorrect `ORDER BY` : query with wrong column name to get specific engine error message
1. Fingerprint by engine specific function : call a method that works only on a given engine
> [!NOTE]
> Open a [discussion](https://github.com/ron190/jsql-injection/discussions) to share about other techniques you know.

## Strategies
Query can take various forms which may or may not work, the goal is to find at least one strategy that works among `Time`, `Blind`, `Multibit`, `Error`, `Stacked` and `Normal`.


# Optimizations
* Query with `GROUP BY` to count rows : a single query gets database names with tables count, a single query gets table names with rows count
* Apply `DISTINCT` on columns : prevents getting useless duplicated data
* Failsafe `N0+1` syntax : sum interpreted by engine as `N1` avoids matching when URL with `N0+1` shows in the response
* Indices calibrator : identify the best `Normal` index when multiple indices are working (eg. `... select 1,2✅,3,4,5✅`)
* Bitwise queries in parallel : chars binary form is queried instead of ASCII form to avoid slower sequential "binary search"

# Menubar
🔄 Work in progress...
# Consoles
🔄 Work in progress...
___
<div align=right>Previous topic: [[Strategies]], Next topic: [[SQL Engine]]</div>