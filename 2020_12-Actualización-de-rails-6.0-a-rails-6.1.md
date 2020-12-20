# Introducción

Aplica el procedimiento general de actualización descrito en {ACT2020}, al que complementariamos que primero deben actualizarse los motores, desde los más básicos (en Pasos de Jesús comenzamos con sip) hasta los que usen más motores. A medida que se actualicen todos los motores y librerías de las que dependa una aplicación esta puede actualizarse.

La actualización de cada motor o aplicación se hace como se explica en {ACT2020}:
* Tener pruebas de regresión operando en la última versión parche de la serie 6.0 (e.g 6.0.3.4)
* Pasar a la última versión parche de la versión menor siguiente (e.g 6.1.0) especificandolo en `Gemfile` por ejemplo con:
```
gem 'rails', '~> 6.1.0'
```
* Actualizar dependencias a unas que usen Rails 6.1 y ejecutar `bundle update; bundle install`
* 

# Bibliografía
{ACT2020} <https://edgeguides.rubyonrails.org/upgrading_ruby_on_rails.html>