Nos pareció importante:
* Alejarnos de webpacker porque requiere bastantes recursos computacionales y su configuración es compleja
* Experimentar con importmaps.  Encontramos que el transito a este requiere bastante esfuerzo en cambios (no soporta coffeescript y la mayoría de motores usan este lenguaje). 
* Una solución intermedia que siga construyendo módulos a partir de paquetes npm y que nos permita seguir empleando lo que se ha hecho para el ambiente global de javascript y que se prepara con sprockets

Encontramos viable el transito y uso de `jsbundling-rails` con `esbuild` y anotamos varios componentes que deben irse cambiando para simplificar el transito a importmaps en sip y otros motores y aplicaciones que dependen de este:

1. Convertir coffeescript a Javascript
2. Quitar la dependencia de `jQuery` que tiene como pre-requisitos cambiar los plugins:
    * 2.1 Cambiar control de autocompletación que en este momento está con `jquery-ui` desde `sip`. No encontramos un remplazo, aunque se ha experimentando con algún éxito con un control implementado desde ceros con el elemento `datalist` en HTML5.
    * 2.2 Cambiar uso de `cocoon` que depende de jquery.  Para esto se ha empezado a experimentar con stimulus+turbo+actioncable
    * 2.3 Cambiar uso de `chosen` en diversos cuadros de selección desde `sip`.  No hemos encontrado un reemplazo equivalente en Javascript puro y chosen no tiene un camino de cambio.
    * 2.4 Cambiar uso de `gridstack` desde `mr519_gen`. Encontramos que las versiones recientes posteriores a 1.0.0 no requieren `jQuery` por lo que se propone actualizar a la versión más reciente.
3. En lo nuevo que se haga evitar jQuery. En el caso de aplicaciones agregar funcionalidad en app/javascript de una vez como módulo. En el caso de funcionalidad de motores agregar funcionalidad en app/javascript/motorjs.es6 pero sin módulos.  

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

* En `Gemfile` quitar `webpacker` y agregar `sprockets-rails` y `jsbundling-rails`. Ejecutar `bundle update; bundle`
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
