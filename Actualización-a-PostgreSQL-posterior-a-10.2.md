Desde PostgreSQL 10.3 cambió la forma de hacer copias de respaldo y de operar la ruta ```search_path```.

Por omisión se evita en el ```search_path``` el esquema ```public```.

Esto lo hicieron para mitigar que en instalaciones multiusuario un usuario con permiso de escritura en el esquema ```public``` cree allí funciones propias de PostgreSQL que puedan ser troyanos ejecutados por otros usuarios (incluyendo administradores).

Por lo mismo ahora en ```sip``` y en general en aplicaciones rails sobre PostgreSQL en servidores donde operen varios usuarios es preferible no asumir que ```public``` está en ```search_path``` y emplear de forma explícita ```public```. al llamar objetos que están en ese esquema y empelar ```pg_catalog``` de manera explícita para funciones del sistema.
