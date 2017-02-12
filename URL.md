## URL

### 使用须知

使用前确保已打开服务器的REWRITE功能，不然会404。

### 服务器配置

Apache配置：

```
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^(.*)$ index.php [L,E=PATH_INFO:$1]
</IfModule>
```
Nginx配置：
```
location / {
        try_files $uri @kotori;
}

location ~ /vendor {
    return 403;
}

location ~ /composer.(json|lock) {
    return 403;
}

location ~ /app {
    return 403;
}

location @kotori {
        set $static 0;
        if  ($uri ~ \.(css|js|jpg|jpeg|png|gif|ico|woff|eot|svg|css\.map|min\.map)$) {
            set $static 1;
        }
        if ($static = 0) {
            rewrite ^/(.*)$ /index.php?_i=$1;
        }
}
```
SAE配置：
```
handle:
- rewrite: if(!is_dir() && !is_file() && path~"^(.*)$") goto "/index.php/$1"
```

### URL格式

入口文件是应用的单一入口，对应用的所有请求都定向到应用入口文件，系统会从URL参数中解析当前请求的模块、控制器和操作，默认采用的是QUERT_STRING模式，保证最高兼容性。

> http://example.com/index.php?_i=路由名(/参数值)  QUERY_STRING模式
> http://example.com/路由名(/参数值)   PATH_INFO模式

**本文档以下默认采用PATH_INFO模式进行解释，不再阐述QUERY_STRING模式。**

关于参数，详见控制器部分。