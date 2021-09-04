# Novedades

Verlas en
<https://github.com/pasosdeJesus/sip/releases/tag/v2.0b12>

# Procedimiento de actualización de motores o aplicaciones que usen sip:

Para actualizar su aplicación que usa sip a la versión 2.0b12 junto con uso de `kt-paperclip` y actualización a `webpacker 6`, `webpack 5` y `bootstrap 5`:

* En Gemfile usar la versión más reciente de `sip` en rama `main`, la versión 6.0.0.rc.1 de `webpacker` y la gema `kt-paperclip` en lugar de `paperclip`

      gem 'sip',  
        git: 'https://github.com/pasosdeJesus/sip.git', branch: :main

      gem 'webpacker', '~> 6.0.0.rc.1' #git: 'https://github.com/rails/webpacker'

      gem `kt-paperclip, git: 'https://github.com/kreeti/kt-paperclip.git'
* Ejecutar:

      bundler
* Desde directorio con `package.json` ejecutar:

      yarn add @rails/webpacker@6.0.0-rc.1 --exact
      yarn add @popperjs/core 
* Edite  `package.json` para:
  * quitar el ^ a `@rails/webpacker@6.0.0-rc.1` en caso de haberlo,  y para aumentar versión de `expose-loader` al menos a 3.0.0.  
  * Aumentar versión de bootstrap en `package.json` a  `^5.1.0`
  * Asegurar que tiene `"popper.js": "^2.0.0-next.4"`

* Después actualice con:

      yarn
      yarn upgrade
      yarn
* A continuación cambie estructura de directorios:

      git mv app/javascript app/packs
      git mv app/packs/packs app/packs/entrypoints
      mv config/webpack config/webpack-ant
      git rm config/webpack/environment.js
* E instale lo nuevo de `webpacker 6` con:

      bin/rails webpacker:install
  remplazando archivos anteriores por los nuevos. 
* Mezcle configuraciones que tuviera en `config/webpack-ant` en `config/webpack` teniendo en cuenta:
  * ya no se usa `environment.js` sino  `base.js`
  * no es necesario configurar `jquery en esos archivos.
  * renombrar `environment` por `webpackConfig`

* También es importante:

      git add config/webpack/base.js
* En `app/packs/entrypoints/application.js`
  1. Cambie `import {$, jQuery} from "jquery"`
    por la nueva sintaxis soportada por `expose-loader` 3 (la cual ya no requiere modificación en `config/webpack/`):
    `import $ from "expose-loader?exposes=$,jQuery!jquery"`
  2. Cargar bootstrap con: `import * as bootstrap from 'bootstrap'`

* Si en algún archivo de maquetación (layout) o vista llama `javascript_pack_tag 'application'` debe ser con   

      javascript_pack_tag 'application', 'data-turbolinks-track': 'reload',  defer: false`.
* Edite nuevamente `package.json` para agregar en la sección `browserslistrc` el contenido del archivo `.browserslistrc` y después:
  
      git rm .browserslistrc
* Ejecute

      bin/rails assets:precompile --trace
  Corrija posibles problemas y prueba la aplicación.


# Detalles de la implementación del cambio en sip

* Webpacker 6 y Webpack 5  en https://github.com/pasosdeJesus/sip/issues/62
* Bootstrap 5: https://github.com/pasosdeJesus/sip/issues/65

