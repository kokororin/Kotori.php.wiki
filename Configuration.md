## 配置

### 配置加载

项目配置需要在入口文件传递给Kotori.php。

```php
require 'vendor/autoload.php';

$config['APP_DEBUG'] = true; //开发模式
$config['APP_PATH'] = './app/'; //项目目录
$config['APP_PATH'] = array(
          '1.kotori.php' => './module1',
          '2.kotori.php' => './module2'
); //多域名配置
$config['DB_TYPE'] = 'mysql'; //数据库类型 必须指定，没有的话默认不启用数据库
$config['DB_HOST'] = '127.0.0.1'; //数据库主机
$config['DB_USER'] = 'root'; //数据库用户名
$config['DB_PWD'] = 'root'; //数据库密码
$config['DB_NAME'] = 'test'; //数据库名
$config['DB_PORT'] = 3306; //数据库端口
$config['DB_CHARSET'] = 'utf8'; //数据库收集类型
$config['URL_MODE'] = 'QUERY_STRING'; //默认URL模式为QUERY_STRING
$config['ERROR_TPL'] = 'Public/error'; //自定义错误页模板

$app = new \Kotori\App($config);

$app->run();
```

### 读取配置

你可以在控制器、模型、模板中使用`$this->config->YOUR_CONFIG_KEY`读取配置。


### 所有配置项

| 配置名     | 说明         | 默认值          |
|------------|--------------|-----------------|
| APP_DEBUG  | 开发模式     | true            |
| APP_PATH   | 项目目录     | './app'         |
| DB_PORT    | 数据库端口   | 3306            |
| DB_CHARSET | 数据库字符集 | 'utf8'          |
| DB_HOST    | 数据库主机   | 无              |
| DB_USER    | 数据库用户   | 无              |
| DB_PWD     | 数据库密码   | 无              |
| DB_TYPE    | 数据库类型   | 无              |
| URL_MODE   | URL模式      | 'QUERY_STRING'  |
| TIME_ZONE  | 时区         | 'Asia/Shanghai' |
| ERROR_TPL  | 内部错误模板 | 无              |
| URL_ROUTE  | 路由         | 无              |