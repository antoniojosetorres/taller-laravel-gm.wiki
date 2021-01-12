## 24 Mas sobre las Relaciones entre Modelos
* Para usar la clave foránea `user_id`, esta se añade como segundo parametro:
```php
    ...
    public function tasks()
    }
        return $this->hasMany('App\Models\Task', 'user_id');
    }
```
