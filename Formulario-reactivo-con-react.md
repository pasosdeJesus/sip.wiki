El ejercicio por realizar es agregar un registro a la tabla ubicación mediante un formulario.
Pero al editar cuando se eliga un centro poblado debe mostrar automáticamente el tipo de centro poblado.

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
