## Routing

### What is route

The route is used to bind the URI to the controller, action.


### Setting your own routing rules

Set the url_route array in the entry file:
```
'url_route' => array(
  'product/([0-9]+)'=>'catalog/product_lookup',
);
```

In a route, the array key contains the URI to be matched, while the array value contains the destination it should be re-routed to. In the above example, if the literal word "product" is found in the first segment of the URL, and a number is found in the second segment, the "catalog" class and the "product_lookup" method are instead used.

### Examples

Here are a few routing examples:

```
'/' => 'Hello/index'
```
Routing binding for index page.

```
'journals' => 'blogs',
```
A URL containing the word "journals" in the first segment will be remapped to the "blogs" class.

```
'blog/joe' => 'blogs/users/34',
```
A URL containing the segments blog/joe will be remapped to the "blogs" class and the "users" method. The ID will be set to "34".

```
'product/([^/]+)'] => 'catalog/product_lookup',
```
A URL with "product" as the first segment, and anything in the second will be remapped to the "catalog" class and the "product_lookup" method.

```
'product/(([0-9]+)' => 'catalog/product_lookup_by_id/$1',
```
A URL with "product" as the first segment, and a number in the second will be remapped to the "catalog" class and the "product_lookup_by_id" method passing in the match as a variable to the function.

### Callbacks

You can also use callbacks in place of the normal routing rules to process the back-references. Example:
```
'products/([a-zA-Z]+)/edit/(\d+)' => function ($product_type, $id)
{
    return 'catalog/product_edit/' . strtolower($product_type) . '/' . $id;
},
```


### Using HTTP verbs in routes

It is possible to use HTTP verbs (request method) to define your routing rules. This is particularly useful when building RESTful applications. You can use standard HTTP verbs (GET, PUT, POST, DELETE, PATCH) or a custom one such (e.g. PURGE). HTTP verb rules are case-insensitive. All you need to do is to add the verb as an array key to your route. Example:

```
'products'     => array(
   'put'  => 'Product/insert',
),
```

In the above example, a PUT request to URI “products” would call the Product::insert() controller method.

Using HTTP verbs is of course, optional.

