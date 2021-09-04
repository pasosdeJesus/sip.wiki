# Novedades

Verlas en
<https://github.com/pasosdeJesus/sip/releases/tag/v2.0b12>

# Procedimiento de actualización de motores o aplicaciones que usen sip:

Para actualizar a webpacker 6, webpack 5 y bootstrap 5:

* En Gemfile usar 

      gem 'webpacker', '~> 6.0.0.rc.1' #git: 'https://github.com/rails/webpacker'

* Ejecutar:

    bundler
* Desde directorio con `package.json` ejecutar:
    yarn add @rails/webpacker@6.0.0-beta.7 --exact
* Edite  `package.json` para:
  * quitar el ^ a `@rails/webpacker@6.0.0-rc.1` en caso de haberlo,  y para aumentar versión de `expose-loader` al menos a 3.0.0.  
* Después actualice con:

    yarn
    yarn upgrade
    yarn

A continuación cambie estructura de directorios:

    git mv app/javascript app/packs
    git mv app/packs/packs app/packs/entrypoints
    mv config/webpack config/webpack-ant
    git rm config/webpack/environment.js

E instale lo nuevo de webpacker 6 con:

    bin/rails webpacker:install

remplazando archivos anteriores pos los nuevos. 
Mezcle configuraciones que tuviera en `config/webpack-ant` en `config/webpack` teniendo en cuenta:
* ya no se usa `environment.js` sino  `base.js`
* no es necesario configurar jquery en esos archivos.
* renombrar `environment` por `webpackConfig`

También es importante:

    git add config/webpack/base.js

En `app/packs/entrypoints/application.js` cambie

    import {$, jQuery} from "jquery"


por la nueva sintaxis soportada por `expose-loader` 2 (la cual ya no requiere modificación en `config/webpack/`):

    import $ from "expose-loader?exposes=$,jQuery!jquery"

Si en algún layout o vista llama `javascript_pack_tag 'application'` debe ser con   `javascript_pack_tag 'application', 'data-turbolinks-track': 'reload',  defer: false`.

Edite nuevamente `package.json` para agregar en la sección `browserslistrc` el contenido del archivo `.browserslistrc` y después:
  
    git rm .browserslistrc

Ejecute

    bin/rails assets:precompile --trace

Corrija posibles problemas y prueba la aplicación.
* Aumentar versión de bootstrap en `package.json` a  `^5.1.0`
* Asegurar que `package.json` tiene `"popper.js": "^2.0.0-next.4"`
* Ejecutar
```
y add @popperjs/core 
```
* Agregar a `app/packs/entrypoints/application.js`
```
import * as bootstrap from 'bootstrap'
```

Detalles de la implementación del cambio:
* Webpacker 6 y Webpack 5  en https://github.com/pasosdeJesus/sip/issues/62
* Bootstrap 5: https://github.com/pasosdeJesus/sip/issues/65

