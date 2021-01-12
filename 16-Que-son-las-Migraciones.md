## 16 Que son las Migraciones
Las **migraciones** son como un control de versiones para la base de datos que permite modificar y compartir el esquema de la base de datos de la aplicacion.

* Ir a `[database]/[migrations]`.
* Comprobar fichero `2014_10_12_000000_create_users_table.php`.
* Este fichero permite crear una tabla `users` en la base de datos.
```php
    public function up()
    {
        Schema::create 'users', function (Blueprint $table)
        {
            $table->bigIncrements('id');
            $table->string('name');
            $table->string('email')->unique();
            $table->timestamp('email_verified_at')->nullable();
            $table->string('password');
            $table->rememberToken();
            $table->timestamps();
        });
    }
```
* El metodo `up()` se usa para añadir tablas nuevas, columnas o indices a la base de datos.
* El metodo `down()` se usa para eliminar tablas, columnas o indices de la base de datos.
* Los campos de la tabla `users` son:
	* `id`
	* `name`
	* `email`
	* `email_verified_at`
	* `password`

* La línea `$table->timestamps();` equivale a:  
	* `$table->timestamp('created_at');`
	* `$table->timestamp('updated_at');`
