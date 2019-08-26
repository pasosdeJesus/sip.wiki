La función de webpacker y sprockets es la misma: desplegar junto con el HTML de su aplicación los recursos javascript, CSS e imagenes que esta requiere. 

sprockets y la tubería de recursos es histórica de Rails, pero `webpacker` es una gema que usa la herramienta `webpack`, la cual es más estándar en el mundo Javascript y da más modularidad. Por esto el equipo de desarollo de Rails y las aplicaciones sobre Rails están migrando a webpacker.

webpacker despliega recursos como packs que son módulos, que compila en el directorio `public/packs` a partir de fuentes Javascript, CSS e imagenes disponibles en `app/javascript` y en `node_modules`. 
`app/javascript` debe tener sus fuentes Javascript y `node_modules` tendrá los paquetes (npm) Javascript 
 requeridos por sus fuentes y manejados por `yarn`.


# Ejemplo mínimo con trix

En rails 6 la forma por omisión de emplear el editor enriquecido `trix` es mediante webpacker.  A continuación pasos para lograr su operación:

* Asegure que webpacker y yarn ya están configurados, ver por ejemplo <https://github.com/pasosdeJesus/sip/wiki/Actualizaci%C3%B3n-a-Rails-6-en-6-pasos> para asegurar que puede ejecutar:
  ```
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
| .browserslistrc |  |
| app/javascript | Directorio donde pueden ubicar su aplicación JS o packs que requiera |
| app/javascript/packs/application.js | Referencia packs de webpacker por desplegar | 
| packages.json | Declara paquetes javascript requeridos y versión de cada. Inicia con paquete `webpacker`.  Podrá actualizar versión de todos con CXX=c++ yarn upgrade.  Se agregan paquetes con `yarn add *paquete*` y se eliminan con `yarn remove *paquete*` |
| node_modules | Directorio donde quedan los paquetes JS declarados en `packages.json` y descargados con `CXX=c++ yarn install` | 

  ```
   
  ```
con lo cual tendrá el archivo inicial con paquetes JS `packages.json` y estos mismos descargados en `node_modules`.  Tenga en cuenta que los recursos que maneje con sprockets deben seguir en `app/assets` mientras que inicialmente los que maneje con webpacker quedarán en `app/javascript`.  También verá el archivo `app/javascript/
* Como se explica en las guias de rails (https://edgeguides.rubyonrails.org/action_text_overview.html), ejecute: `rails action_text:install` y corra migraciones `bin/rails db:migrate`.  Con esto se realizarán entre otros los siguientes cambios:
   * En `packages.json` al diccionario del atributo `dependencies` se añadirá  `"trix": "^1.0.0"`
   * En `app/javascript/packs/application.js` se agregará: 
        ```
        require("trix")
        require("@rails/actiontext")
        ```

*  En `config/initializers/assets.rb` agregar:
       ```
       Rails.application.config.assets.paths << Rails.root.join('node_modules')
       ```
