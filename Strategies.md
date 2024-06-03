`💉jSQL` is checking from slowest to fastest strategies in order to identify the best and to get rows efficiently.

The slowest strategy gets a single character bit-by-bit with 7 requests, the fastest strategy gets large chunks of text with a single query.

The simplest strategy shows the rows directly in the source page, the most unpopular strategy does not even display anything.

> [!NOTE]
> Open a [discussion](https://github.com/ron190/jsql-injection/discussions) to share about additional strategies.

The following pseudo-code describes the extraction methods from the simplest to the most complex.
___
1. ### Normal — `union [select]`
Union-based is the standard strategy that extract the most chars with the least amount of queries.

Response from the target contains directly the SQL result so the process is really fast.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
2. ### Stacked — `; [select]`
This strategy is basically identical and as efficient as Normal, though Stacked syntax is a feature not proposed by all engines thus less frequently encountered.
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
3. ### Error — `cast([select] as numeric)`
Database engines may contain buggy syntax processing which can be triggered by a specific forged SQL query. The result appears directly in a error message returned by the database however with a size reduced significantly.

Error strategy gets the SQL results directly in the response so it's still really efficient, and particularly useful when Normal strategy is not working.
```sh
select row then show row in internal error message

↘️ ~100 chars in 1 request
```
___
4. ### Blind — `and [select]=true`
For various reasons you may not get the result directly in the response, nevertheless for a specific query the target can show a specific given group of text.

In that case you can query the database in order to get an exact answer like `Yes` or `No` depending on this specific text appearing in the response.

Now the trick is each letter is translated into its ASCII integer code, which in turn is split into its binary components:
```
char:'a' ➡️ ascii:97 ➡️ bin:1100001
```

You thus get response bit-by-bit and char-by-char even when the target does not return any direct result, however it's significantly slower than Normal and Error.
```sh
if Nth bit of char X in row is 1
then 🟢 show page A
else 🔴 show page B

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
5. ### Time — `and if([select], sleep())`
Lastly is when the target does not even return anything in the page, no SQL result, no specific text related to the query.

With Time the criteria allowing to query the database for a `Yes/No` is the delay required by the target to load.

Like Blind the complete result is built bit-by-bit. It's also even slower and depends strongly on network quality and on target reliability, consequently you may get corrupted chars as the loading time is not strictly reliable.
```sh
if Nth bit of char X in row is 1
then 🟢 sleep 5s
else 🔴 do-nothing

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
6. ### Multibit — `and id=[select]`
Binary representation of chars can be processed more efficiently than Blind if you get groups of bits, yet the target requires a set of 7 distinct responses to match any of the possible groups of `Yes/No` combination.

Best analogy is when you query a target by id and you get distinct content for each id (eg. `?id=1`, `?id=2`, etc).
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
7. ### Other strategies (not implemented yet)
* DNS
* Position
* Duality
___

### Comparison summary

||Speed|Read<br>bit(s)|Page<br>Diff|Show<br>rows|Show on<br>`INSERT`|Show on<br>`UPDATE`
|-:|:-:|:-:|:-:|:-:|:-:|:-:|
|`Time`|:snail::snail::snail:|:ballot_box_with_check:|:white_large_square:|:x:|:x:|:x:
|`Blind`|:snail::snail:|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Multibit`|:snail:|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Error`|:zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:
|`Stacked`|:zap::zap::zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x:
|`Normal`|:zap::zap::zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x:
___
<div align=right>Previous topic: [[Description]], Next topic: [[Insights]]</div>