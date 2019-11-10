# 1. Cambios en experiencia de usuario

El cambio era requerido para modernizar la interfaz siguiendo lineamientos de diseño visual de twitter y su librería Bootstrap 4:

* Adaptable

Entre los cambios visibles notará:
- Ahora el tamaño del tipo de letra base es 16 (antes era 14)
- Cambio en distribución de algunos elementos visuales, i.e su ubicación y/o dimensiones. Por ejemplo el navegador de paǵinas (donde se quitaron las palabras anterior y siguiente y se dejaron solo flechas).

# 2. Cambios para desarrolladores que usan sip en motores o aplicaciones.

especto a lineamiento de twitter y la li
Este cambio de versión representa un amplio cambio a nivel de interfaz motivado por:
1. La necesidad de actualizar 2 grandes dependencias obsoletas que empleabamos y facilitar que aplicaciones que usen sip empleen paquetes npm más modernos y modulares para desarrollar interfaces:
  * Bootstrap 3 a Bootstrap 4
  * Jquery 1.4 a Jquery 3.4.1
2. La necesidad de usar más webpack que sprockets para preparar y transmitir Javascript, pasando más gemas con sprockets a paquetes npm manejados por webpack: bootstrap-datepicker, chosen, font-awesome, jquery-ui,  pick-a-color, tinycolors y turbolinks.    En general sugerimos emplear webpacker para Javascript y dejar sprockets para CSS e imagenes.  Es un cambio complejo cuyas bases conceptuales estamos procurando resumir en <https://github.com/pasosdeJesus/sip/wiki/Pasando-de-sprockets-a-webpacker-con-Rails-6>

Desde el punto de vista funcional y de desarrollo, son muchos los cambios:

* A nivel de experiencia de usuario por el cambio en Bootstrap 4 que por ejemplo emplea tipografía por omisión de 16px (mientras que con bootstrap 3 era 14px).  El espaciado de varios elementos también ha cambiado y la forma de desplegar dialogos emergentes es nueva.   Puede ver una referencia de los cambios en  https://www.quackit.com/bootstrap/bootstrap_4/differences_between_bootstrap_3_and_bootstrap_4.cfm.
* A nivel de Javascript porque comenzamos a remplazar jQuery por Javascript plano y algunos detalles cambiaron de jQuery 1.4 a jQuery 3.4.
* A nivel de ERB hemos buscado minimizar el impacto de quitar las gemas para bootstrap y font-awesome creando funciones auxiliares basadas en las de la gemas `twitter-bootstrap-rails` y `font-awesome-rails`, con nombres en español pero con alias en inglés iguales a los de las gemas iniciales.  


Dada la amplitud del cambio si en alguna aplicación prefieres mantener por más tiempo Bootstrap 3, jquery 1.4 y el uso generalizado de sprockets para transmitir Javascript (y la consecuente imposibilidad de usar módulos en Javascript) puedes usar la rama `r2.0b6`  de `sip` (que no tendrá mantenimiento).


---

# 1. Preparación de recursos mediante `webpack` y `sprockets`

## 1.1 Quitar algunas gemas obsoletas y remplazarlas por paquetes `npm`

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
Y ejecuta:
```sh
bundle update; bundle install
```
Después desde el directorio de la aplicación (i.e `/` en caso de aplicaciones y `test/dummy` en caso de motores) descarga los paquetes npm con:
```sh
yarn add @rails/ujs  bootstrap bootstrap-datepicker chosen-js expose-loader font-awesome jquery jquery-ui pick-a-color popper.js  tinycolor2 turbolinks 
```
Esto último debe modificar el archivo `package.json`, el cual debe incluir los paquetes mencionados.
A continuación ejecuta:
```sh
CXX=c++ yarn install
```

## 1.2 Transmitir hojas de estilo mediante sprockets pero Javascript preferentemente con webpack:

Indica a sprockets que puede usar como fuente los paquetes npm añadiendo en `config/initializers/assets.rb`:
```ruby
Rails.application.config.assets.paths << Rails.root.join('node_modules')
```
De los diversos archivos de `app/assets/stylesheets` retira stylesheets provenientes de versiones anteriores (los de las nuevas ya se incluyen en sip):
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
Si empleas una maquetación general (layout) diferente a la de sip asegurate de modificar en `app/views/layouts/application.html.erb` el orden entre lo preparado por sprockets y lo preparado por webpack:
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

# 2. Cambios por actualiazación de dependencias
## 2.1 Cambios por paso de Bootstrap 3 a Bootstrap 4

* Verifica que la barra de menús opera, pues las funciones auxiliares ahora se implementan en sip.  Para casos comunes se comportan igual que originales pero por cuanto cambió la forma de especificar opciones de menús, las opciones de menús desplegables requieren un tercer parámetro `desplegable: true`  
* Las imagenes adaptables ya no tienen clase `img-responsive` sino `img-fluid`
* Opcionalmente puedes cambiar las funciones auxiliares a español:
    * `grupo_menus` (`menu_group`)
    * `opcion_menu` (`menu_item`)
    * `despliega_abajo` (`drop_down`)
    * `barra_navegacion` (`nav_bar`) y 
    * `anuncios_bootstrap` (`bootstrap_flash`).

## 2.2 Fontawesome de 4.7 a 5

* Puedes cambiar las funciones auxiliares a español:
    * `icono-fa` (`fa-icon`).
* Copiamos las fuentes modificando:
  ** `config/initializers/assets.rb`:
```rb

```
* Usamos la versión SASS que facilita establecer ruta de las fuentes.


# 3. Cambios en Javascript por paso de jQuery 1.4 a jQuery 3.4

* Ya no hay méotodo `size()`, usa `.length`.
* `getJSON` ya no emplea `.error`, usa `.fail`


# 4. Otros cambios que podrías considerar

* Cambiar uso de gemas Javascript con sprockets por paquetes npm con webpacker
* Explorar más posibilidades con temas de Bootstrap 4 y mezclarlas con el concepto de temas de  sip: <https://getbootstrap.com/docs/4.3/getting-started/theming/>
* Seguir las líneas generales a nivel de interfaz en otras aplicaciones rails recientes:
  - Modificar el Javascript de tu aplicación para usar módulos y webpack para implementarlo en navegadores
  - No emplear jQuery

## 4.1 Reducir o eliminar la dependencia en jQuery

En el archivo `app/assets/javascripts/application.js` remplaza:
```js
$(document).on("turbolinks:load", function() {
```
por
```js
document.addEventListener("turbolinks:load", function() {
```

## 4.2 Empler webpacker de motores en paralelo a los de la aplicación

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
bin/rails mimotor:webpacker:compile  
para compilar recursos a mimotor/public/mimotor-packs

Otra posibilidad es modificar en la aplicación `config/webpacker` para incluir la ruta del motor entre las buscadas por ejemplo:
``` 
resolved_paths: ['../active_record_migration_ui/public/']  
```
Sin embargo este método no es tan conveniente porque requiere poner la ruta de la gema --que puede cambiar ante cambio de versiones-- y no es directo emplear por ejemplo ```Gem::Specification``` porque el YAML de ```webpacker.yaml``` no aceptar ERB.

Ambos métodos dan rutas diferentes para los recursos del motor (i.e `/mimotor-packs/`) y para la aplicación (`/packs`). En modo de desarrollo esos espacios de nombres son servidos  por rack, pero no es tan claro en modo producción donde nginx tipicamente sirve `/packs` como hacerlo servir `/mimotr/packs` de una forma general ante cambio de versiones y ubicación de las fuentes de `mimotor`, ni tampoco como operaría si se cambia el punto de montaje de la aplicación (parece que cada vez es menos frecuente el escenario de punto de montaje diferente a `/` por la popularidad de docker que en general deja lo que corre en `/`).
