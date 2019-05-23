
Comienza por cambiar en su `Gemfile` la versión de rails por ejemplo por:
```Gemfile
gem 'rails', '~> 6.0.0.rc1'
```

En el mismo archivo quitar gemas que ya no se necesitan en Rails 6 (como `minitest-rails-capybara` que se explica más adelante), cambiar aquellas que soportan rails 6 en algúna rama o repositorio diferente  (por ejemplo `chosen-rails` como se explica más adelante) hasta que funcione bien  `bundle update; bundle install`.

Es recomendable después sacar copia de algunos archivos como (`config/application.rb`, `config/routes.rb`, `config/environment.rb`, `config/initializers/inflectors.rb`) y ejecutar:
```sh
bin/rails app:update
```
Teniendo cuidado de mezclar los archivos en los que usted haya hechos configuraciones adicionales y remplazando los que no.

Finalmente como en Rails 6 si funcionan bien las pruebas al sistema, si había hecho pruebas con `minitest-rails-capybara` por ejemplo en el directorio `test/integration` muevalas a `test/system` y modifiquelas (como se explica más adelante).


Hemos notado:

- Incompatibilidad de la gema `minitest-rails-capybara` que ya no se debe requerir para pruebas, porque en Rails 6 operan bien pruebas del sistema con `poltergeist` como está bien documentado en <https://edgeguides.rubyonrails.org/testing.html> (la gema `webdrivers` inicialmente no tiene soporte para OpenBSD). El cambio se resume en https://chriskottom.com/blog/2017/04/full-stack-testing-with-rails-system-tests/

- La ejecución suele requerir que se establezca `config.hosts`, por ejemplo en `config/application.rb` agregando:
  ```
  config.hosts << ENV['CONFIG_HOSTS'] ? ENV['CONFIG_HOSTS'] : '127.0.0.1'
  ```
  y ejecutando servidor de desarrollo con `CONFIG_HOSTS=mi.servidor.org bin/rails s`, pruebas con
  `CONFIG_HOSTS=127.0.0.1 bin/rails test` (algunas pruebas al sistema requerirán (CONFIG_HOSTS=www.example.com bin/rails test`)

- Dado que Rails 6 usa `webpacker` como gema por omisión para manejar recursos Javascript, y que también puede manejar de manera modular otros recursos (como imagenes y hojas de estilo) para facilitar separar aplicación de interfaz de aplicación al lado del servidor, nos parece oportuno habilitarla y empezar a usarla:
  1. Instalar `yarn`
  2. Agregar en `Gemfile` la línea `gem 'webpacker'` y ejecutar `bundle install`
  3. Desde el directorio donde puede correr aplicación (`/` en aplicaciones y `test/dummy` en motores) ejecutar:
  ```sh
  CXX=c++ bin/rails webpacker:install 
  ```
  4. Agregar lo nuevo al repositorio git (excepto el contenido de node_modules).
  Tras esto todo debe seguir operando porque el directorio `app/assets/` seguirá siendo manejado por sprockets.  Para realmente usar webpacker puede ir pasando y convirtiendo lo del directorio `/app/assets/javascript` a `app/javascript` (que por omisión es el directorio manejado por `webpacker`) así como ir remplazando gemas que sólo incluían javascript (como rails-jquery) o CSS (como bootstrap o font-awesome) por los paquetes npm manejados por yarn y webpacker.   Si incluso desea separar aún más la aplicación de la interfaz de la aplicación al lado del servidor, puede renombrar app/javascript por app/interfaz e ir pasando hojas de estilo e imágenes.   Ver detalles en  https://medium.com/@coorasse/goodbye-sprockets-welcome-webpacker-3-0-ff877fb8fa79
- La gema `chosen-rails` no tiene actividad desde Ago.2018 y no soporta Rails 6 (ver https://github.com/varyonic/chosen-rails/commit/48c457fc9ef1c4c573b4dcdb9dc07034b46ed6b4) y podría tener otros problemas que no están siendo atendidos. Mientras la emplea con webpacker, provisionalmente usar:
  ```
  gem 'chosen-rails', git: 'https://github.com/vtamara/chosen-rails.git', branch: 'several-fixes'
  ```


