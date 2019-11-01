La función de webpacker y sprockets es la misma: desplegar junto con cada página HTML de una aplicación los recursos javascript, CSS e imagenes que se requieran. 

La necesidad de cambiar de sprockets (o tubería de recursos de Rails) a webpacker en lo que a Javascript respecta se debe a los cambios en el sistema de módulos de Javascript  (cuya estandarización es más bien reciente, ver <https://auth0.com/blog/javascript-module-systems-showdown/>) y a la alta velocidad en cambios a los paquetes npm que no hacen práctico mantener gemas de las mismas.  

sprockets y la tubería de recursos es histórica de Rails, pero `webpacker` es una gema que usa la herramienta Javascript `webpack`, la cual es más estándar en el mundo Javascript por optimizar en tiempo de despliegue (o compilación) las diversas fuentes y módulos Javascript que requiera una aplicación y que realiza las traducciones necesarias. 

Para evitar por un tiempo la migración a módulos en Javascript es posible seguir usando sprockets, e incluso hay empaquetadores automáticos y en caliente de algunos paquetes bower en gemas como https://rails-assets.org/.  Sin embargo notamos que el equipo de desarollo de Rails y las aplicaciones sobre Rails están migrando buena parte de sus Javascript a módulos Javascrit que se distribuyen vía npm y están reservando sprockets más para distribución de imágenes y hojas de estilo (aunque eso también lo podría distribuir webpack).


# 1. ¿Cómo es el sistema de módulos en Javascript?

Es un poco caótico debido a que hubo varias convenciones no oficiales hasta el 2015, varias implementaciones y finalmente con ES2016 hubo una especificación estándar que ha sido paulatinamente adoptada por los navegadores (aunque no es tan directo experimentar como otras parte de Javascript porque en la consola de los navegadores no pueden usarse módulos).  Por lo mismo en npm (repositorio oficial de paquetes Javascript) se encuentran paquetes que usan las diversas convenciones para módulos, por lo que antes de usar alguno debe analizarse el sistema de módulos que usa (si usa) y cargarlo, inicializarlo y usarlo de la forma correcta.

## 1.1 Módulos estándar o ESM

Como se explica en <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules> en la especificación y convención actual los módulos van en archivos .mjs que deberían ser del tipo MIME `javascript/esm` y que deberían cargarse con `<script type='module' src='modulo.mjs'>` y mediante un servidor (no puede cargarse directo de un archivo del computador donde correo el navegador).

Un módulo puede exportar funciones, `let`, `var`, `const` y clases bien cuando se definen o bien posteriormente con
```mjs
  export {mivar, mifun, miconst, miclase}
```
Un módulo también puede exportar lo que importa de otros módulos.

Un módulo puede importar de otro módulo mediante
```mjs
import {mivar, mifun, miconst, miclase} from './ruta/a/modulo'
```

Opcionalmente un módulo puede renombrar lo que exporta o lo que importa.

Son ideales los módulos que exportan una sola clase que encapsula todo lo necesario y que sirve como espacio de nombres.

Aún más reciente es la posibilidad de cargar módulos dinamicamente mediante la función `import`, que retorna una promesa, cuyo uso se ejemplifica a continuación:
```mjs
import('./modules/square.mjs').then((Module) => {
    let square1 = new Module.Square(myCanvas.ctx, myCanvas.listId, 50, 50, 100, 'blue');
    square1.draw();
    square1.reportArea();
    square1.reportPerimeter();
  })
});
```

## 1.3 El caso de jquery

En general los nuevos javascript evitan jQuery y es recomendable ir convirtiendo lo que falte a Javascript plano (también le dice Javascript vainilla).

En el transito, para tener disponible jQuery en el ambiente global (cargado con sprockets) y en todo módulo (cargado con webpacker) nos ha funcionado una solución mezclando https://inopinatus.org/2019/09/14/webpacker-jquery-and-jquery-plugins/ con https://github.com/rails/webpacker/blob/master/docs/webpack.md:
```sh
$ yarn add expose-loader
```
Y en `config/webpack/environment.js` :
```js
const { environment } = require('@rails/webpacker')
...

const webpack = require('webpack')

// Add an additional plugin of your choosing : ProvidePlugin
environment.plugins.prepend(
  'Provide',
  new webpack.ProvidePlugin({
   $: 'jquery',
    jQuery: 'jquery',
    jquery: 'jquery',
    Popper: ['popper.js', 'default'],
  })
)

environment.loaders.append('expose', {
    test: require.resolve('jquery'),
    use: [
          { loader: 'expose-loader', options: '$' },
          { loader: 'expose-loader', options: 'jQuery' }
        ]
})
      
...
module.exports = environment
```
```
# 2. ¿Cómo operan webpacker y webpack?

webpack es una aplicación que compila módulos Javascript con las traducciones previas que cada uno requiera y que genera un archivo con todo incluido apto para transmitir al navegador.   

webpacker es una gema que maneja la configuración de webpack en una aplicación rails.  Como convención por omisión configura webpack para leer módulos Javascript de app/javascript/packs y de node_modules, y escribe el archivo o archivos resultantes en public/packs/js/  (dejando un archivo de resumen public/packs/manifest.js).

Por omisión webpacker puede manejar ambientes de desarrollo, pruebas y producción y el modo de ejecución lo lee de la variable `NODE_ENV`.
Provee ayudadores para incluir recursos compilados con webpack en las vistas como javascript_pack_tag, stylesheet_pack_tag, favicon_pack_tag, image_pack_tag, los cuales generaran elementos HTML que referencian rutas de la forma /packs/

Webpacker configura webpack con babel y cargadores de CSS que pueden convertir SASS y otr

webpack despliega recursos como *packs* que son módulos, que compila en el directorio `public/packs` a partir de fuentes Javascript, CSS e imagenes disponibles en `app/javascript` y opcionalmente en `node_modules`. 
El directorio `app/javascript` debe tener sus módulos y fuentes Javascript y `node_modules` tendrá los paquetes (npm) Javascript requeridos por sus fuentes y manejados por `yarn`.

El soporte para webpacker en motores es apenas incipiente y el camino que han seguido los desarrolladores de rails, ha sido publicar paquetes npm como `@rails/actioncable`, `@rails/activestorage`, `@rails/ujs` y `@rails/webpacker`, que proceden de las gemas actioncable, activestorage, rails y webpacker respectivamente y por lo mismo cambian de versión de forma simultanea gemas y paquetes npm.


# 3. Ejemplo mínimo con Action Text

En Rails 6 la forma por omisión de emplear el editor enriquecido `trix` es mediante webpacker.  A continuación pasos para lograr su operación:

* Asegure que webpacker y yarn operan.  Como se describe en <https://github.com/pasosdeJesus/sip/wiki/Actualizaci%C3%B3n-a-Rails-6-en-6-pasos>:
  ```
  doas pkg_add install bash
  ftp -o- https://yarnpkg.com/install.sh | bash 
  . $HOME/.profile
  CXX=c++ bin/rails webpacker:install
  ```
  Que agregará los siguientes directorios y archivos:

  | Archivo        | Descripción           | 
  | ------------- |:--------------|
  | config/webpacker.yml | Cofiguración de webpacker |
  | config/webpack/development.js |  Configuración de webpack en sitio de desarrolo | 
  | config/webpack/environment.js | Configuración de webpack común |  
  | config/webpack/production.js |  Configuración de webpack en sitio de producción |
  | config/webpack/test.js |  Configuración de webpack en sitio de prueba |  
  | postcss.config.js | Configuración del cargador PostCSS |
  | babel.config.js |  Configuración de paquete babel usado para soportar ES-6|
  | .browserslistrc | Lista navegadores objetivo de la aplicación |
  | app/javascript | Directorio donde pueden ubicar su aplicación JS o packs que requiera |
  | app/javascript/packs/application.js | Referencia packs de webpacker por desplegar | 
  | packages.json | Declara paquetes javascript requeridos y versión de cada. Inicia con paquete `webpacker`.  Podrá actualizar versión de todos con `CXX=c++ yarn upgrade`.  Se agregan paquetes con `yarn add paquete` y se eliminan con `yarn remove paquete` |
  | node_modules | Directorio donde quedan los paquetes JS declarados en `packages.json` y descargados con `CXX=c++ yarn install` | 

* Como se explica en las guías de rails (https://edgeguides.rubyonrails.org/action_text_overview.html), ejecute: `rails action_text:install` y corra migraciones `bin/rails db:migrate`.  Con esto se realizarán entre otros los siguientes cambios:
   * En `packages.json` al diccionario del atributo `dependencies` se añadirá  `"trix": "^1.0.0"`. Recuerde ejecutar `CXX=c++ yarn install` que descargará la versión 1.0.0 en `node_modules/trix/`
   * En `app/javascript/packs/application.js` se agregará código para cargar módulos (en notación de CommonJS) 
        ```
        require("trix")
        require("@rails/actiontext")
        ```
  puede ver más sobre el sistema de módulos en ES6 en https://hacks.mozilla.org/2015/08/es6-in-depth-modules/ y sobre módulos com CommonJS en https://blog.risingstack.com/node-js-at-scale-module-system-commonjs-require/. 
  * Se creará el archivo `app/assets/stylesheets/actiontext.scss` que permite sobrecargar estilo por omisión de `trix`.  Que se carga mediante sprockets con:
```
//= require trix/dist/trix
```
*  Como el CSS por omisión del paquete Javascript `trix`, se carga con `sprockets`, es necesario agregar en 
 `config/initializers/assets.rb`:
       ```
       Rails.application.config.assets.paths << Rails.root.join('node_modules')
       ```
* En su archivo de layout, digamos `app/layouts/application.html.erb` recuerde cargar la aplicación javascript y los packs compilados con webpack con:
```
<%= javascript_pack_tag 'application' %>
```
* Si está montando la aplicación en una ruta diferente a `/`,  recomendamos que aliste un enlace `packs` en su punto de montaje que apunte a `public/packs`. Por ejemplo si la monta en `miorg/miap` ejecute: 
```sh
cd public/miorg/miapp
ln -s ../../packs .
```