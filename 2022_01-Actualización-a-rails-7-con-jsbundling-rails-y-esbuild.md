Nos pareció importante:
* Alejarnos de webpacker porque requiere bastantes recursos computacionales y su configuración es compleja
* Experimentar con importmaps, que hicimos pero encontramos que el transito a este requiere bastante esfuerzo en cambios (no soporta coffeescript y la mayoría de motores usan este lenguaje). 
* Una solución intermedia que siga construyendo módulos a partir de paquetes npm y que nos permita seguir empleando lo que se ha hecho para el ambiente global de javascript y que se prepara con sprockets

Encontramos viable el transito y uso de `jsbundling-rails` con `esbuild` y anotamos varios componentes que deben irse cambiando para simplificar el transito a importmaps en sip y otros motores y aplicaciones que dependen de este:

1. Convertir coffeescript a Javascript
2. Quitar la dependencia de jQuery que tiene como pre-requisitos cambiar los plugins:
    * 2.1 Cambiar control de autocompletación que en este momento está con `jquery-ui` desde `sip`. No encontramos un remplazo, aunque se ha experimentando con algún éxito con un control implementado desde ceros con el elmento `datalist` en HTML5.
    * 2.2 Cambiar uso de `chosen` en diversos cuadros de selección desde `sip`.  No hemos encontrado un reemplazo equivalente en Javascript puro y chosen no tiene un camino de cambio.
    * 2.3 Cambiar uso de `gridstack` desde `mr519_gen`. Encontramos que las versiones recientes posteriores a 1.0.0 no requieren `jQuery` por lo que se propone actualizar a la versión más reciente.

Por lo pronto para actualizar a rails7 nos ha resultado útil dividir el transito en dos grandes partes:

A. Actualización de lo que correo al lado del servidor

* Gemas: En `Gemfile` actualizar rails a >~ 7.0 y actualizar gemas dependientes de sip a rama `rails7`
* En `bin/gc.sh` actualizar `db:structure:dump` por `db:schema:dump`
* En modelos en relaciones `belongs_to` que no tienen `optional` agregar `optional: false`. Ayuda: `find . -name "*rb" -exec grep -l "belongs_to" {} ';'`
* Buscar `require_dependency` y cambiar por `require`. Ayuda: `find . -name "*rb" -exec grep -l "require_dependency" {} ';'`
* Ejecutar `bin/rails app:update`. Tras esto, en motores se deja en `config/boot.rb`:

        ENV["BUNDLE_GEMFILE"] ||= File.expand_path("../../../Gemfile", __dir__)
        require "bundler/setup" # Configurar gemas listadas en Gemfile                                  
        require "bootsnap/setup" # Acelerar tiempo de arranque dejando en colchón operaciones costosas                                                   
        $LOAD_PATH.unshift File.expand_path('../../../../lib', __FILE__)  


B. Actualización de lo que corre al lado del cliente