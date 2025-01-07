Most utils applies on the target you set in the address bar, other utils like `Brute force` and `Encoding` do not require any target.

## `Database` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/7d103705-7ac9-4f93-ba42-aa31032a4658)

Inject target to get databases, tables, columns and rows. 
* Process starts by validating the target then you select columns and <kbd>Right click</kbd> + <kbd>Load</kbd> on the table from the left tree view
* The rows load in a tab on the right and can be sorted, searched and exported

You can also choose the engine and strategy manually in the address bar, or let `💉jSQL` identify the best one automatically.

## `Admin page` — search
![image](https://github.com/ron190/jsql-injection/assets/1971480/76eb563e-d305-42b2-a9a4-2b72a01a87db)

Scan the target to find existing admin pages using the list on the left.

Page loads in a tab on the right when a successful HTTP response is detected.

## `Read file` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/0d5b2799-cb8e-4ce6-95a5-2906f221ca53)

Database engine can read the filesystem on the target when enough rights is granted to current user, in that case a file can be read via injection.

First start injection on target then choose file path on the left, it opens in a tab on the right when the file exists.

## `Web shell` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/cde5bdf1-dbae-4228-a218-0c635d6f4eaa)

Access to a shell grants system execution on target, provided however that:
* database engine can write the shell into the filesystem
* shell is accessible via the webserver
* shell is interpreted by the PHP server

Start injection on target then choose the shell location on the left, a console opens on the right where you enter system commands to run on remote system.

## `SQL shell` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/5f5aa3df-6d70-4c9b-a4a9-42320670b75e)

Similarly to `Web shell` but for SQL queries.

Username and password are usually required and can be set on the left. To retrieve such credentials just use tab `Read file` to open any file containing the hard-coded credentials (eg. mydb.php).

## `Upload` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/e3f1c7ac-1c32-422c-9abd-b7daf85b0030)

A target running a PHP server possibly can also create a upload shell.

Choose the shell location on the left when injection is valid, then select a file in your system to start the upload.

## `Brute force` — processing
![image](https://github.com/ron190/jsql-injection/assets/1971480/5c0ca88e-ba20-4087-bfb3-68e311a9f84a)

Text hashing is usually a one way process but the original text can be found over all permutations with enough compute.

Choose options like hash type and chars range which define the source text, then the original text is displayed when any computed hash is matching.

## `Encoding` — text
![image](https://github.com/ron190/jsql-injection/assets/1971480/8e7dd2e0-f43c-4a6e-97c5-bd8bd0596a00)

Text encoding and decoding is trivial, though often needed during target analysis.

Set text on the top and select method encode or decode, the result is displayed on the bottom.

## `Batch scan` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/9e68c445-8b26-4d10-adba-047a3cf348d4)

A list of targets can be conveniently checked in a raw for injection.

Add targets to the left and start identification, each target is tagged with strategies identified when validated.
___
<div align=right>Previous topic: [[Features TL;DR]], Next topic: [[Strategies]]</div>