`💉jSQL` is checking from slowest to fastest strategies in order to identify the best strategy and to get rows efficiently.

The slowest strategy gets a single character bit-by-bit with 7 requests, the fastest strategy gets large chunks of text with a single query.

The simplest strategy shows the rows directly in the source page, the trickiest strategy does not even display anything.

> [!NOTE]
> Open a [discussion](https://github.com/ron190/jsql-injection/discussions) to share additional existing strategies.

The following pseudo-code describes the extraction methods from the simplest to the most complex.
___
1. ### Normal — `union [select]`
Union-based is the standard strategy that extracts the most chars with the least amount of queries.

Response from the target contains directly the SQL result which means that the process is really fast.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
2. ### Stacked — `; [select]`
Basically identical and as efficient as Normal strategy, Stacked syntax is a feature not proposed by every database engine.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
3. ### Error — `cast([select] as numeric)`
Database engines can contain bugs in the SQL syntax processing that can be triggered by a specific forged SQL query. The result from the forged query then shows directly in a error message returned by the database.

Advantage of Error strategy is to get SQL results directly when Normal strategy is not working, though the error message must be visible in the target's response.
```sh
select row then show row in internal error message

↘️ ~100 chars in 1 request
```
___
4. ### Blind — `and [select]=true`
For various reason you may not always get any SQL result from the query response, nevertheless in that case the target can show a given specific information for a specific query, like a message similar to `Response unavailable` or an image. 

It means that it's possible to ask a question to the database and getting the answer as `Yes` or `No`.

In that case it's possible to reconstruct the complete expected result even when the target does not return directly the query result.

Blind is significantly slower than strategies like Normal and Error.
```sh
if Nth bit of char X in row is 1
then 🟢 show page A
else 🔴 show page B

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
5. ### Time — `and if([select], sleep())`
```sh
if Nth bit of char X in row is 1
then 🟢 sleep 5s
else 🔴 do-nothing

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
6. ### Multibit — `and id=[select]`
```sh
     if Nth bit-group of char X in row is 000 then 🔴🔴🔴 show page A
else if Nth bit-group of char X in row is 001 then 🔴🔴🟢 show page B
...
else if Nth bit-group of char X in row is 110 then 🟢🟢🔴 show page F
else if Nth bit-group of char X in row is 111 then 🟢🟢🟢 show page G

↘️ Nth bits-group of ascii(X in row) from 1 to 3 
➡️ pages:🔴🔴🟢;🟢🔴🔴;🔴🔴🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 3 requests
```
___
### Other strategies not implemented (yet)
* DNS out-of-band
* Position
* Duality
___
<div align=right>Previous topic: [[Features]], Next topic: [[Insights]]</div>