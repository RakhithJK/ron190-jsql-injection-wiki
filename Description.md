Tabs located on top are the main features applicable mostly on the target that is set in address bar.

Other tools like `Brute force` and `Encoding` are standalone and do not interact with any target URL.
___
### `Database` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/7d103705-7ac9-4f93-ba42-aa31032a4658)

Inject target to get the SQL databases, tables, columns and rows. 

* Process starts first by validating the target URL then you select components to load from the tree view on left.

* Rows load next in a tab on the right and data can be sorted, searched and exported.

You can also choose the engine and strategy manually in the address bar, or let `💉jSQL` identify the best one automatically.
___
### `Admin page` — scan
![image](https://github.com/ron190/jsql-injection/assets/1971480/76eb563e-d305-42b2-a9a4-2b72a01a87db)

Scan the target to get admin pages from the list on the left.

Page loads in a tab on the right when a correct HTTP response is detected.
___
### `Read file` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/0d5b2799-cb8e-4ce6-95a5-2906f221ca53)

Database engine can read the filesystem when current user is granted enough rights, in that case a file can be read via injection if file path exist.

First start injection on target then choose file path on the left, it opens in a tab on the right when user has privilege and if the file exists.
___
### `Web shell` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/cde5bdf1-dbae-4228-a218-0c635d6f4eaa)

Access to shell grants system execution on the target. You can inject a shell depending on some criteria:
* database engine can write the filesystem
* file is accessible via the webserver
* file is interpreted by the server (eg. `.php`)

First start injection on target then choose a path for webserver on the left, file opens in a tab on the right when the user has enough privilege and if the file exists.
___
### `SQL shell` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/5f5aa3df-6d70-4c9b-a4a9-42320670b75e)

Similarly to `Web shell`, start injection on target then choose path for webserver on the left, a console opens on the right where you can input system commands to run on target.
___
### `Upload` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/e3f1c7ac-1c32-422c-9abd-b7daf85b0030)

Target you can inject and which runs a PHP server allows to create a upload shell.

After injection identification choose folder path for webserver on the left, then select a file in your system to start upload.
___
### `Brute force` — processing
![image](https://github.com/ron190/jsql-injection/assets/1971480/5c0ca88e-ba20-4087-bfb3-68e311a9f84a)

Text hashing is usually a one way process though with enough compute you can find the original text among every chars permutations.

It may come handy when target contains a password hash.

Choose options like the hash type and range of chars possibly composing the source text, if a match exist with hash then original text is displayed.
___
### `Encoding` — text
![image](https://github.com/ron190/jsql-injection/assets/1971480/8e7dd2e0-f43c-4a6e-97c5-bd8bd0596a00)

Text encoding and decoding is trivial, though often needed during target analysis.

Set text on the top and select method encode or decode, the result is displayed on the bottom.
___
### `Batch scan` — injection
![image](https://github.com/ron190/jsql-injection/assets/1971480/9e68c445-8b26-4d10-adba-047a3cf348d4)

Injection identification can be conveniently checked in a raw when you have a list of targets.

Put targets list on the left and start identification, each target is tagged with applicable strategies.
___
<div align=right>Previous topic: [[Features]], Next topic: [[Strategies]]</div>