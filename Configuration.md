## 配置

### 配置加载

项目配置需要在入口文件传递给Kotori.php，目前支持的配置如下：
（以下列出的是所有配置项，无需全部填写，部分配置项带有默认值，如果您的要求不高，只需修改clone下来的index.php中已有的配置即可。）

```php
require './Kotori.php';

$app = new Kotori();

$app->set('APP_DEBUG', true); //开发模式
$app->set('APP_PATH', './App/'); //项目目录
$app->set('DB_TYPE', 'mysql'); //数据库类型 必须指定，没有的话默认不启用数据库
$app->set('DB_HOST', '127.0.0.1'); //数据库主机
$app->set('DB_USER', 'root'); //数据库用户名
$app->set('DB_PWD', 'root'); //数据库密码
$app->set('DB_NAME', 'test'); //数据库名
$app->set('DB_PORT', 3306); //数据库端口
$app->set('DB_CHARSET', 'utf8'); //数据库收集类型
$app->set('URL_MODE', 'QUERY_STRING'); //默认URL模式为QUERY_STRING
$app->set('ERROR_TPL', 'Public/error'); //自定义错误页模板

$app->run();
```

### 读取配置

系统会自行读取，无需用户干预。