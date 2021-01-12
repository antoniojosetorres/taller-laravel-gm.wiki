## 18 Creando Nueva Migracion para las Tareas (tasks)
* El ejemplo está basado en el tutorial _Intermediate Task List_ de la version 5.2 de Laravel.
* Ejecuta desde el terminal `php artisan make:migration create_tasks_table`.  
* Añadir 3 nuevos campos debajo de `id` (necesarios en el ejemplo):
```php
            $table->integer('user_id')->unsigned();
            $table->string('name');
            $table->boolean('completed')->default(false);
```
* Añadir como último campo:
```php
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
```
* Ejecutar desde el terminal `php artisan migrate`.
