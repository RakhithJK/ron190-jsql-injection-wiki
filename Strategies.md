jSQL is testing strategies from the slowest to the fastest in order to get rows efficiently.

The slowest strategies get a single character with 7 requests bit by bit, the fastest strategies get large chunks of characters with a single query.

**Strategies comparison**

|  | Read<br>bit(s) | Process<br>page Diff| Result<br>is visible |
|--------------|:-----------:|:--:|:--:|
| `Time` | :ballot_box_with_check:| :white_large_square:               |:x:
| `Blind` | :ballot_box_with_check:| :ballot_box_with_check:  | :ballot_box_with_check:
| `Multibit` |  :ballot_box_with_check:| :ballot_box_with_check: | :ballot_box_with_check:
| `Error` |  :white_large_square:| :white_large_square: | :ballot_box_with_check:
| `Stacked` |  :white_large_square:| :white_large_square: | :ballot_box_with_check:
| `Normal` | :white_large_square:| :white_large_square:  | :ballot_box_with_check:

### Time
```sh
if < nth bit of char 'a' in row is 1 >
then do-nothing
else sleep 5s
```
### Blind
```sh
if < nth bit of char 'a' in row is 1 >
then show page A
else show page B
```
### Multibit
```sh
     if < nth bit-group of char 'a' in row is 000 > then show page A
else if < nth bit-group of char 'a' in row is 001 > then show page B
...
else if < nth bit-group of char 'a' in row is 110 > then show page F
else if < nth bit-group of char 'a' in row is 111 > then show page G
```
### Error
```sh
select row
then show error message with row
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