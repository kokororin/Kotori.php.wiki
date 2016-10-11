## 数据库操作

数据库类直接采用Medoo。

[详细文档请点击](http://medoo.in/doc)

在入口文件中配置好有关数据库的几个常量后，即可以单例模式调用数据库层，支持单数据库或多数据库。

单数据库配置
```
    'DB' => array(
        '名称随意' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'test',
            'TYPE' => 'mysql',
            'PORT' => 3306,//可以不填
            'CHARSET' => 'utf8'//可以不填
        ),
    )
```

使用`$this->db`获得数据库实例

多数据库配置
```
    'DB' => array(
        'test' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'test',
            'TYPE' => 'mysql',
        ),
        'dist' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'dist',
            'TYPE' => 'mysql',
        ),
        'dev' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'dev',
            'TYPE' => 'mysql',
        ),
    )
```
使用`$this->db($key)`获得数据库实例，如`$this->db('test')`，`$this->db('dist')`。
