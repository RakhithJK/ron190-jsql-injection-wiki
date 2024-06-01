Injecting a target requires several steps starting from checking the database engine until getting the schemas.

___
### Identify the database engine
1. Fingerprint by error message: querying with any incorrect input to get specific error message from the target's engine
1. Fingerprint by incorrect `ORDER BY`: querying with wrong column name to get specific engine error message
1. [Not implemented] Fingerprint by engine specific function: calling a method that may work only on a given engine

### Identify the character insertion
Internal query input can have different forms similar to  `... where id='{input}'`, `... where id={input}`, `... where id=('{input}')` and so on.

So the injection prefix must correctly match the internal query and should either be like `' {inject}`, `1 {inject}` or `') {inject}`, and it requires a Boolean check to be found properly.

### Identify the strategies
Query can take various forms which may or may not work, the goal is to find at least one that work: `Time`, `Blind`, `Multibit`, `Error`, `Stacked`, `Normal`.
___

After identification is complete then database components are dumped with the following optimizations:
* Query with `GROUP BY` to count rows: getting database names contains the tables count, getting table names contains the rows count
* Apply `DISTINCT` on columns: prevents getting useless duplicated data
* Failsafe syntax `N0+1` instead of `N1`: avoid matching result when the target displays the internal SQL query
* Indices calibrator: identify the best index on a `Normal` strategy when multiple indices work
* Bitwise queries in parallel: query chars binary representation instead of ASCII form to avoid slower "binary search" in sequence

___
<div align=right>Previous topic: [[Strategies]], Next topic: [[SQL Engine]]</div>