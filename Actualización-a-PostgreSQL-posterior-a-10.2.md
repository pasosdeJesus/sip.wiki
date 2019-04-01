Desde PostgreSQL 10.3 se busca evitar usar el esquema ```public``` en el ```search_path``` como medida de seguridad que se explica en https://wiki.postgresql.org/wiki/A_Guide_to_CVE-2018-1058%3A_Protect_Your_Search_Path

Por eso las copias de respaldo por omisión ejecutan:
```sql
SELECT pg_catalog.set_config('search_path', '', false);
```

Esto lo hicieron para mitigar que en instalaciones multiusuario un usuario con permiso de escritura en el esquema ```public``` cree allí funciones propias de PostgreSQL que puedan ser troyanos ejecutados por otros usuarios (incluyendo administradores).

Por lo mismo ahora en ```sip``` y en general en aplicaciones rails sobre PostgreSQL en servidores donde operen varios usuarios es preferible no asumir que ```public``` está en ```search_path``` y emplear de forma explícita ```public```. al llamar objetos que están en ese esquema y emplear ```pg_catalog``` de manera explícita para funciones del sistema.

Puede verse la ruta de búsqueda de objetos con:
```sql
 show search_path ;
```

Esto no es consistente en rails 5.2.3 pues el valor de search_path cambia dependiendo de la operación así:

Al ejecutar bin/rails dbconsole:
```
sipdes_des=# show search_path ; 
   search_path
-----------------
 "$user", public
(1 row) 
```

Durante la ejecución de ```bin/rails db:seeds``` esta ruta de búsqueda queda en blanco:
```
(byebug) r=conexion.execute('show search_path')                               
#<PG::Result:0x00001f76cd4ec8d0 status=PGRES_TUPLES_OK ntuples=1 nfields=1 cmd_
(byebug) r[0]
{"search_path"=>""}
```

Pero durante la ejecución de ```bin/rails db:migrate```
{"search_path"=>"\"$user\", public"}


Esto podría ir facilitando conversión de las aplicaciones.
