`jSQL` is testing from the slowest to the fastest strategies in order to identify the best strategy and then get rows efficiently.

The slowest strategies get a single character bit-by-bit with 7 requests, the fastest strategies get large chunks of text with a single query.

The simplest strategies show the rows directly in the source page, and the trickiest strategy does not even display anything.

Following pseudo-code describes the extraction methods from the simplest to the most complex.
___
### Normal
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
### Stacked
```sh
select row then show row

↘️ ~100k chars in 1 request
```
___
### Error
```sh
select row then show row in internal error message

↘️ ~100 chars in 1 request
```
___
### Blind
```sh
if Nth bit of char X in row is 1
then 🟢 show page A
else 🔴 show page B

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
### Time
```sh
if Nth bit of char X in row is 1
then 🟢 sleep 5s
else 🔴 do-nothing

↘️ Nth bit of ascii(X in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:'a' in 7 requests
```
___
### Multibit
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
### Strategies not implemented (yet)
Please open a thread if you know additional strategies.
* DNS out-of-band
* Position
* Duality