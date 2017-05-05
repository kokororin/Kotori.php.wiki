## Database

The database class uses Medoo.

[For more information, please click here](http://medoo.in/doc)

After you have configured several constants for the database in the entry file, you can invoke the database layer in a singleton mode, support single database, or multiple databases.

single database
```
    'DB' => array(
        'THE NAME YOU WANTED' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'test',
            'TYPE' => 'mysql',
            'PORT' => 3306,// not necessary
            'CHARSET' => 'utf8'// not necessary
        ),
    )
```

Use `$this->db` to get the database instance

multiple databases
```
    'DB' => array(
        'test' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'test',
            'TYPE' => 'mysql',
        ),
        'dist' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'dist',
            'TYPE' => 'mysql',
        ),
        'dev' => array(
            'HOST' => '127.0.0.1',
            'USER' => 'root',
            'PWD' => '123456',
            'NAME' => 'dev',
            'TYPE' => 'mysql',
        ),
    )
```
Use `$this->db($key)` to get a database instance, such as `$this->db('test')`, `$this->db ('dist')`.