![](https://github.com/herick1/cargofive-blog/blob/master/public/captures/cargofive.png)

* users (default + role)
* posts (id, author, title, body, slug, published_on, last_modified, status)
* comments (id, on_post, from_user, body, at_time)


Con el siguiente comando se crean todas las tablas del E/R:

``` PHP
php artisan migrate
``` 
te genere todas las tablas del modelo.