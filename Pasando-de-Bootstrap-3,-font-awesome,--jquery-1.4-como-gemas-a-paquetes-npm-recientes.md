Es un cambio complejo porque requiere varios niveles de cambio:

* A nivel de experiencia de usuario, comenzando con tipografía por omisión de 16px (mientras que en bs3 era 14px).
* A nivel de temas en sip, pues queremos adoptar más las posibilidades de temas de Bootstrap 4: https://getbootstrap.com/docs/4.3/getting-started/theming/
* A nivel de atributos HTML y CSS pues algunos cambiaron de la versión 3 a la 4 https://www.quackit.com/bootstrap/bootstrap_4/differences_between_bootstrap_3_and_bootstrap_4.cfm. 
* A nivel de plantillas ERB pues ya no se cuenta con ayudadores de la gema de Bootstrap 3.  Sin embargo simple-form si tiene buen soporte para Bootstrap 4: http://simple-form-bootstrap.plataformatec.com.br/
* A nivel de preparación de páginas HTML y sus CSS y Javascript, pues aunque hay una gema para Bootstrap 4 (<https://github.com/twbs/bootstrap-rubygem>) que emplea sprockets, consideramos que emplear webpack con Bootstrap 4 amplia posibilidades al lado de la interfaz. 

---

 
# 1. Preparación de recursos mediante webpack y sprockets

Por el momento preferimos seguir preparando HTML y CSS mediante sprockets, pero se procurará preparar todo el Javascript que sea posible mediante webpack (el código Javascript legado de motores y gemas que requiera sprockets se seguirá preparando con sprockets mientras se actualizan gemas y motores).

## 1.1 Quitar algunas gemas obsoletas y remplazarlas por paquetes npm

De `Gemfile` retire:
```
gem 'twitter-bootstrap-rails'
gem 'jquery'
gem 'font-awesome-rails'
gem 'turbolinks'
```

Ejecute 
```sh
bundle update; bundle install
```

Como Bootrap4 como paquete npm requiere popper.js y jquery, ejecute:
```sh
yarn add @rails/ujs 
yarn add turbolinks
yarn add @rails/activestorage
yarn add channels
yarn add jquery
yarn add expose-loader
yarn add popper.js
yarn add bootstrap
yarn add font-awesome
CXX=c++ yarn install
```

Esto último debe modificar el archivo `package.json`, el cual debe incluir algo como:
```json
"dependencies": {
  "@rails/webpacker": "^4.0.7",
  "bootstrap": "^4.3.1",
  "jquery": "^3.4.1",
  "popper.js": "^1.16.0"
...

}
```

Y después de esto ejecute:

```sh
CXX=c++ yarn install
```

## 1.2 Transmitir hojas de estilo de los diversos paquetes actualizados mediante sprockets pero los javascript mediante webpack:

Indicamos a sprockets que emplee como fuente los paquetes npm añadiendo en `config/initializers/assets.rb`:
```ruby
Rails.application.config.assets.paths << Rails.root.join('node_modules')
```
De los diversos archivos de `app/assets/stylesheets` quitamos inclusiones a versión anterior de bootstrap, es decir quitarmos líneas de la forma:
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
require("@rails/activestorage").start()
require("channels")

import {$, jQuery} from "jquery";

import "popper.js"
import "bootstrap"
import "bootstrap/js/dist/dropdown"         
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
Y en `app/views/layouts/application.html.erb` el orden entre lo preparado por sprockets y lo preparado por webpack:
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

Tenga en cuenta que antes iniciar la aplicación en modo desarrollo, es preferible ejecutar:
```sh
RAILS_ENV=development bin/rails assets:precompile --trace
```

## 1.4 Empleando webpacker de un motor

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
