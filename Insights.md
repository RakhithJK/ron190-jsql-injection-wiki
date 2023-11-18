🔄 Work in progress...

### Modes
* Default
* `DIOS`
* `ZIP`
### Steps
* Fingerprint using `ORDER BY` 
* Fingerprint using error message
* Identify char insertion
### Optimization
* `DISTINCT` fields
* `COUNT`rows with `GROUP BY`
* Failsafe
### Boolean result
* Bitwise
* Parallel
### Visible result
### Comparison

||Speed|Read<br>bit(s)|Page<br>Diff|Show<br>rows|Show on<br>`INSERT`|Show on<br>`UPDATE`
|-|:-:|:-:|:-:|:-:|:-:|:-:|
|`Time`|:snail::snail::snail:|:ballot_box_with_check:|:white_large_square:|:x:|:x:|:x:
|`Blind`|:snail::snail:|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Multibit`|:snail:|:ballot_box_with_check:|:ballot_box_with_check:|:x:|:x:|:x:
|`Error`|:zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:ballot_box_with_check:|:ballot_box_with_check:
|`Stacked`|:zap::zap::zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x:
|`Normal`|:zap::zap::zap:|:white_large_square:|:white_large_square:|:ballot_box_with_check:|:x:|:x:
___
<div align=right>Previous topic: [[Strategies]], Next topic: [[SQL Engine]]</div>