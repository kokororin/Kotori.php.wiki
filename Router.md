## 路由

### 什么是路由

一般情况下，一个 URL 字符串和它对应的控制器中类和方法是一一对应的关系。 URL 中的每一段通常遵循下面的规则:

http://example.com/class/function/id/
但是有时候，你可能想改变这种映射关系，调用一个不同的类和方法，而不是 URL 中对应的那样。

例如，假设你希望你的 URL 变成下面这样:
```
http://example.com/product/1/
http://example.com/product/2/
http://example.com/product/3/
http://example.com/product/4/
```

URL 的第二段通常表示方法的名称，但在上面的例子中，第二段是一个商品 ID ， 为了实现这一点，Kotori.php 允许你重新定义 URL 的处理流程。


### 设置你自己的路由规则

在入口文件中设置URL_ROUTE数组：
```
'URL_ROUTE' => array(
  'product/([0-9])'=>'catalog/product_lookup',
);
```

在一个路由规则中，数组的键表示要匹配的 URI ，而数组的值表示要重定向的位置。 上面的例子中，如果 URL 的第一段是字符串 "product" ，第二段是个数字，那么， 将调用 "catalog" 类的 "product_lookup" 方法。

### 例子

这里是一些路由的例子:

```
'journals' => 'blogs',
```
URL 的第一段是单词 "journals" 时，将重定向到 "blogs" 类。

```
'blog/joe' => 'blogs/users/34',
```
URL 包含 blog/joe 的话，将重定向到 "blogs" 类和 "users" 方法。ID 参数设为 "34" 。

```
'product/([^/]+)'] => 'catalog/product_lookup',
```
URL 的第一段是 "product" ，第二段是任意字符时，将重定向到 "catalog" 类的 "product_lookup" 方法。

```
'product/(([0-9])' => 'catalog/product_lookup_by_id/$1',
```
URL 的第一段是 "product" ，第二段是数字时，将重定向到 "catalog" 类的 "product_lookup_by_id" 方法，并将第二段的数字作为参数传递给它。

### 回调函数

如果你正在使用的 PHP 版本高于或等于 5.3 ，你还可以在路由规则中使用回调函数来处理逆向引用。 例如:
```
'products/([a-zA-Z]+)/edit/(\d+)' => function ($product_type, $id)
{
    return 'catalog/product_edit/' . strtolower($product_type) . '/' . $id;
},
```


### 在路由中使用 HTTP 动词

还可以在你的路由规则中使用 HTTP 动词（请求方法），当你在创建 RESTful 应用时特别有用。 你可以使用标准的 HTTP 动词（GET、PUT、POST、DELETE、PATCH），也可以使用自定义的动词 （例如：PURGE），不区分大小写。你需要做的就是在路由数组后面再加一个键，键名为 HTTP 动词。例如:

```
'products'     => array(
   'put'  => 'Index/insert',
),
```

上例中，当发送 PUT 请求到 "products" 这个 URI 时，将会调用 Index::insert() 方法。

当然，使用 HTTP 动词是可选的。

