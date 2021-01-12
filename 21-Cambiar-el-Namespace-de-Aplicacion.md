## 21 Cambiar el Namespace de Aplicacion
* Comprobar el fichero `composer.json`.
* Ir al apartado `autoload`:
```json
        "autoload": {
            "psr-4": {
                "App\\": "app/"
            },
            "classmap": [
                "database/seeds",
                "database/factories"
            ]
        },
```
* Dentro de la opción `psr-4` se indica el nombre de la aplicacion `App` y la carpeta donde se encuentra `app`.

* Ver el fichero `Controller.php` dentro de la carpeta `app\Http\Controllers` como ejemplo:
```php
    <?php

    namespace App\Http\Controllers;

    use Illuminate\Foundation\Auth\Access\AuthorizesRequests;
    use Illuminate\Foundation\Bus\DispatchesJobs;
    use Illuminate\Foundation\Validation\ValidatesRequests;
    use Illuminate\Routing\Controller as BaseController;

    class Controller extends BaseController
    {
        use AuthorizesRequests, DispatchesJobs, ValidatesRequests;
    }
```
* Namespace: `App\Http\Controllers` donde va la clase `Controller` (`App` se escribe en mayuscula aunque la carpeta se escriba `app` en minuscula).
* Clases externas (se llaman mediante `use`):
	* `AuthorizesRequests` dentro de `Illuminate\Foundation\Auth\Access`.
	* `DispatchesJobs` dentro de `Illuminate\Foundation\Bus`.
	* `ValidatesRequests` dentro de `Illuminate\Foundation\Validation`.
	* `Controller` dentro de `Illuminate\Routing` renombrado como `BaseController` para no confundirlo con la propia clase `Controller` (se crea un alias usando `as`).

* Para cambiar el nombre de la aplicacion `App` a `Proyecto`, se ejecuta desde el terminal `php artisan app:name Proyecto`. De esta manera, se cambia el namespace de todos los ficheros afectados de la aplicacion.
