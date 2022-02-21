

# Controladores stimulus de motores disponibles en aplicación que usa esbuild

Suponemos que tiene una aplicación rails 7 que usa `esbuild` para construir fuentes javascript
de `app/javascript/` con punto de entrada `app/javascript/application.js` para dejarlas en `app/assets/build`.  

También suponemos que en su aplicación usa `stimulus` reciente y que lo instaló con 
`bin/rails stimullus:install` por lo que tiene:
* En su `Gemfile` está la gema `stimulus-rails`.
* Un directorio `app/javascript/controllers` que incluye archivos `index.js` (que carga los controladores existentes) y  
`app/javascript/controllers/application.js` que inicializa Stimulus.
* Que el punto de entrada principal `app/javascript/application.js` incluye los controladores Stimulus mediante:
```js
import './controllers'
```
Finalmente suponemos que el o los motores con controladores stimulus que va a usar definen esos
controladores en `app/javascript/controllers`

Dado esto, para usar los controladores stimulus de los motores:

1. En la aplicación donde se vayan a usar, una vez el motor esté en el Gemfile ejecutar
  `bin/rails sip:stimulus_motores`  Se trata de una tarea `rake` que enlazará 
  simbólicamente los directorios `app/javascript/controllers` 
  de cada motor usado por la aplicación en `app/javascript/controllers` de la aplicación 
  (en un directorio con el nombre del motor) y después ejecutará la tarea `stimulus:manifest:udpate` 
  que regenerará el archivo `app/javascript/controllers/index.js` referenciando los controladores 
  de la aplicación y de los motores.   Así un controlador del motor `sip` de nombre `mi-controlador` se 
  podrá referenciar como `sip--mi-controlador`.  Recomendamos que en `.gitignore` agregue cada directorio
  enlazado de motores en `app/javascript/controllers`

2.  `esbuild` podrá operar con estos controladores siempre que al compilar se use la opción 
  `--preserve-symlinks`. Por eso si hace falta edite su archivo `package.json` y cambie la tarea 
  `build` para agregarla. i.e:
   ```json
   "scripts": {
        "build": "esbuild app/javascript/*.* --preserve-symlinks --bundle --sourcemap --outdir=app/assets/builds"
    }
    ```
    o si emplea el API de `esbuild` añada al objeto pasado al método `build`:
    ```
    preserveSymlinks: true
    ```

#  Recarga viva en navegador y uso de `foreman`

Como se explica en el artículo 