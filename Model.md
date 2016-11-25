## 模型
模型对于那些想使用更传统的 MVC 模式的人来说是可选的。


### 什么是模型？

模型是专门用来和数据库打交道的 PHP 类。例如，假设你要写一个博客，那么你应该会有一个用于插入、更新以及获取博客数据的模型类。 这里是一个模型类的例子:
```php
namespace app\models;

use Kotori\Core\Model;

class Blog extends Model {

    public $title;
    public $content;
    public $date;

    public function __construct()
    {
        parent::__construct();
    }

    public function getUsers()
    {
        $query = $this->db->select("account", "*");
        return $query;
    }
}
```
### 剖析模型
模型类位于你的 app/models 目录下。具体文件名为{Modelname}

模型类的基本原型如下:
```php
namespace app\models;

use Kotori\Core\Model;

class {Modelname} extends Model {

    public function __construct()
    {
        parent::__construct();
    }

}
```
其中，{Modelname} 是类的名字，确保你的类**继承**\Kotori\Core\Model 基类。

### 加载模型
你的模型一般会在你的 控制器 的方法中加载并调用， 你可以使用下面的方法来加载模型:

```
$this->model->Blog->doSomeThing();
```


这里是一个例子，该控制器加载一个模型，并处理一个视图:


```php
namespace app\controllers;

use Kotori\Core\Controller;

class Blog extends Controller {

    public function blog()
    {
        $user_list = $this->model->Blog->getUsers();
        $this->view->assign('list',$user_list);
        $this->view->display();       
    }
}
```

该模型如下:
```php
namespace app\models;

use Kotori\Core\Model;

class Blog extends Model
{
    public function getUsers()
    {
        return 'something';
    }
}

```