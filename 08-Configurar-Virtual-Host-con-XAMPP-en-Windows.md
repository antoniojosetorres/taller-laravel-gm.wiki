## 08 Configurar Virtual Host con XAMPP en Windows
* Editar `u:\xampp\apache\conf\extra\httpd-vhosts.conf` y añadir las lineas:
```xml
    <VirtualHost *:80> 
        DocumentRoot "u:/xampp/htdocs/"
        ServerName localhost
    </VirtualHost>
    <VirtualHost *:80>
        DocumentRoot "u:/xampp/htdocs/[proyecto]/public"
        ServerName [dominio]
    </VirtualHost>
```
* Reiniciar Apache desde XAMPP.  
* Editar `c:/windows/system32/drivers/etc/hosts` y añadir la linea `127.0.0.1  [dominio]`.  
* En Chrome, abrir `http://[dominio]`.
