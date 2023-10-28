### 🔗 [Test with Spring on local](https://github.com/ron190/jsql-injection/tree/master/model/src/test/java/spring/rest)
You can refer to the [Spring test scripts](https://github.com/ron190/jsql-injection/tree/master/model/src/test/java/spring/rest) that are running on GitHub Actions during the continuous integration.

### 🔗 [Test with PHP on local](https://github.com/ron190/jsql-injection/tree/master/web/test-bed)
Use the [PHP test scripts](https://github.com/ron190/jsql-injection/tree/master/web/test-bed) to learn injection on your local environment.

Install a development environment like [EasyPHP](http://www.easyphp.org) or deploy a LAMP stack on Docker, then download the PHP scripts into the folder `www/`.
```php
<?php
# http://127.0.0.1/mysql/strategy/get-normal.php?id=0

$link = mysqli_connect('localhost', 'root', '', 'my_database');

$result = $link->query("SELECT col1, col2 FROM my_table where id=$_GET[id]");

while ($row = $result->fetch_array($result, MYSQLI_NUM))
    echo join(',', $row);
```