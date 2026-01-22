Most tabs in the tool apply on the target you set in the address bar, other tabs like `Brute force` and `Encoding` do not require any target.

<hr>

## `Database` — injection
![image](https://github.com/user-attachments/assets/d611696d-33a8-45a6-afa4-7e8b426e4c3c)

Inject the target to get databases, tables, columns and rows.
* Process starts by validating the target and loading the tree on left, then you select the database and the table, and finally check the columns and <kbd>Right click + Load</kbd> on the table to load the rows
* The rows load to a tab on the right and can be sorted, searched and exported

You can also choose the engine and strategy manually in the address bar, or let the identification to `💉jSQL`.

<hr>

## `Admin page` — search
![image](https://github.com/user-attachments/assets/f569a945-be49-4946-8273-975a987f4bc8)

Scan the target to find existing admin pages using the list on the left.

Page loads in a tab on the right when a successful HTTP response is received.

<hr>

## `Read file` — injection
![image](https://github.com/user-attachments/assets/afc06481-dbc9-4a2c-aeba-2b3aadf5ba64)

Database engine can read the filesystem on the target when enough rights is granted to current user, in that case a file can be read via injection.

First, inject the target, then choose a file path on the left and click Read, the file opens in a tab on the right when it exists and can be read.

<hr>

## `Exploit` — injection
![image](https://github.com/user-attachments/assets/3a44c889-6c39-43f8-834f-d553b7370b9c)

Remote server can be exposed to several issues allowing to write payloads and to interact with a terminal, or to upload a file.

Select the type of exploit on the left and click Create to start interacting with the system, more details on the page [[Exploit]].

<hr>

## `Brute force` — processing
![image](https://github.com/user-attachments/assets/dd39b813-61f0-4f1b-b1f0-fd996c837ee1)

Text hashing is a one way process but, with enough compute, the original text can be found over all permutations.

Choose options, hash type and chars range, to define the source text to find, then the original text shows when any computed hash matches.

<hr>

## `Encoding` — text
![image](https://github.com/user-attachments/assets/5762fed7-cc2a-40b7-8d0f-1751390448f6)

Text encoding and decoding is trivial, though often needed during target analysis and CTF.

Set the text on the top and select method encode or decode, the result displays on the bottom.

<hr>

## `Batch scan` — injection
![image](https://github.com/user-attachments/assets/98776670-0193-426e-b854-0165f8048b12)

A list of targets can be conveniently checked in a raw for injection.

Add targets to the left and start identification, each target is tagged when any strategy is identified.
___
<div align=right>Previous topic: [[TL;DR]], Next topic: [[Strategy]]</div>