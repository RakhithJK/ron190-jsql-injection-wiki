jSQL is testing from the slowest to the fastest strategies in order to identify the best and then get rows efficiently.

The slowest strategies get a single character bit-by-bit with 7 requests, the fastest strategies get large chunks of characters with a single query.

The easiest stategies show rows directly in the page source, and the hardest strategy does not even display anything.
___

Following pseudo-code describe each extraction method strategy :

### Time
```sh
if < Nth bit of char 'x' in row is 1 >
then sleep 5s
else do-nothing
```
### Blind
```sh
if < Nth bit of char 'x' in row is 1 >
then show page A
else show page B
```
### Multibit
```sh
     if < Nth bit-group of char 'x' in row is 000 > then show page A
else if < Nth bit-group of char 'x' in row is 001 > then show page B
...
else if < Nth bit-group of char 'x' in row is 110 > then show page F
else if < Nth bit-group of char 'x' in row is 111 > then show page G
```
### Error
```sh
select row
then show row in internal error message
```
### Stacked
```sh
select row
then show row
```
### Normal
```sh
select row
then show row
```
___

**Strategies comparison**

|  | Read<br>bit(s) | Process<br>page Diff| Show<br>rows |
|--------------|:-----------:|:--:|:--:|
| `Time` | :ballot_box_with_check:| :white_large_square:               |:x:
| `Blind` | :ballot_box_with_check:| :ballot_box_with_check:  | :x:
| `Multibit` |  :ballot_box_with_check:| :ballot_box_with_check: | :x:
| `Error` |  :white_large_square:| :white_large_square: | :ballot_box_with_check:
| `Stacked` |  :white_large_square:| :white_large_square: | :ballot_box_with_check:
| `Normal` | :white_large_square:| :white_large_square:  | :ballot_box_with_check: