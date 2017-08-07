## Configuration

### Loading Configuration

The project configuration needs to be passed in the entry file.

```php
require __DIR__ . '/../vendor/autoload.php';

$config['APP_DEBUG'] = true; // debug mode
$config['APP_NAME'] = 'app'; // application name
$config['APP_NAME'] = array(
          '1.kotori.php' => 'module1',
          '2.kotori.php' => 'module2'
); // or multi-domain mode

$app = new \Kotori\App($config);

$app->run();
```

### Reading Configuration

You can use `$this->config->get(YOUR_CONFIG_KEY)` to read the configuration in the controller, model, and view.


### All configuration items

| key     | description               | default value        |
|------------|--------------      |-----------------|
| APP_DEBUG  | Debug mode           | true            |
| APP_NAME   | Application name     | 'app'         |
| DB         | Databases         | NULL           |
| URL_MODE   | URL Mode          | 'QUERY_STRING'  |
| TIME_ZONE  | Time Zone          | 'Asia/Shanghai' |
| ERROR_TPL  | Error Template         | NULL             |
| URL_ROUTE  | Routes                 | NULL              |