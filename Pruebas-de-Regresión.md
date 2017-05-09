## Pruebas de Regresión
Se han implementado algunas pruebas con minitest a modelos, controladores y pruebas de regresión.

* Sigue los mismos pasos para la creación de una aplicación de pruebas con **sip**, hasta la creación de la base de datos.  Ver <https://github.com/pasosdeJesus/sip/wiki/Aplicaci%C3%B3n-de-prueba>
* Crea una base de datos para pruebas:
``` sh
  cd test/dummy
  RAILS_ENV=test rake db:drop
  RAILS_ENV=test rake db:setup
  RAILS_ENV=test rake sip:indices
```
* Ejecuta las pruebas desde el directorio del motor con:
```sh
  bundle exec rails test
```
