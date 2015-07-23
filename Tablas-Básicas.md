
Una tabla básica tiene por lo menos: 
- ```id``` (por defecto un entero autoincremental, pero puede ser otro tipo)
- ```nombre``` (por defecto máximo de 500 caracteres, obligatorio, unicidad y mayúsculas),
- ```observaciones``` (por defecto máximo de 5000 caracteres)

Las acciones ```index``` y ```show``` presentan los nombres de campos usando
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
cp db/datos-basicas.sql ../../db/datos-basicas.sql
```

Para que las tareas rake funcionen,  su motor o aplicación descendiente de sip debe definir en ```ability.rb```:
- ```@@tablasbasicas```: Con listado de tablas básicas, cada una especificada como un arreglo de 2, prefijo y tabla
- ```@@basicas_id_noauto```: Con listado de tablas básicas cuyo id no es entero autoincremental
- ```@@nobasicas_indice_seq_con_id```: Con listado de tablas no básicas pero que tienen un índice que requiere actualización.
- ```@@tablasbasicas_prio```: Con listado de tablas básicas que deben volcarse primero (para mantener integridad ref).

Además si hace un motor es recomendable que defina constantes relacionadas con los anteriores con las tablas propias del motor: ```BASICAS_PROPIAS, BASICAS_ID_NOAUTO, NOBASICAS_INDSEQID, BASICAS_PRIO```