### Local test with `🌿 Spring`
[Spring test scripts](https://github.com/ron190/jsql-injection/tree/master/model/src/test/java/spring/rest) are running during the continuous integration on GitHub Actions. It starts the server and create API endpoints connected to the databases available.

### Local test with `🐘 PHP`
Use the [PHP test scripts](https://github.com/ron190/jsql-injection/tree/master/web/test-bed) to learn injection on your local PHP environment.

Install a development environment like [EasyPHP](http://www.easyphp.org) or deploy a LAMP stack on `🐳 Docker`, then download the PHP scripts into folder `www/`.

Here is script sample for Normal union-based injection on a local environment:
```php
<?php
# http://127.0.0.1/mysql/strategy/get-normal.php?id=0

$link = mysqli_connect('localhost', 'root', '', 'my_database');

$result = $link->query("SELECT col1, col2 FROM my_table where id=$_GET[id]");

while ($row = $result->fetch_array($result, MYSQLI_NUM))
    echo join(',', $row);
```
___
<div align=right>Previous topic: [[Programming jSQL]], Next topic: [[Roadmap]]</div>