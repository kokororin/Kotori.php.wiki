## 数据库操作

Kotori Framework不能称为一个MVC框架的原因就是没有M层，然而，小项目写M层有Kotori用？不服来咬我啊~

数据库类直接采用Medoo。

[详细文档请点击](http://medoo.in/doc)

在入口文件中配置好有关数据库的几个常量后，即可以单例模式调用数据库层，例如：

```php
// 查询所有字段
$datas = $this->db->query("SELECT * FROM users");
print_r($datas);
```