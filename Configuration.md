## 配置

### 配置加载

项目配置需要在入口文件传递给Kotori.php。

```php
require 'vendor/autoload.php';

$config['APP_DEBUG'] = true; //开发模式
$config['APP_NAME'] = 'app'; //项目名称/目录名
$config['APP_NAME'] = array(
          '1.kotori.php' => 'module1',
          '2.kotori.php' => 'module2'
); //多域名配置

$app = new \Kotori\App($config);

$app->run();
```

### 读取配置

你可以在控制器、模型、模板中使用`$this->config->YOUR_CONFIG_KEY`读取配置。


### 所有配置项

| 配置名     | 说明               | 默认值          |
|------------|--------------      |-----------------|
| APP_DEBUG  | 开发模式           | true            |
| APP_NAME   | 项目名称/目录名     | 'app'         |
| DB         | 数据库配置          | 无            |
| URL_MODE   | URL模式             | 'QUERY_STRING'  |
| TIME_ZONE  | 时区                 | 'Asia/Shanghai' |
| ERROR_TPL  | 内部错误模板         | 无              |
| URL_ROUTE  | 路由                 | 无              |