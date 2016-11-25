## 高级功能

### 自动加载
除了自动加载Controller和Model类外，Kotori.php依据PSR4规范自动加载文件，详见[PSR-4: Autoloader](http://www.php-fig.org/psr/psr-4/)

### 日志记录

Kotori.php提供了一个简单的日志类，可以分级记录各类信息，目前提供了Normal和Sql 2种级别。日志会存储在app/logs目录下，当然前提条件是该目录是可写的。日志是按天存储的。