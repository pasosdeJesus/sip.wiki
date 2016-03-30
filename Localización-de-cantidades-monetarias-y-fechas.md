Emplear tipos estándar en base de datos (i.e  ```:decimal, precision: 20, scale: 2``` para cantidades monetarias (e.g 4333.33) e ISO 8601 para fechas (e.g '2016-03-13').

Sin embargo para los usuarios del sistema de información debería ser natural utilizar las convenciones de su país.  

En SIP se ha extendido ActiveRecord::Base para poder indicar:
* campos numéricos con decimales (por ejemplo cantidades monetarias) que deben presentarse con las convenciones del locale de la aplicación (definidas en I18n::t('numeric')
* Campos de fecha que deben presentarse en formato estilo '05/Mar/2016'

## Campos númericos con decimales localizados
Si en la base de datos hay un campo ```saldo``` declare que se podrá presentar o recibir localizado en el módelo con:
```
flotante_localizado :saldo
```

Esto agregará la posibilidad de presentar saldo_localizado o escribir en este, haciendo las conversiones del locale.

Para validaciones en el modelo puede seguir usando ```saldo```, pero en vistas y donde aplique en el controlador podrá usar ```saldo_localizado``` (por ejemplo en el formulario y por tanto en la lista blanca de parametros por recibir). 

## Campos de fecha por presentar en formato ddMyyyy

Si en la base de datos hay un campo ```fechainicio``` declare que se podrá presentar o recibir localizado en el módelo con:
```
fecha_ddMyyyy :fechainicio
```

Esto permitirá presentarlo/recibirlo localizado con ```fechainicio_ddMyyyy```

Por el momento no se implementa de manera más general por las diferencias de formatos entre rails y datepicker.   El formato que usará datepicker se puede especificar en config/application.rb con ```config.x.formato_fecha```
