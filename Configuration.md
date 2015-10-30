## 配置

### 配置加载

项目配置需要在入口文件传递给KotoriFramework，目前支持的配置如下：
（以下列出的是所有配置项，无需全部填写，部分配置项带有默认值，如果您的要求不高，只需修改clone下来的index.php中已有的配置即可。）

```php
require './Kotori.class.php';
Kotori::run(array(
    'APP_DEBUG' => false,//开发模式
    'APP_PATH' => './App/', //项目目录
    'DB_TYPE' => 'mysql',//数据库类型 必须指定，没有的话默认不启用数据库
    'DB_HOST' => '127.0.0.1',//数据库主机
    'DB_USER' => 'root',//数据库用户名
    'DB_PWD' => 'root',//数据库密码
    'DB_NAME' => 'typecho',//数据库名
    'DB_PORT' => 3306,//数据库端口
    'DB_CHARSET' => 'utf8',//数据库收集类型
    'USE_SESSION' => true,//全局SESSSION配置
    'URL_MODE' => 'QUERY_STRING',//默认URL模式为QUERY_STRING
));
```

### 读取配置

定义了配置文件之后，统一使用系统提供的Config方法来读取已有的配置。

获取已经设置的参数值：
```
Config::get('参数名称')
```
设置自定义配置值：
```
Config::set('参数名称','参数值')
```

因为配置参数是全局有效的，因此本方法可以在任何地方读取任何配置，即使某个设置参数已经生效过期了。