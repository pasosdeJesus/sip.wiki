Asegurate de tener un ambiente con Ruby on Rails recomendamos:
```http://dhobsd.pasosdejesus.org/Ruby_on_Rails_en_OpenBSD.html```

Crea un usuario para la base de datos (remplaza ```nuevaclave``` por la clave que le pondás)
```
$ doas su - _postgresql
$ createuser -Upostgres -h /var/www/var/run/postgresql/ -s sipdes
$ psql -Upostgres -h /var/www/var/run/postgresql/
psql (9.4.6)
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
$ cd spec/dummy
$ cp config/database.yml.plantilla config/database.yml
$ vi config/database.yml
```
En el editor remplaza la clave de ejemplo (```miclave```) por la que hayas asignado al usuario ```sipdes```.

A continuación desde el mismo directorio ```spec/dummy``` crea la base de datos
```
rake db:setup
rake sip:indices
```

Finalmetne inicia la aplicación, por ejemplo asociandola al puerto 3000 (por omisión) de la IP del servidor donde operas (en este ejemplo 192.168.1.3) con:
```
rails s -b192.168.1.3
```

Usa la aplicación con un navegador en http://192.168.1.3:3000, puedes ingresar con el usuario ```sip``` y la clave ```sip123```

