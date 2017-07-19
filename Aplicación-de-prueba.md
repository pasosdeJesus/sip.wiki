Asegurate de contar con los [Requerimientos](https://github.com/pasosdeJesus/sip/wiki/Requerimientos)

Crea un usuario para la base de datos (remplaza ```nuevaclave``` por la clave que le pondás)
```
$ doas su - _postgresql
$ createuser -Upostgres -h /var/www/var/run/postgresql/ -s sipdes
$ psql -Upostgres -h /var/www/var/run/postgresql/
psql (9.6.1)
Type "help" for help.
postgres=# ALTER USER sipdes WITH PASSWORD 'nuevaclave';
postgres=# \q
$ exit
```
Para facilitar interacción con las bases de datos del usuario ```sipdes``` (o el que prefieras) y que no solicite clave para operar, agrega el usuario y la clave que asignaste al archivo ```~/.pgpass```:
```
echo "*:*:*:sipdes:nuevaclave" >> ~/.pgpass
```
Copia la plantilla de configuración de la base de datos y modificala con la nueva clave que asignaste (y el usuario si lo cambiaste y si lo deseas puees cambiar nombres de base de datos, o ubicación del socket de PostgreSQL):
```
$ cd test/dummy
$ cp config/database.yml.plantilla config/database.yml
$ vi config/database.yml
```
En el editor remplaza la clave de ejemplo (```miclave```) por la que hayas asignado al usuario ```sipdes```.

A continuación desde el mismo directorio ```test/dummy``` crea la base de datos
```
bin/rails db:setup
bin/rails sip:indices
```

Finalmetne inicia la aplicación, por ejemplo asociándola al puerto 3000 (por omisión) de la IP del servidor donde operas (en este ejemplo 192.168.1.3) con:
```
bin/rails s -b 192.168.1.3
```

Usa la aplicación con un navegador en http://192.168.1.3:3000, puedes ingresar con el usuario ```sip``` y la clave ```sip123```

