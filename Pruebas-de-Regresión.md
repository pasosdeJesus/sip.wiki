## Pruebas de Regresión
Se han implementado algunas pruebas con RSpec a modelos y pruebas de regresión.

* Sigue los mismos pasos para la creación de una aplicación de pruebas con **sip**, hasta la creación de la base de datos.  Ver <https://github.com/pasosdeJesus/sip/wiki/Aplicaci%C3%B3n-de-prueba>
* Instala globalmente algunas gemas requeridas:
``` sh
  doas gem install rspec
  doas gem install spork
  doas gem install codeclimate-test-reporter
```

* Crea una base de datos para pruebas:
``` sh
  cd spec/dummy
  RAILS_ENV=test rake db:drop
  RAILS_ENV=test rake db:setup
  RAILS_ENV=test rake sip:indices
```
* Ejecuta las pruebas desde el directorio del motor con:
```sh
  bundle exec rspec
```
