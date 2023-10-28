jSQL is testing from the slowest to the fastest strategies in order to identify the best strategy and then to get rows efficiently.

The slowest strategies get a single character bit-by-bit with 7 requests, the fastest strategies get large chunks of text with a single query.

The simplest strategies show rows directly in the source page, and the trickiest strategy does not even display anything.

Following pseudo-code describes the extraction method by strategy :
___
### Time
```sh
if Nth bit of char 'x' in row is 1
then 🟢 sleep 5s
else 🔴 do-nothing

↘️ Nth bit of ascii(x in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:a in 7 requests
```
___
### Blind
```sh
if Nth bit of char 'x' in row is 1
then 🟢 show page A
else 🔴 show page B

↘️ Nth bit of ascii(x in row) from 1 to 7 
➡️ pages:🟢;🟢;🔴;🔴;🔴;🔴;🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:a in 7 requests
```
___
### Multibit
```sh
     if Nth bit-group of char 'x' in row is 000 then 🔴🔴🔴 show page A
else if Nth bit-group of char 'x' in row is 001 then 🔴🔴🟢 show page B
...
else if Nth bit-group of char 'x' in row is 110 then 🟢🟢🔴 show page F
else if Nth bit-group of char 'x' in row is 111 then 🟢🟢🟢 show page G

↘️ Nth bits-group of ascii(x in row) from 1 to 3 
➡️ pages:🔴🔴🟢;🟢🔴🔴;🔴🔴🟢 ➡️ bin:1100001 ➡️ ascii:97 ➡️ char:a in 3 requests
```
___
### Error
```sh
select row
then show row in internal error message

↘️ ~100 chars in 1 request
```
___
### Stacked
```sh
select row
then show row

↘️ ~100k chars in 1 request
```
___
### Normal
```sh
select row
then show row

↘️ ~100k chars in 1 request
```
___

**Strategies comparison**

||Read<br>bit(s)|Page<br>Diff|Show<br>rows|Show on<br>INSERT|Show on<br>UPDATE
|-|:-:|:-:|:-:|:-:|:-:|
|`Time`|:ballot_box_with_check:|:white_large_square:|:x:|:x:|:x:
|`Blind`|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Multibit`|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Error`|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:
|`Stacked`|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x:
|`Normal`|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x: