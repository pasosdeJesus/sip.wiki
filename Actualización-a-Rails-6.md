
Hemos notado:
- Incompatibilidad de la gema 'minitest-rails-capybara' que ya no se debe requerir para pruebas, porque en Rails 6 se distinguen mejor pruebas de integración (entre controladores) y pruebas del sistema (interacción de un usuario con navegador), y las pruebas del sistema pueden usar webdrivers o poltergeist, como está bien documentado en https://edgeguides.rubyonrails.org/testing.html
- La ejecución suele requerir que se establezca `config.hosts`, por ejemplo en `config/application.rb` agregando:
  ```
  config.hosts << ENV['CONFIG_HOSTS']
  ```
  y ejecutando servidor de desarrollo con `CONFIG_HOSTS=mi.servidor.org bin/rails s`, pruebas con
  `CONFIG_HOSTS=www.example.com bin/rails test`
- La gema `chosen-rails` no tiene actividad desde Ago.2018 y no soporta Rails 6 (ver https://github.com/varyonic/chosen-rails/commit/48c457fc9ef1c4c573b4dcdb9dc07034b46ed6b4) y podría tener otros problemas que no están siendo atendidos. Provisionalmente usar:
  ```
  gem 'chosen-rails', git: 'https://github.com/vtamara/chosen-rails.git', branch: 'several-fixes'
  ```
- Nos parece oportuno habilitar `webpacker` que da modularidad respecto a la tubería de recursos (assets) de rails.  Para iniciarlo:
  1. Instalar `yarn`
  2. Agregar en `Gemfile` la línea `gem 'webpacker'` y ejecutar `bundle install`
  3. Desde el directorio donde puede correr aplicación (/ en aplicaciones y test/dummy en motores) ejecutar:
  ```sh
  CXX=c++ bin/rails webpacker:install 
  ```

Opcional:

- En aplicaciones donde se requiera más velocidad en generación de recursos (assets) (a cambio de la estabilidad de sass-rails) podría cambiarse `sass-rails` por `sassc-rails`.  De hacerse `sassc` en adJ se puede compilar con:  CXX=c++ doas gem install --install-dir /var/www/bundler/ruby/2.6 sassc



