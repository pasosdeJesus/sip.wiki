Este cambio de versión representa un amplio cambio a nivel de interfaz motivado por:
* Actualizar dependencias obsoletas que veniamos empleando a nivel de interfaz y facilitar que aplicaciones que usen sip empleen paquetes npm más modernos y modulares para desarrollar interfaces:
  * Bootstrap 3 a Bootstrap 4
  * Jquery 1.4 a Jquery 3.4.1
* Además de boostrap y jquery pasamos otras gemas manejadas por sprockets a paquetes npm manejados por webpack: font-awesome, chosen y turbolinks.    En general sugerimos emplear webpacker para Javascript y dejar sprockets para CSS e imagenes.

Desde el punto de vista funcional y de desarrollo, son muchos los cambios:

* A nivel de experiencia de usuario, comenzando con tipografía por omisión de 16px (mientras que en bs3 era 14px).  El espaciado de varios elementos también ha cambiado y la forma de desplegar dialogos emergentes es nueva.   Los formularios no se han visto tan afectados, tal vez por el buen soporte de  simple-form para  Bootstrap 4, ver http://simple-form-bootstrap.plataformatec.com.br/
* A nivel de atributos HTML y CSS pues algunas clases de Bootstrap cambiaron de la versión 3 a la 4 https://www.quackit.com/bootstrap/bootstrap_4/differences_between_bootstrap_3_and_bootstrap_4.cfm. 
* A nivel de ERB hemos buscado minimizar el impacto de quitar la gema de bootstrap creando funciones auxiliares basadas en las de la gema twitter-bootstrap-rails, con nombres en español pero alias iguales a los de esa gema. 
* A nivel de preparación de páginas HTML y sus CSS y Javascript, pues aunque hay una gema para Bootstrap 4 (<https://github.com/twbs/bootstrap-rubygem>) que emplea sprockets, consideramos que emplear webpack con Bootstrap 4 amplia posibilidades al lado de la interfaz. 



---

 
# 1. Preparación de recursos mediante webpack y sprockets

## 1.1 Quitar algunas gemas obsoletas y remplazarlas por paquetes npm

De `Gemfile` retire:
```
gem `chosen-rails`
gem 'font-awesome-rails'
gem 'jquery'
gem 'turbolinks'
gem 'twitter-bootstrap-rails'
```
Ejecute
```sh
bundle update; bundle install
```
Y después pase a paquetes npm con:
```sh
yarn add @rails/ujs  turbolinks chosen-js jquery expose-loader popper.js bootstrap font-awesome
```
Esto último debe modificar el archivo `package.json`, el cual debe incluir los paquetes mencionados.
Y después de esto ejecute:
```sh
CXX=c++ yarn install
```

## 1.2 Transmitir hojas de estilo de los diversos paquetes actualizados mediante sprockets pero los javascript mediante webpack:

Indicamos a sprockets que pueda usar como fuente los paquetes npm añadiendo en `config/initializers/assets.rb`:
```ruby
Rails.application.config.assets.paths << Rails.root.join('node_modules')
```
De los diversos archivos de `app/assets/stylesheets` quitamos inclusiones a versión anterior de bootstrap, es decir quitamos líneas de la forma:
```css
=require twitter-bootstrap-static/bootstrap
```
Indicamos a sprockets que emplee los CSS listos de los paquetes recientes, aprovechando que sip ya los configura, editando `app/assets/stylesheets/application.css` para asegurar que incluye:
```css
*= require sip/application.css
```
antes de
```css
*= require_self
```


En `app/javascript/packs/application.js` indicamos que Javascripts cargar:
```js
require("@rails/ujs").start()
require("turbolinks").start()

import {$, jQuery} from "jquery"

import "popper.js"
import "bootstrap"
import "chosen-js/chosen.jquery"
```
Aseguramos la carga de jQuery de forma global mientras se tenga esa dependencia en javascripts servidos por Sprockets modificando `config/webpack/environment.js` para dejar algo como lo siguiente (sin puntos suspensivos):

```js
const { environment } = require('@rails/webpacker')
...

const webpack = require('webpack')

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
Si emplea una maquetación general diferente a la de sip asgurese de modificar en `app/views/layouts/application.html.erb` el orden entre lo preparado por sprockets y lo preparado por webpack:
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

## 1.3 Arranque de la aplicación

Tenga en cuenta que antes iniciar la aplicación en modo desarrollo, ahora es preferible ejecutar:
```sh
RAILS_ENV=development bin/rails assets:precompile --trace
```



# 2. Cambios a plantillas ERB

A continuación documentamos como remplazar algunas funciones auxiliares de la gema `twitter-bootrap-rails`, aún cuando en sip las hemos definido para usos comunes (en `app/helpers/sip/bootstrap_helpers.rb`). 


## 2.1 Barra de navegación sin ayudadores

Cambiar
```erb
    <%= nav_bar :fixed => :top, 		￼
￼       :brand => content_for?(:titulo) ? yield(:titulo) : Sip.titulo,		￼
￼       brand_link: sip.root_url, 		￼     
￼       :responsive => true do 		￼       
￼     %>		￼         
￼       <%= yield :menu %>		￼       
￼     <% end %>
```

Por
```erb
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <a class="navbar-brand" href="<%= main_app.root_url %>">
    <%= content_for?(:titulo) ? yield(:titulo) : Sip.titulo %>
  </a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarSupportedContent" aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navegation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarSupportedContent">
    <%= yield :menu %>
  </div>
</nav>
```

## 2.2 Menús sin ayudadores

Cambiar
```erb
 <%= menu_group do %>
...
 <% end %>
```
por
```erb
  <ul class="navbar-nav mr-auto">
...
  </ul>
```
Cambiar
```erb
 <%= drop_down "Formularios" do %>
   <%= menu_item "Listado", mr519_gen.formularios_path %>
   <%= menu_item "Nuevo", mr519_gen.new_formulario_path %>
...
  <% end %>
```
por
```erb
 <li class="nav-item dropdown">
￼   <a class="nav-link dropdown-toggle" href="#" id="navbarDropdown" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">Formularios</a>
   <div class="dropdown-menu" aria-labelledby="navbarDropdown">
     <%= link_to 'Listado',
       mr519_gen.formularios_path, 
       class: 'dropdown-item' %>
     <%= link_to 'Nuevo',
       mr519_gen.new_formulario_path, 
       class: 'dropdown-item' %>
...
   </div>
  </li>
```

Cambiar
```erb
<%= menu_group :pull => :right do %>
...
<% end %>
```
Por 
```erb
<ul class="navbar-nav mr-auto navbar-right">
...
</ul>
```

## 2.3 Cambiar bootstrap_flash
Por algo como:
```erb
<% flash.each do |tipo, mensaje|  %>
  <%= mensaje %>
<% end %>  
```

3. Cambios en clases y atributos Bootstrap

* Las imagenes adaptables ya no tienen clase `img-responsive` sino `img-fluid`


# 4. Posibles cambios futuros
A futuro deseamos continuar cambios a nivel de interfaz en las siguientes líneas:
* Explorar más posibilidades con temas de Bootstrap 4 y mezclarlas con el concepto de temas que se inició en sip recientemente: https://getbootstrap.com/docs/4.3/getting-started/theming/
* Seguir las líneas generales que notamos a nivel de interfaz en otras aplicaciones rails recientes:
  - Usar módulos y webpack para implementarlo en navegadores
  - No emplear jQuery


## 4.1 Empleando webpacker de un motor

Quisieramos "factorizar" lo posible de los pasos anteriores en sip, sin embargo el soporte para motores de webpacker está apenas comenzando al momento de este escrito (ver <https://github.com/rails/webpacker/issues/348>) aún cuando ya hay documentación inicial: <https://github.com/rails/webpacker/blob/master/docs/engines.md>. Allí se describen un método de servir los recursos webpack del motor mediante Rack.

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

Ambos métodos dan rutas diferentes para los recursos del motor (i.e /mimotor-packs/) y para la aplicación (/packs). En modo de desarrollo esos espacios de nombres son servidos  por rack, pero no es tan claro en modo producción donde nginx tipicamente sirve `/packs` como hacerlo servir `/mimotr/packs` de una forma general ante cambio de versiones y ubicación de las fuentes de `mimotor`, ni tampoco como operaría si se cambia el punto de montaje de la aplicació (parece que cada vez es menos frecuente el escenario de punto de montaje diferente a / por la popularidad de docker que en general deja lo que corre en /).
