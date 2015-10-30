## 基础

### 简介
本框架是一个Controller-View框架，非MVC框架，部分代码来源于ThinkPHP和codeigniter。本文档使您快速熟悉本框架。
KotoriFramework无需任何安装，直接拷贝到你的电脑或者服务器的WEB运行目录下面即可。

### 环境要求

框架本身没有什么特别模块要求，具体的应用系统运行环境要求视开发所涉及的模块。KotoriFramework底层运行的内存消耗极低，而本身的文件大小也是轻量级的，因此不会出现空间和内存占用的瓶颈。

#### PHP版本要求

PHP5.4以上版本（支持PHP7）

#### 支持的服务器和数据库环境

* 支持Windows/Unix服务器环境
* 可运行于包括Apache、IIS和nginx在内的多种WEB服务器和模式
* 支持Mysql数据库和连接

### 目录结构

> htdocs  WEB部署目录（或者子目录）  
> ├─index.php         入口文件  
> ├─App                应用目录  
> └─Kotori.class.php  核心文件  

### 开发规范

* 类文件都是以.class.php为后缀（这里是指的KotoriFramework内部使用的类库文件，不代表外部加载的类库文件），使用驼峰法命名，并且首字母大写，例如 DbMysql.class.php；
* 确保文件的命名和调用大小写一致，是由于在类Unix系统上面，对大小写是敏感的；
* 类名和文件名一致（包括上面说的大小写一致），例如 UserController类的文件命名是UserController.class.php， InfoModel类的文件名是InfoModel.class.php， 并且不同的类库的类命名有一定的规范；
* 函数的命名使用小写字母和下划线的方式，例如 get_client_ip；
* 方法的命名使用驼峰法，并且首字母小写或者使用下划线“_”，例如 getUserName，_parseType，通常下划线开头的方法属于私有方法；
* 属性的命名使用驼峰法，并且首字母小写或者使用下划线“_”，例如 tableName、_instance，通常下划线开头的属性属于私有属性；
* 以双下划线“__”打头的函数或方法作为魔法方法，例如 __call 和 __autoload；
* 常量以大写字母和下划线命名，例如 HAS_ONE和 MANY_TO_MANY；
* 数据表和字段采用小写加下划线方式命名，并注意字段名不要以下划线开头，例如 test_user 表和 user_name字段是正确写法，类似 _username 这样的字段是不合规范的。

### 开发建议

* 遵循框架的命名规范和目录规范；
* 多看看日志文件，查找隐患问题；
* 养成使用input函数获取输入变量的好习惯；

### 入口文件

KotoriFramework采用单一入口模式进行项目部署和访问，无论完成什么功能，都通过入口文件进行请求。

#### 入口文件定义

入口文件主要完成：
* 定义项目路径（必须）
* 定义系统相关常量（可选）
* 载入框架核心文件（必须）