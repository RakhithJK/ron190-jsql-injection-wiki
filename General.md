Most utils applies on the target you set in the address bar, other utils like `Brute force` and `Encoding` do not require any target.

## `Database` — injection
![image](https://github.com/user-attachments/assets/d611696d-33a8-45a6-afa4-7e8b426e4c3c)

Inject target to get databases, tables, columns and rows. 
* Process starts by validating the target then you select columns and <kbd>Right click</kbd> + <kbd>Load</kbd> on the table from the left tree view
* The rows load in a tab on the right and can be sorted, searched and exported

You can also choose the engine and strategy manually in the address bar, or let `💉jSQL` identify the best one automatically.

## `Admin page` — search
![image](https://github.com/user-attachments/assets/f569a945-be49-4946-8273-975a987f4bc8)

Scan the target to find existing admin pages using the list on the left.

Page loads in a tab on the right when a successful HTTP response is detected.

## `Read file` — injection
![image](https://github.com/user-attachments/assets/afc06481-dbc9-4a2c-aeba-2b3aadf5ba64)

Database engine can read the filesystem on the target when enough rights is granted to current user, in that case a file can be read via injection.

First start injection on target then choose file path on the left, it opens in a tab on the right when the file exists.

## `Exploit` — injection
![image](https://github.com/user-attachments/assets/3a44c889-6c39-43f8-834f-d553b7370b9c)

Remote can be exposed to several issues allowing to write payloads and interact:

- ### `UDF` — system library
Indentify target system and plugin folder to add a library, then giving access to the system commands via the database.

It needs stack queries and file write privilege on the plugin folder, then it's the easiest method to use without any user input, the terminal opens when confirmed.

- ### `Web` — interpreted language
Access to a shell grants system execution on target, provided however that:
* database engine can write the shell into the filesystem
* shell is accessible via the webserver
* shell is interpreted by the PHP server

Start injection on target then select the shell location on the left, a console opens on the right where you enter system commands to run on remote system.

- ### `SQL` — interpreted language
Similarly to `Web`, for SQL queries.

Username and password are usually required and can be set on the left. To retrieve such credentials just use tab `Read file` to open any file containing the hard-coded credentials (eg. mydb.php).

- ### `Upload` — injection
A target running a PHP server possibly can also create a upload shell.

Choose the shell location on the left when injection is valid, then select a file in your system to start the upload.

## `Brute force` — processing
![image](https://github.com/user-attachments/assets/d187c078-3531-4737-9c88-f7927dba2f9f)

Text hashing is usually a one way process but the original text can be found over all permutations with enough compute.

Choose options like hash type and chars range which define the source text, then the original text is displayed when any computed hash is matching.

## `Encoding` — text
![image](https://github.com/user-attachments/assets/7177f416-8e27-4318-80f2-3b4739d7b4b2)

Text encoding and decoding is trivial, though often needed during target analysis.

Set text on the top and select method encode or decode, the result is displayed on the bottom.

## `Batch scan` — injection
![image](https://github.com/user-attachments/assets/f452c9ea-6157-4bcc-bf08-41243f841e8f)

A list of targets can be conveniently checked in a raw for injection.

Add targets to the left and start identification, each target is tagged with strategies identified when validated.
___
<div align=right>Previous topic: [[Features TL;DR]], Next topic: [[Strategies]]</div>