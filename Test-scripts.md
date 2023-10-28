### 🔗 [Local test with Spring](https://github.com/ron190/jsql-injection/tree/master/model/src/test/java/spring/rest)
You can refer to the test scripts used during the continous integration (link on title).

### 🔗 [Local test with PHP](https://github.com/ron190/jsql-injection/tree/master/web/test-bed)
Use the sample PHP scripts to test injection on your local environment. First install a development environment like [EasyPHP](http://www.easyphp.org), then download the [test-bed PHP scripts](https://github.com/ron190/jsql-injection/tree/master/web/test-bed) and move them into `www/`.
```php
<?php
# http://127.0.0.1/mysql/strategy/get-normal.php?id=0

$link = mysqli_connect('localhost', 'root', '', 'my_database');

$result = $link->query("SELECT col1, col2 FROM my_table where id=$_GET[id]");

while ($row = $result->fetch_array($result, MYSQLI_NUM))
    echo join(',', $row);
```