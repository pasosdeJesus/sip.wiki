
Una tabla básica representa un tipo de dato por utilizar en un sistema de información con unas pocas opciones, cada una con un nombre (por ejemplo país, tipo de documento de identidad, etc.). Incluye lo que en otros sistemas de información se llama _parámetros de la aplicación_ y _vocabularios controlados_.

# Generador de nuevas tablas básicas

Las nuevas tablas básicas y bastantes de los cambios requeridos se recomienda iniciarlos con la tarea ```rake sip:tablabasica```  

# Modelo

A nivel de tabla en la base de datos tiene por lo menos: 
- ```id``` (por defecto un entero autoincremental, pero puede ser otro tipo)
- ```nombre``` (por defecto máximo de 500 caracteres, obligatorio, se recomienda unicidad y mayúsculas),
- ```observaciones``` (por defecto máximo de 5000 caracteres)

El modelo en Rails debe incluir el módulo ```Sip::Basica``` que tendrá en cuenta esto y otros detalles.  Si una tabla básica no requiere unicidad de nombres debe definirse la constante ```Nombresunicos=false```  Ver por ejemplo tablas básicas, departamentos, municipios y clases.

# Datos por defecto

Se recomienda ubicar datos básicos de las tablas propias del motor en ```db/datos-basicas.rb```
Si deben hacerse cambios a datos de tablas básicas de motores que se carguen se recomienda hacerlo en ```db/cambios-basicas.rb```

En una aplicación los datos básicos de los motores que la aplicación use se cargarán desde ```db/seed.rb``` con la función ```Sip::carga_semillas_sql```

Cuando se modifiquen desde la aplicación los datos básicos de tablas propias de una aplicación puede generar nuevamente db/datos-basicas.sql ejecutando la tarea ```rake sip:vuelcabasicas```

# Migraciones

Además de  la migración inicial para crear la tabla básica y una migración por cada actualización a la estructura de la tabla, se recomienda:
* Una migración para incluir los datos por defecto iniciales
* Una migración por cada modificación a los datos por defecto de la tabla básica --y la respectiva modificación a las semillas de db/datos-basicas.rb y db/cambios-basicas.rb, de forma que estos últimos consten únicamente de INSERT (y si acaso UPDATE para sobrellevar integridad referencial) tengan el estado esperado más reciente de los datos por defecto de las tablas básicas.

# Listado de tablas básicas

Unas tareas rake para actualizar índices, volcar tablas y la creación automática de rutas dependen de algunos listados que deben definirse en  ```ability.rb``` (ubicado en app/models en aplicaciones y en app/models/mimotor en motores):
- ```@@tablasbasicas```: Con listado de tablas básicas, cada una especificada como un arreglo de 2, prefijo y tabla
- ```@@basicas_id_noauto```: Con listado de tablas básicas cuyo id no es entero autoincremental
- ```@@nobasicas_indice_seq_con_id```: Con listado de tablas no básicas pero que tienen un índice que requiere actualización.
- ```@@tablasbasicas_prio```: Con listado de tablas básicas que deben volcarse primero (para mantener integridad ref).

Además especialmente si hace un motor es recomendable que defina constantes relacionadas con los anteriores con las tablas propias del motor: ```BASICAS_PROPIAS, BASICAS_ID_NOAUTO, NOBASICAS_INDSEQID, BASICAS_PRIO``` para que puedan ser referenciadas facilmente desde el ability.rb de otros motores o aplicaciones.

# Controlador

A nivel de controlador las acciones ```index``` y ```show``` presentan los nombres de campos usando
el método de clase ```human_attribute_name(campo)```
Los valores de cada campo los genera con el método ```presenta``` del modelo. 
Este método por defecto genera:
* Booleanos como si y no
* Campos que sean llaves foraneas con el método ```presenta_nombre``` de 
  la tabla relacionada
* Asociaciones ```has_many``` en tablas combinadas concatendando los nombres
  (mediante ```presenta_nombre```) y separando con ';'
* Otros campos como cadena

En los modelos puede sobrecargar los métodos de objeto ```presenta_nombre```
y ```presenta```, así como definir traducciones o sobrecargar el método de clase
```human_attribute_name``` para personalizar más.

En el formulario de edición/creación como controles de edición se usaran:
* Campos de selección para llaves foraneas
* Campos de selección múltiple para asociaciones ```has_many```
* Campos de feha para campos con tipo ```:date```
* Campos enteros para campos con tipo ```:integer```
* Campos de texto para los demás casos.

Sin embargo puede personalizarse el control para edición para un campo
digamos con nombre ```tfuente``` creando en la aplicación la vista parcial ```app/views/sip/admin/basicas/_tfuente.html.erb```

### Actualización de indices y volcado de datos

La actualización de índice se hace con 
```
rake sip:indices
```
Y el volcado de los datos de las tablas básicas (en db/datos_basicas.sql):
```
rake sip:vuelcabasicas
```
Aunque si está desarrollando un motor y deja bien los datos de las tablas básicas en la aplicación de pruebas puede copiarlos a la ubicación recomendada con:
```
cd spec/dummy
RAILS_ENV=test rake sip:vuelcabasicas
diff ../../db/datos-basicas.sql db/datos-basicas.sql
```
e integrar los cambios necesarios, preferiblemente con:
```
cp db/datos-basicas.sql ../../db/datos-basicas.sql
```
Esta forma de integración es ideal pero no siempre es posible por ejemplo por temas de integridad referencial que requieran deshabilitar al comienzo de db/datos-basicas.sql y rehabilitar al final.  Ver ejemplo el caso de  sivel2_gen

