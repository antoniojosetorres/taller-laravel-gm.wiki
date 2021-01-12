## 14 Configurar Base de Datos en Laravel
* Editar fichero `.env`.
* Los parámetros a cambiar son:  
```
    DB_HOST=127.0.0.1
    DB_DATABASE=laravel
    DB_USERNAME=root
    DB_PASSWORD=
```
* Para el entorno de desarrollo:  
	* `DB_HOST`: dirección IP de `localhost`.
	* `DB_DATABASE`: nombre de la base de datos, por ejemplo `laravel`.
	* `DB_USERNAME`: usuario `root`.
	* `DB_PASSWORD`: se deja en blanco porque no hay contraseña en phpMyAdmin.

* Crear la base de datos en phpMyAdmin:
	* Ir a `Bases de datos > Crear base de datos`.
	* Escribir `laravel` (por ejemplo).
	* Pulsar boton `Crear`.
