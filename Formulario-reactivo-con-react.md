El ejercicio por realizar es agregar un registro a la tabla ubicación mediante un formulario.
Pero al editar cuando se elija un centro poblado debe mostrar automáticamente el tipo de centro poblado.

# 1. Preparar fuentes
Actualice a ruby, rails y node más recients, así como a las gemas más recientes y a los paquetes yarn más recientes y verifique:
```
bundle update; bunlde install
CXX=c++ yarn upgrade
CXX=c++ yarn upgrade
bin/rails webpack:info
```

Incluso podría requerir aumentar manualmente la versión de `webpacker` y de `webpacker-dev-server` en `package.json`.  En Agosto de 2020 las versiones más recientes disponibles en adJ 6.7a1 son:
```
$ bin/rails webpacker:info
Ruby: ruby 2.7.1p83 (2020-03-31 revision a0c7c23c9c) [x86_64-openbsd]
Rails: 6.0.3.2                          
Webpacker: 5.2.1                        
Node: v12.16.1                          
Yarn: 1.22.4

@rails/webpacker:                       
/home/.../miap/
└── @rails/webpacker@5.2.1 
```

Actualice archivos de configuración de webpacker (se recomienda analizar cada diferencia --con `d`-- y aplicar cambios a archivos que usted no ha modificado --con `y`-- pero no en el caso de archivos que usted ha modificar --con `n` para dejar el suyo o con `m` para mezclar).
```
CXX=c++ bin/rails webpacker:install
```
El anterior realiza entre otros: webpacker:binstubs, 

# 1. Agregar react a un proyecto basado en sip
```
CXX=c++ yarn add react 
```
Editar el Gemfile para agregar
```
gem 'react-rails'
```
Editar `app/javascript/packs/application.js` para agregar:
```
var componentRequireContext = require.context("components", true);
var ReactRailsUJS = require("react_ujs");
var ReactRailsUJS.useContext(componentRequireContext);
```
Crear el directorio `app/javascript/components` donde se agregarán los componentes.


# 2. 



# 5. Referencias
* https://learnetto.com/blog/react-rails
* Ejemplos de Luis Alejandor Cruz: 
