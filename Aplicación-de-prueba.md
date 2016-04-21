Cree un usuario para la base de datos (remplace nuevaclave por la clave que le pondrá)
```
$ doas su - _postgresql
$ dropuser -Upostgres -h /var/www/var/run/postgresql/ sipdes
$ createuser -Upostgres -h /var/www/var/run/postgresql/ -s sipdes
$ psql -Upostgres -h 
psql (9.4.6)
Type "help" for help.
postgres=# alter user sipdes with password 'nuevaclave';
postgres=# \q
$ ^D
```
Para facilitar interacción con las bases de datos del usuario ```sipdes``` y que no requiera clave para operar, agregue el usuario y la clave que asignó en el archivo ~/.pgpass:
```
echo "*:*:*:sipdes:nuevaclave" >> ~/.pgpass
```
Copie la plantilla de configuración de la base de datos y modifiquela con la nueva clave que asignó:
```
$ cd spec/dummy
$ cp config/database.yml.plantilla config/database.yml
$ vi config/database.yml
```
En el editor remplace la clave de ejemplo (```miclave```) por la que haya asignado al usuario.

A continuación cree la base de datos
```
cd spec/dummy
rake db:drop db:setup
rails s
```
Y usela con un navegador en http://127.0.0.1:3000, puede ingresar con el usuario ```sip``` y la clave ```sip123```

