## Advanced

### Autoload
In addition to automatically loading the Controller and Model classes, Kotori.php automatically loads files according to the PSR4 specification. [PSR-4: Autoloader](http://www.php-fig.org/psr/psr-4/)

### Logging
Kotori.php provides a simple log class, you can graded record all kinds of information, currently provides two levels of Normal and Sql. The logs are stored in the `app/logs` directory, with the prerequisite that the directory is writable. Logs is stored on a daily basis.