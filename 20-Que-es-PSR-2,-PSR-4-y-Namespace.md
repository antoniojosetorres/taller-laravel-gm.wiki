## 20 Que es PSR-2, PSR-4 y Namespace
* **PSR-2** es la Guia de estilo de codigo. Está orientado a dar formato al código PHP.
	<https://github.com/jatubio/5minutos_laravel/wiki/Estandares-de-programacion.-PSR-2>
* PSR-2 sigue el estandar **PSR-1** (Estandar basico de estilos de codigo).
	<https://github.com/jatubio/5minutos_laravel/wiki/Estandares-de-programacion.-PSR-1-y-PSR-4>  
* **PSR-4** es el estandar de Autocarga. Esta orientado a facilitar la carga automática de clases.  

* Las rutas completas de los Namespaces deben ser: `VendorName\Namespace\ClassName`. Ejemplo:
```php 
    use Illuminate\Database\Schema\Blueprint;
    // VendorName: Illuminate
    // Namespace: Database\Schema
    // ClassName: Blueprint

    use Illuminate\Database\Migrations\Migration;
    // VendorName: Illuminate
    // Namespace: Database\Migrations
    // ClassName: Migration
```  
* En Laravel es opcional seguir los estándares PSR-1 y PSR-2 pero es recomendable seguir PSR-4.
