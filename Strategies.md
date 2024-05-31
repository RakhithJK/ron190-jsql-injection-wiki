`💉jSQL` is checking from slowest to fastest strategies in order to identify the best strategy and to get rows efficiently.

The slowest strategy gets a single character bit-by-bit with 7 requests, the fastest strategy gets large chunks of text with a single query.

The simplest strategy shows the rows directly in the source page, the trickiest strategy does not even display anything.

> [!NOTE]
> Open a [discussion](https://github.com/ron190/jsql-injection/discussions) to share about additional strategies.

The following pseudo-code describes the extraction methods from the simplest to the most complex.
___
1. ### Normal — `union [select]`
Union-based is the standard strategy that extracts the most chars with the least amount of queries.

Response from the target contains directly the SQL result so the process is really fast.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
2. ### Stacked — `; [select]`
This strategy is basically identical and as efficient as Normal, though Stacked syntax is a feature not proposed by all database engines then less frequently encountered.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
3. ### Error — `cast([select] as numeric)`
Database engines may contain buggy syntax processing which can be triggered by a specific forged SQL query. The result from this forged query appears directly in a error message returned by the database.

Error strategy can get SQL results directly even if Normal strategy is not working so it's still really efficient.
```sh
select row then show row in internal error message

↘️ ~100 chars in 1 request
```
___
4. ### Blind — `and [select]=true`
For various reasons you may not always get the result directly in the response, nevertheless the target can show a given information for a specific query, a message similar to `Response unavailable` or a specific image for example.

You can then query the database in order to get an exact answer like `Yes` or `No`.

The trick is each letter is translated into its ASCII integer code, which in turn is split into its binary components, like `char:'a' ➡️ ascii:97 ➡️ bin:1100001`.

You get response char-by-char even when the target does not return any direct result, however it's significantly slower than Normal and Error.
```sh
if Nth bit of char X in row is 1
then 🟢 show page A
else 🔴 show page B

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
5. ### Time — `and if([select], sleep())`
Lastly is when the target does not even return anything in the page, no SQL result, no specific message related to the query.

With Time the criteria allowing to query the database for a `Yes/No` is the delay required by the target to load.

Like with Boolean here the complete result is built char-by-char and is even slower. It will also depend strongly on the network and on the target reliability, consequently you may get corrupted chars as the loading time is not absolutely reliable.
```sh
if Nth bit of char X in row is 1
then 🟢 sleep 5s
else 🔴 do-nothing

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
6. ### Multibit — `and id=[select]`
Binary representation of chars can be processed more efficiently than Blind if you can query groups of bits, yet the target requires a set of 7 distinct responses to match any of the possible groups of `Yes/No` combination.

Best analogy is when you can query the target by id then you get a distinct content for each id.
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