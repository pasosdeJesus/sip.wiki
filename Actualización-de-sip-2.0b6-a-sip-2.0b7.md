# 1. Cambios en experiencia de usuario

El cambio era requerido para modernizar la interfaz y hacerla más adaptable a dispositivos móviles siguiendo lineamientos de diseño visual de twitter y su librería Bootstrap 4.

Entre los cambios visibles notará:
- Ahora el tamaño del tipo de letra base es 16px (antes era 14px)
- Se procura que los contenidos requieran desplazamiento vertical pero no tanto horizontal.
- Cambió la distribución de algunos elementos visuales, i.e su ubicación y/o dimensiones:
  - El navegador de paǵinas (donde se quitaron las palabras anterior y siguiente y se dejaron solo flechas).
  - Tamaño de los botones (en particular de acciones), que ahora son más grandes

# 2. Cambios para sitios en producción con unicorn y nginx

Si su aplicación se monta sobre una ruta que no sea /, digamos `miorg/misitio` es importante que en `public/miorg/misitio` cree un enlace a `public/packs` por ejemplo:
```sh
cd public/miorg/misitio
ln -s ../../packs .
```

Simultaneamente debe cambiar la configuración de nginx para que sirva estáticamente el contenido de packs, es decir en la sección para su sitio en producción agregar algo como:
```nginx
    location ^~ /packs/ {
        gzip_static on;
        add_header Cache-Control public;
        root /var/www/htdocs/miorg/misitio/public/;
    }
```


# 3. Cambios para desarrolladores que usan `sip` en motores o aplicaciones.

Los dos cambios mayores son:
1. Actualizar varias dependencias obsoletas y facilitar que las aplicaciones que usen `sip` empleen paquetes `npm` más modernos y modulares para desarrollar interfaces:
  * Bootstrap 3 a Bootstrap 4
  * Jquery 1.4 a Jquery 3.4.1
  * Fontawesome 4.7 a 5.0
2. Usamos más webpack que sprockets para preparar y transmitir Javascript, pasando más gemas con sprockets a paquetes npm manejados por webpack: bootstrap, bootstrap-datepicker, chosen, font-awesome, jquery, jquery-ui,  pick-a-color, tinycolors y turbolinks.    En general sugerimos emplear webpacker para Javascript y dejar sprockets para CSS e imagenes.  Es un cambio complejo cuyas bases estamos resumiendo en <https://github.com/pasosdeJesus/sip/wiki/Pasando-de-sprockets-a-webpacker-con-Rails-6>
3. Usar la gem `sassc-rails` que es más rápida para procesa SCSS que `sass-rails`.

Hemos implementado varias funciones auxiliares que antes proveían las gemas de Bootstrap y de Fontawesome.

Dada la amplitud del cambio si en alguna aplicación prefieres mantener por más tiempo Bootstrap 3, jquery 1.4 y el uso generalizado de sprockets para transmitir Javascript (y la consecuente imposibilidad de usar módulos en Javascript) puedes usar la rama `r2.0b6`  de `sip` (que no tendrá mantenimiento).



## 3.1 Preparación de recursos mediante `webpack` y `sprockets`

### 3.1.1 Quitar algunas gemas obsoletas y remplazarlas por paquetes `npm`

De `Gemfile` retira:
```
gem 'bootstrap-datepicker'
gem 'chosen-rails'
gem 'font-awesome-rails'
gem 'jquery-rails'
gem 'jquery-ui-rails'
gem 'pick-a-color-rails'
gem 'tiny-color-rails'
gem 'turbolinks'
gem 'twitter-bootstrap-rails'
gem 'uglifier'
```
Remplaza `sass`, `sass-rails` y `sassc` por `sassc-rails`.

Y ejecuta:
```sh
bundle update; bundle install
```
Después desde el directorio de la aplicación (i.e `/` en caso de aplicaciones y `test/dummy` en caso de motores) descarga los paquetes npm con:
```sh
yarn add @rails/ujs  bootstrap bootstrap-datepicker chosen-js expose-loader @fortawesome/fontawesome-free jquery jquery-ui pick-a-color popper.js  tinycolor2 turbolinks 
```
Esto último debe modificar el archivo `package.json`, el cual debe incluir los paquetes mencionados.
A continuación ejecuta:
```sh
CXX=c++ yarn install
```

### 3.1.2 Transmitir hojas de estilo mediante sprockets pero Javascript preferentemente con webpack:

El archivo  `config/initializers/assets.rb`  de `sip` ya incluye lo necesario para que:
* Sprockets cargue recursos de `node_modules`
* Emplear versión SASS de bootstrap y de fontawesome
* En modo de desarrollo emplear fuentes de fontawesome y gráfico de chosen-js de `node_modules` y al precompilar copiarlos con huellas (sha256) en directorio público de recursos (esto último no basta con chosen y fontawesome que originalmente no emplean huellas sino recursos como chosen-sprite.png, fontawesome.

Así que no es necesario que repitas esto en las fuentes de la aplicación.

De los diversos archivos de `app/assets/stylesheets` retira hojas de estilo provenientes de versiones anteriores (los de las nuevas ya se incluyen en sip):
```css
*= require chosen
*= require font-awesome
*= require twitter-bootstrap-static/bootstrap
*= require bootstrap-datepicker
```

Retira de archivos de `app/assets/javascripts` inclusiones de paquetes que antes eran gemas:
```
//= require bootstrap
//= require chosen-jquery 
//= require jquery
//= require turbolinks
//= require jquery-ui/widgets/autocomplete
//= require bootstrap-datepicker
```
Indica a sprockets que emplee los CSS listos de los paquetes recientes, aprovechando que sip ya los configura, editando `app/assets/stylesheets/application.css` para asegurar que incluye:
```css
*= require sip/application.css
```
o que incluya otra hoja que a su vez incluya esa.


Desde el directorio de la aplicación en `app/javascript/packs/application.js` indica los Javascript a cargar con:
```js
console.log('Hola Mundo desde Webpacker')

require('@rails/ujs').start()   // Javascript no intrusivo segun rails
require('turbolinks').start()   // Acelera carga de paginas

import {$, jQuery} from 'jquery';
import 'popper.js'              // Dialogos emergentes usados por bootstrap
import 'bootstrap'              // Maquetacion y elementos de diseño
import 'chosen-js/chosen.jquery';       // Cuadros de seleccion potenciados
import 'bootstrap-datepicker'
import 'bootstrap-datepicker/dist/locales/bootstrap-datepicker.es.min.js'
import 'jquery-ui'
import 'jquery-ui/ui/widgets/autocomplete'
import 'pick-a-color'
import tinycolor from 'tinycolor2'
```
Asegura la carga de jQuery y tinycolors2 de forma global (mientras se tenga esas dependencia en javascripts) modificando `config/webpack/environment.js` para dejar algo como:

```js
const { environment } = require('@rails/webpacker')

const webpack = require('webpack')

environment.plugins.prepend(
  'Provide',
  new webpack.ProvidePlugin({
   $: 'jquery',
    jQuery: 'jquery',
    jquery: 'jquery',
    'window.jQuery': 'jquery',
    Popper: ['popper.js', 'default'],
    tinycolor: 'tinycolor2'
  })
)

environment.loaders.append('expose', {
    test: require.resolve('jquery'),
    use: [
          { loader: 'expose-loader', options: '$' },
          { loader: 'expose-loader', options: 'jQuery' },
          { loader: 'expose-loader', options: 'tinycolor' }
        ]
})
      
module.exports = environment
```
Si empleas una maquetación general (layout) diferente a la de sip asegurate de modificar en `app/views/layouts/application.html.erb` el orden entre los javascript preparados por `sprockets` y los preparado por `webpack`:
```erb
<head>
...
<%= stylesheet_link_tag "application", :media => "all",
  'data-turbolinks-track': 'reload' %>
<%= javascript_pack_tag 'application', 'data-turbolinks-track': 'reload' %>
<%= javascript_include_tag "application" %>
...
</head>
```

### 3.1.3 Prueba el cambio

Desde el directorio de la aplicación debería operar:
```sh
bin/rails assets:precompile --trace
```
Que debería crear diversos recursos en `public.../assets`

## 2.2 Cambios por paso de Bootstrap 3 a Bootstrap 4

* Verifica que la barra de menús opera, pues las funciones auxiliares ahora se implementan en sip.  Para casos comunes se comportan igual que originales pero por cuanto cambió la forma de especificar opciones de menús, las opciones de menús desplegables requieren un tercer parámetro `desplegable: true`  
* Las imágenes adaptables ya no tienen clase `img-responsive` sino `img-fluid`
* Los botones ya no pueden tener clase `.btn-xs`, el más pequeños es `.btn-sm` (en general ya no se usa `-xs`).
* La grilla ya no emplea `col-medio-offset-num` sino `offset-medio-num`.
* En bootstrap 4 ya no hay paneles (`panel`), ahora deben usarse tarjetas (`card`).
* Cambio la forma de especificar un panel con pestañas: ahora cada elemento `li` debe tener clase `nav-item` y cada elemento `a` debe tener clase `nav-link`.  El `li` de la pestaña que debe comenzar activa debe tener enlace con clase `active` y atributo `aria-selected="true"`. El `tab-pane` inicialmente activo debe tener clases `active show`. Cada panel de contenido con clase `tab-pane` es más "chévere" con la clase `fade`.
* El navegador de páginas requiere que cada enlace tenga la clase `page-link`, por ejemplo:
```rb
<%= will_paginate @informes, { param_name: :pagina, 
  class: 'page-link' }  %>  
```
* Opcionalmente puedes cambiar las funciones auxiliares a español:
    * `grupo_menus` (`menu_group`)
    * `opcion_menu` (`menu_item`)
    * `despliega_abajo` (`drop_down`)
    * `barra_navegacion` (`nav_bar`) y 
    * `anuncios_bootstrap` (`bootstrap_flash`).
* Puedes ver un resumen de cambios que nos parece completo en: https://www.quackit.com/bootstrap/bootstrap_4/differences_between_bootstrap_3_and_bootstrap_4.cfm.

## 3.2.3 Fontawesome de 4.7 a 5

* Puedes cambiar las funciones auxiliares a español:
    * `icono-fa` (`fa-icon`).
* Ahora usamos el paquete npm `@fortawesome/fontawesome-free`
* Las fuentes se copian automáticamente en `public.../@fortawesome/fontawesome-free/webfonts/`, porque modificamos en sip el archivo global `config/initializers/assets.rb`:
* Usamos la versión SASS que facilita establecer ruta de las fuentes mediante la variable `$fa-font-path
* Fontawesome 5 ahora tiene una versión libre (que es la que usamos) y una pro o por pago.  Varios íconos que había en la versión 4.7 pasaron a la versión Pro.  Sin embargo la versión libre suele tener iconos alternativos, por ejemplo `fa-cloud-download` ahora está disponible en la version Pro, pero buscando entre los disponibles en la versión libre encontramos `fa-cloud-download-alt`.

## 3.2.4. Cambios en Javascript por paso de jQuery 1.4 a jQuery 3.4

* Ya no hay método `size()`, usa `.length`.
* `getJSON` ya no emplea `.error`, usa `.fail`


# 4. Cambios en temas

* Ahora en la tabla tema no se almacena el color en hexadecimal sino en un valor valido CSS (lo que antes era 'ffffff' ahora es '#ffffff'.

Por el momento en sip el tema consta sólo de colores de algunos elementos de la interfaz.

Bootstrap 4 incluye el concepto de temas que abarca colores pero también espaciado de elementos, tamaño de fuentes y efectos.

El concepto de tema de colores de bootstrap se base en variables CSS para 8 clases (Primary, Secondary,
Success, Danger, Warning, Info, Light y Dark) que usan nombres de colores de un paleta de la menos 10 (e.g blue, red, etc), es posible modificar ambos.

Esas 8 clases de colores se usan por ejemplo en alertas, pero no en todos los elementos visuales como barra de navegación, menús desplegables, botones, fondo y letra.  En los cuales deben modificarse directamente las propiedades background-color y color.

![Ejemplo alertas](https://cdn.imgpaste.net/2019/12/06/z5iKe.png)


En sip2.0b6 el concepto de tema permitía establecer:
* Color de fondo de las partes superior e inferior de la barra de navegación que se presenta en degrade entre estos.  Los menús desplegables desde la barra de navegación emplean como color de fondo el de la parte inferior.
* Color de la letra de la barra de navegación y de los menús desplegables.
* Segundo color en tablas alternantes

Nos gustaría un concepto de tema de colores más completo pero que pudiera simplificarse por ejemplo con:
* Tema de 5 colores como fomenta: https://color.adobe.com/es/create
* Que por omisión se usen esos 5 (o versiones un poco más oscuras o más claras en degrades por omisión).
* Que se pueda especificar: 
  * Color de fondo (y primero para tablas alternantes, fondo en campos de entrada)
  * Color de letra principal (opuesto al de fondo)
  * Degrade de barra de navegación, color de fondo de menús desplegables.
  * Color de letra en menús desplegables y en barra de navegación.
* Segundo color para tablas alternantes
* Color de parte superior e inferior para degrade de botones primary como Nuevo
* Color de partes superior e inferior para degrade en botonoes danger como Eliminar
* Color de partes superior e inferior para degrade en botones de otras acciones como Editar
* Color de alerta de exito (como logró ingresar)
* Color de alerta de error (como cuando no pasa validación).


# 5. Otros cambios que podrías considerar

* Cambiar uso de otras gemas Javascript con sprockets por paquetes npm con webpacker
* Explorar más posibilidades con temas de Bootstrap 4 y mezclarlas con el concepto de temas de  sip: <https://getbootstrap.com/docs/4.3/getting-started/theming/>
* Seguir las líneas generales a nivel de interfaz en otras aplicaciones rails recientes:
  - Modificar el Javascript de tu aplicación para usar módulos y webpack para implementarlo en navegadores
  - No emplear jQuery
* Usar webpack de motores
 
En el resto de esta sección exploramos algunas de estas posibilidades.

## 5.1 Reducir o eliminar la dependencia en jQuery

En el archivo `app/assets/javascripts/application.js` remplaza:
```js
$(document).on("turbolinks:load", function() {
```
por
```js
document.addEventListener("turbolinks:load", function() {
```

## 5.2 Emplear webpacker de motores en paralelo a los de la aplicación

El soporte para motores de webpacker está apenas comenzando al momento de este escrito (ver <https://github.com/rails/webpacker/issues/348>) aún cuando ya hay documentación inicial: <https://github.com/rails/webpacker/blob/master/docs/engines.md>. Allí se describen un método de servir los recursos webpack del motor mediante Rack.

De ese escrito diferimos en la sugerencia de emitir recursos compilados simplemente en `../public` porque aunque podría crear un "repositorio" de packs precompilados en /var/www/bundler/ruby/2.6/gems/public, en principio se mezclarían los de distintas versiones de gemas.  Por eso nos parece mejor:

```yaml
default: &default
  source_path: app/javascript
  source_entry_path: packs
  public_root_path: public
  public_output_path: mimitor-packs
  cache_path: tmp/cache/webpacker
  check_yarn_integrity: false
  webpack_compile_output: false    
```

Nos parce mejor dejar esos recursos en `public` dentro de la gema y en la aplicación en `config/application.rb` usarlos:
```ruby
   config.middleware.use(
      Rack::Static,
      urls: ["/mimotor-packs"], root: File.join(
        Gem::Specification.find_by_name("mimotor").gem_dir, 'public')
    )
```

Así en la aplicación puede ejecutarse
```
bin/rails mimotor:webpacker:compile  
```
para compilar recursos a mimotor/public/mimotor-packs

Otra posibilidad es modificar en la aplicación `config/webpacker` para incluir la ruta del motor entre las buscadas por ejemplo:
``` 
resolved_paths: ['../active_record_migration_ui/public/']  
```
Sin embargo este método no es tan conveniente porque requiere poner la ruta de la gema --que puede cambiar ante cambio de versiones-- y no es directo emplear por ejemplo ```Gem::Specification``` porque el YAML de ```webpacker.yaml``` no aceptar ERB.

Ambos métodos dan rutas diferentes para los recursos del motor (i.e `/mimotor-packs/`) y para la aplicación (`/packs`). En modo de desarrollo esos espacios de nombres son servidos  por rack, pero no es tan claro en modo producción donde nginx tipicamente sirve `/packs` como hacerlo servir `/mimotor/packs` de una forma general ante cambio de versiones y ubicación de las fuentes de `mimotor`, ni tampoco como operaría si se cambia el punto de montaje de la aplicación (parece que cada vez es menos frecuente el escenario de punto de montaje diferente a `/` por la popularidad de docker que en general deja lo que corre en `/`).
