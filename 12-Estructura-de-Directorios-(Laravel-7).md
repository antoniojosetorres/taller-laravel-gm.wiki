## 12 Estructura de Directorios (Laravel 7)
```
    [app]
        [Console]   //consola
            Kernel.php
        [Exceptions]   //excepciones
            Handler.php
        [Http]
            [Controllers]   //controladores
                [Auth]
                Controller.php
            [Middleware]
            Kernel.php
        [Providers]
            RouteServiceProvider.php
        User.php
    [bootstrap]
        [cache]
		app.php
    [config]   //configuracion
    [database]   //base de datos
        [factories]
        [migrations]   //migraciones
        [seeds]
    [public]
        [css]
        [js]
        index.php
    [resources]   //recursos
        [js]
        [lang]   //idioma
            [en]   //ingles
                auth.php
                pagination.php
                passwords.php
                validation.php
        [sass]
        [views]   //vistas
            welcome.blade.php  
    [routes]   //rutas
        api.php
        channels.php
        console.php
        webs.php
    [storage]   //almacenamiento
        [app]
            [public]
        [framework]
            [cache]
            [sessions]
            [views]
        [logs]
    [tests]   //pruebas
    [vendor]   //proveedor (complemento)
```

* _(Recomendado)_ Crear carpeta `[Models]` dentro de la carpeta `[app]` para incluir nuestros modelos.  
* En versiones de Laravel anteriores a la 7:  
```
    [resources]
        [assets]
            [js]
            [sass]
```
* En `routes/web.php` incluiremos nuestras rutas.
