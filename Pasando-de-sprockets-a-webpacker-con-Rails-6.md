# Ejemplo mínimo con trix

En rails 6 la forma por omisión de emplear el editor enriquecido `trix` es mediante webpacker.  Los pasos que se requieren para que opere son:
- Asegure que webpacker y yarn ya están configurados, ver por ejemplo: <https://github.com/pasosdeJesus/sip/wiki/Actualizaci%C3%B3n-a-Rails-6-en-6-pasos>
- Como se explica en las guias de rails (https://edgeguides.rubyonrails.org/action_text_overview.html), ejecute: `rails action_text:install` y corra migraciones `bin/rails db:migrate`.  Con esto se realizarán entre otros los siguientes cambios:

      * En `packages.json` al diccionario del atributo `dependencies` se añadirá  `"trix": "^1.0.0"`
      * En `app/javascript/packs/application.js` se agregará: 
        ```
        require("trix")
        require("@rails/actiontext")
        ```

-  En `config/initializers/assets.rb` agregar:
       ```
       Rails.application.config.assets.paths << Rails.root.join('node_modules')
       ```
