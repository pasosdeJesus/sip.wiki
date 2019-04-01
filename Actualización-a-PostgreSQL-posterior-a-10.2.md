Desde PostgreSQL 10.3 se busca evitar usar el esquema ```public``` en el ```search_path```.

Por eso las copias de respaldo por omisión no lo hacen así.

Esto lo hicieron para mitigar que en instalaciones multiusuario un usuario con permiso de escritura en el esquema ```public``` cree allí funciones propias de PostgreSQL que puedan ser troyanos ejecutados por otros usuarios (incluyendo administradores).

Por lo mismo ahora en ```sip``` y en general en aplicaciones rails sobre PostgreSQL en servidores donde operen varios usuarios es preferible no asumir que ```public``` está en ```search_path``` y emplear de forma explícita ```public```. al llamar objetos que están en ese esquema y empelar ```pg_catalog``` de manera explícita para funciones del sistema.


Puede verse la ruta de búsqueda de objetos con:
```sql
 show search_path ;
```