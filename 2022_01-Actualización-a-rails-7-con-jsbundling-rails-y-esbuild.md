Nos pareció importante:
* Alejarnos de webpacker porque requiere bastantes recursos computacionales y su configuración es compleja
* Experimentar con importmaps.  Encontramos que el transito a este requiere bastante esfuerzo en cambios (no soporta coffeescript y la mayoría de motores usan este lenguaje). 
* Encontrar una solución intermedia que permita: 
  * Emplear módulos, ES6, Turbo, mrujs y Stimulus de manera que se facilite migrar a esas tecnologías lo existente en CoffeScript y jQuery
  * En lo posible seguir distribuyendo Javascript de motores a aplicación mediante sprockets que nos parece simplifica respecto a publicar paquetes npm --que nos parece ruta interesante cuando tengamos librerías javascript con más utilidad que sólo la requerida por nuestros motores y aplicaciones.
  * Para migrar paulatinamente, seguir usando tanto como sea posible lo que se ha legado para el ambiente global de Javascript (incluyendo lo que hay en CoffeeScript y jQuery).

Encontramos viable el transito y uso de `jsbundling-rails` con `esbuild`, así como añadir mrujs, turbo y stimulus y anotamos varios componentes que deben irse cambiando para simplificar el transito a importmaps en sip y otros motores y aplicaciones que dependen de este:

1. Convertir coffeescript a Javascript
2. Quitar la dependencia de `jQuery` que tiene como pre-requisitos cambiar los plugins y las funcionalidades de jQuery:
    * 2.1 Cambiar control de autocompletación que en este momento está con `jquery-ui` desde `sip`. No encontramos un remplazo, aunque se ha experimentando con algún éxito con un control implementado desde ceros con el elemento `datalist` en HTML5.
    * 2.2 Cambiar uso de `cocoon` que depende de jquery.  Para esto se ha empezado a experimentar con stimulus+turbo
    * 2.3 Cambiar uso de `chosen` en diversos cuadros de selección desde `sip`.  No hemos encontrado un reemplazo equivalente en Javascript puro y chosen no tiene un camino de cambio.
    * 2.4 Cambiar uso de `gridstack` desde `mr519_gen`. Encontramos que las versiones recientes posteriores a 1.0.0 no requieren `jQuery` por lo que se propone actualizar a la versión más reciente.
    * 2.5 Cambiar $.ajax, $.post y demás por fetch --que es más complejo de lo esperado, pudiendo requerir cambios en controladores porque fetch no soporta el método js (que permitía al controlador enviar un javascript que era ejecutado en el cliente), llamando más al envio de HTML.
    * 2.6 En controladores cambiar uso de format.js (que sólo funcionaría con jQuery) con uno de los siguientes:
      * turbo
      * El fetch de mrujs (que en lo investigado hasta ahora requiere cambiar forma de manejar parámetros en controladores) o
      * El envio de formularios que tienen data-remote=true por parte de mrujs.
    * 2.7 Hemos notado que rails7 es más exigente con el token CSRF en las peticiones AJAX, es fácil de agregar como encabezado en peticiones jQuery $.ajax y como parte de los parámetros en $.post.  Pero sería mejor usar fetch.
    * 2.8 El envio automático de formularios con remote=true que antes se hacía con @rails/ujs ahora se hace con mrujs que ya no soporta script.

3. En lo nuevo que se haga:
  * Evitar jQuery
  * En el caso de aplicaciones agregar funcionalidad en `app/javascript` de una vez como módulo. 
  * En el caso de motores agregar `babel-transpiler` y agregar como módulo en `app/javascript/motor_es6.es6` que posiblemente facilitará futuro paso a app/javascript o empaquetamiento npm
  * Usar `jsbundling-rails` con `esbuild`
  * Usar `turbo-rails` y quitar `turbolinks` pasando de turbolinks a turbo los eventos
  * Agregar `stimulus-rails` para asegurar que no presenta conflictos

Por lo pronto para actualizar a rails7 nos ha resultado útil dividir el transito en dos grandes partes que llamamos al lado del servidor y al lado del cliente.

# A. Actualización de lo que corre al lado del servidor

* Emplear rama `rails7`
* Gemas: En `Gemfile` actualizar `rails` a >~ 7.0 y actualizar gemas dependientes de sip a rama `rails7`. Cambiar `#gem 'byebug'` por `gem 'debug'`. Ejecutar `bundle update; bundle`
* Cambiar versión en `lib/motor/version.rb`
* Cambiar en fuentes lo que requiere cambios en rails 7 al lado del servidor
  * En `bin/gc.sh` actualizar `db:structure:dump` por `db:schema:dump`
  * En modelos en relaciones `belongs_to` que no tienen `optional` agregar `optional: false`. 
    Ayuda: `find . -name "*rb" -exec grep -l "belongs_to" {} ';'`
  * Buscar `require_dependency` y cambiar por `require`. 
    Ayuda: `find . -name "*rb" -exec grep -l "require_dependency" {} ';'`
* Ejecutar `bin/rails app:update`. Tras esto, si es un motor, en `test/dummy/config/boot.rb` dejar:

        ENV["BUNDLE_GEMFILE"] ||= File.expand_path("../../../Gemfile", __dir__)
        require "bundler/setup" # Configurar gemas listadas en Gemfile                                  
        require "bootsnap/setup" # Acelerar tiempo de arranque dejando en colchón operaciones costosas                                                   
        $LOAD_PATH.unshift File.expand_path('../../../../lib', __FILE__)  
* En directorio de aplicación `config/application.rb` cambiar `config.load_defaults` por 7.0 y agregar 
  `g add config/initializers/new_framework_defaults_7_0.rb`
* Verificar que pasan pruebas de regresión con `minitest`


# B. Actualización de lo que corre al lado del cliente

* En `Gemfile` quitar `webpacker` y `turbolinks` y agregar `babel-transpiler`, `jsbundling-rails`, `sprockets-rails` y `turbo-rails`. Ejecutar `bundle update; bundle`
* En directorio de aplicación `package.json` quitar toda referencia a `webpacker`, `webpack` y `expose-loader` y agregar
```
"scripts": {
  "build": "esbuild app/javascript/*.* --bundle --sourcemap --outdir=app/assets/builds"
}
```
* Correr `yarn add esbuild`. 
* `git rm -rf config/webpack* public/packs`
* `mkdir app/assets/builds/; touch app/assets/builds/.mantiene; git add app/assets/builds/.mantiene`
* Agregar `app/assets/builds/` a `.gitignore`
* Cambiar `app/assets/config/manifest.js` para que sea al menos el siguiente pero agregar otros que se requieran globalmente y preparados por sprockets:
```
//= link_tree ../images
//= link_directory ../javascripts .js
//= link_directory ../stylesheets .css
//= link_directory ../../../node_modules/chosen-js .png

//= link application.css
//= link_tree ../builds
```
* `git mv app/assets/javascripts/application.js app/assets/javascripts/recursos_globales.js`
* `git mv app/packs/entrypoints app/javascript`
* Editar `app/javascript/application.js` para quitar `import expose_loader...` e `import` de `jquery-ui` para reemplazar por:
```
import './jquery'
import '../../vendedor/recursos/javascripts/jquery-ui'   
```
* Crear `app/javascript/jquery.js` para que sea:
```
import jquery from 'jquery';                                                     
window.jQuery = jquery;                                                          
window.$ = jquery;     
```
* De la distribución de `jquery-ui` copiar `jquery-ui.js` en `vendedor/recursos/javascripts/jquery-ui.js`
* Ejecutar en modo desarrollo, realizar pruebas de usuarios, asegurar que corren pruebas con sideex
* Si es el caso ejecutar en modo de ensayo/producción
