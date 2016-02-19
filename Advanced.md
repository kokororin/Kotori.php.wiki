## 高级功能

### 自动加载
除了自动加载Controller类外，Kotori.php还会自动加载一个app/common.php和app/libraries下的类文件

app/common.php这个文件里可以是通用的函数，比如说时间转换，自定义过滤字符串等方法，如果不存在也不会影响程序的运行。

当Kotori.php遇到一个未定义的类时，会尝试去加载app/libraries/类名.php。比如：

```php
//app/libraries/Page.php
class Page{}
```
然后在控制器中直接加载即可。如果文件不存在，或者文件中也没有定义这个类，将会报错。

### 日志记录

Kotori.php提供了一个简单的日志类，可以分级记录各类信息，目前提供了Normal和Sql 2种级别。日志会存储在app/logs目录下，当然前提条件是该目录是可写的。日志是按天存储的。