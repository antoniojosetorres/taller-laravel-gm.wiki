## 17 Migracion de la Tabla users
* Añadir dos nuevos campos debajo de `password` (necesarios en el ejemplo):
```php
            $table->integer('type')->default(2);
            $table->boolean('active')->default(true);
```
* Ejecutar `php artisan migrate`.
* Comprobar en phpMyAdmin que se han creado las tablas y los campos correspondientes.
* En caso de error puede deshacerse la migracion desde el terminal mediante `php artisan migrate:rollback`.
