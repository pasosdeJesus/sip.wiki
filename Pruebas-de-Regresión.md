## Pruebas de Regresión en motor sip
Se han implementado algunas pruebas con minitest a modelos, controladores y pruebas de regresión.

* Sigue los mismos pasos para la creación de una aplicación de pruebas con **sip**, hasta la creación de la base de datos.  Ver <https://github.com/pasosdeJesus/sip/wiki/Aplicaci%C3%B3n-de-prueba>
* Crea una base de datos para pruebas:
  ``` sh
  cd test/dummy
  RAILS_ENV=test bin/rails db:drop db:setup db:migrate sip:indices
  ```
* Ejecuta las pruebas desde el directorio del motor con:
  ```sh
  cd ../..
  bin/rails test
  ```
* Si necesita depurar pruebas puede usar la gema `byebug` quitando el comentario que esta tiene en el archivo Gemfile y en la prueba donde quiere inicar la depuración usar `byebug`
* Para ejecutar las pruebas de un solo archivo, por ejemplo las de `test/models/usuario_test.rb` use:
  ```
  bin/rails test test/models/usuario_test.rb
  ```
* Y para ejecutar una sola de las pruebas de un archivo use el nombre del archivo y el nombre de la prueba, por ejemplo:
  ```
  bin/rails test test/models/usuario_test.rb valido
  ```