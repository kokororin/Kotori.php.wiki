# Kotori.php使用手册

- [序言](https://github.com/kokororin/Kotori.php/wiki/Introduction)
   * [版权申明](https://github.com/kokororin/Kotori.php/wiki/Introduction#%E7%89%88%E6%9D%83%E7%94%B3%E6%98%8E)
   * [其它申明](https://github.com/kokororin/Kotori.php/wiki/Introduction#%E5%85%B6%E5%AE%83%E7%94%B3%E6%98%8E)
- [基础](https://github.com/kokororin/Kotori.php/wiki/Basics)
   * [简介](https://github.com/kokororin/Kotori.php/wiki/Basics#%E7%AE%80%E4%BB%8B)
   * [环境要求](https://github.com/kokororin/Kotori.php/wiki/Basics#%E7%8E%AF%E5%A2%83%E8%A6%81%E6%B1%82)
   * [目录结构](https://github.com/kokororin/Kotori.php/wiki/Basics#%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84)
   * [开发规范](https://github.com/kokororin/Kotori.php/wiki/Basics#%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83)
   * [开发建议](https://github.com/kokororin/Kotori.php/wiki/Basics#%E5%BC%80%E5%8F%91%E5%BB%BA%E8%AE%AE)
   * [入口文件](https://github.com/kokororin/Kotori.php/wiki/Basics#%E5%85%A5%E5%8F%A3%E6%96%87%E4%BB%B6s)

- [配置](https://github.com/kokororin/Kotori.php/wiki/Configuration)
   * [配置加载](https://github.com/kokororin/Kotori.php/wiki/Configuration#%E9%85%8D%E7%BD%AE%E5%8A%A0%E8%BD%BD)
   * [读取配置](https://github.com/kokororin/Kotori.php/wiki/Configuration#%E8%AF%BB%E5%8F%96%E9%85%8D%E7%BD%AE)
   * [所有配置项](https://github.com/kokororin/Kotori.php/wiki/Configuration#%E6%89%80%E6%9C%89%E9%85%8D%E7%BD%AE%E9%A1%B9)

- [URL](https://github.com/kokororin/Kotori.php/wiki/URL)
   * [使用须知](https://github.com/kokororin/Kotori.php/wiki/URL#%E4%BD%BF%E7%94%A8%E9%A1%BB%E7%9F%A5)
   * [服务器配置](https://github.com/kokororin/Kotori.php/wiki/URL#%E6%9C%8D%E5%8A%A1%E5%99%A8%E9%85%8D%E7%BD%AE)
   * [URL格式](https://github.com/kokororin/Kotori.php/wiki/URL#url%E6%A0%BC%E5%BC%8F)

- [控制器](https://github.com/kokororin/Kotori.php/wiki/Controller)
   * [什么是控制器？](https://github.com/kokororin/Kotori.php/wiki/Controller#%E4%BB%80%E4%B9%88%E6%98%AF%E6%8E%A7%E5%88%B6%E5%99%A8)
   * [让我们试试看：Hello World！](https://github.com/kokororin/Kotori.php/wiki/Controller#%E8%AE%A9%E6%88%91%E4%BB%AC%E8%AF%95%E8%AF%95%E7%9C%8Bhello-world)
   * [通过 URI 分段向你的方法传递参数](https://github.com/kokororin/Kotori.php/wiki/Controller#%E9%80%9A%E8%BF%87-uri-%E5%88%86%E6%AE%B5%E5%90%91%E4%BD%A0%E7%9A%84%E6%96%B9%E6%B3%95%E4%BC%A0%E9%80%92%E5%8F%82%E6%95%B0)
   * [Url生成](https://github.com/kokororin/Kotori.php/wiki/Controller#url%E7%94%9F%E6%88%90)
   * [AJAX返回](https://github.com/kokororin/Kotori.php/wiki/Controller#ajax%E8%BF%94%E5%9B%9E)
   * [跳转](https://github.com/kokororin/Kotori.php/wiki/Controller#%E8%B7%B3%E8%BD%AC)
   * [接受安全的变量](https://github.com/kokororin/Kotori.php/wiki/Controller#%E6%8E%A5%E5%8F%97%E5%AE%89%E5%85%A8%E7%9A%84%E5%8F%98%E9%87%8F)
   * [控制器间相互调用](https://github.com/kokororin/Kotori.php/wiki/Controller#%E6%8E%A7%E5%88%B6%E5%99%A8%E9%97%B4%E7%9B%B8%E4%BA%92%E8%B0%83%E7%94%A8)
   * [以 CLI 方式运行](https://github.com/kokororin/Kotori.php/wiki/Controller#%E4%BB%A5-cli-%E6%96%B9%E5%BC%8F%E8%BF%90%E8%A1%8C)
   * [错误页面](https://github.com/kokororin/Kotori.php/wiki/Controller#%E9%94%99%E8%AF%AF%E9%A1%B5%E9%9D%A2)

- [模型](https://github.com/kokororin/Kotori.php/wiki/Model)
   * [什么是模型？](https://github.com/kokororin/Kotori.php/wiki/Model#%E4%BB%80%E4%B9%88%E6%98%AF%E6%A8%A1%E5%9E%8B)
   * [剖析模型](https://github.com/kokororin/Kotori.php/wiki/Model#%E5%89%96%E6%9E%90%E6%A8%A1%E5%9E%8B)
   * [加载模型](https://github.com/kokororin/Kotori.php/wiki/Model#%E5%8A%A0%E8%BD%BD%E6%A8%A1%E5%9E%8BF)

- [视图](https://github.com/kokororin/Kotori.php/wiki/View)
   * [渲染](https://github.com/kokororin/Kotori.php/wiki/View#%E6%B8%B2%E6%9F%93)
   * [继承](https://github.com/kokororin/Kotori.php/wiki/View#%E7%BB%A7%E6%89%BF)

- [数据库](https://github.com/kokororin/Kotori.php/wiki/Database)

- [系统常量](https://github.com/kokororin/Kotori.php/wiki/Constant)

- [路由](https://github.com/kokororin/Kotori.php/wiki/Router)
   * [什么是路由](https://github.com/kokororin/Kotori.php/wiki/Router#%E4%BB%80%E4%B9%88%E6%98%AF%E8%B7%AF%E7%94%B1)
   * [设置你自己的路由规则](https://github.com/kokororin/Kotori.php/wiki/Router#%E8%AE%BE%E7%BD%AE%E4%BD%A0%E8%87%AA%E5%B7%B1%E7%9A%84%E8%B7%AF%E7%94%B1%E8%A7%84%E5%88%99)
   * [例子](https://github.com/kokororin/Kotori.php/wiki/Router#%E4%BE%8B%E5%AD%90)
   * [回调函数](https://github.com/kokororin/Kotori.php/wiki/Router#%E5%9B%9E%E8%B0%83%E5%87%BD%E6%95%B0)

- [高级功能](https://github.com/kokororin/Kotori.php/wiki/Advanced)
   * [自动加载](https://github.com/kokororin/Kotori.php/wiki/Advanced#%E8%87%AA%E5%8A%A8%E5%8A%A0%E8%BD%BD)
   * [日志记录](https://github.com/kokororin/Kotori.php/wiki/Advanced#%E6%97%A5%E5%BF%97%E8%AE%B0%E5%BD%95)