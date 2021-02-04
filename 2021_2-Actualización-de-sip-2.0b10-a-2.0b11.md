* La rama principal ya no es `master` sino `main`
* La configuración para arrancar la aplicación ya no se hace copiando varios archivos plantilla sino que se hace mediante variables de ambiente que se centralizan en `.env` y que se manejan con dotenv en modos de desarrollo y prueba y pasando las variables explicitas desde el sistema operativo en modo de producción (en todo caso debe copiarse .env.plantilla en .env).


# Para convertir un motor o aplicación a las nuevas convenciones

* Sigue las nuevas convenciones respecto a variables de configuración en el ambiente descritas en: <https://github.com/pasosdeJesus/sip/blob/main/doc/convenciones.md#configuraci%C3%B3n-de-aplicac%C3%ADon-ruby-on-rails-en-variables-de-ambiente>
* En el Gemfile cambia  
  * la rama de sip a main, ubicando:
    ```
    gem 'sip', # Motor generico        
     git: 'https://github.com/pasosdeJesus/sip.git'
    ```
    y cambiando por
    ```
    gem 'sip', # Motor generico        
      git: 'https://github.com/pasosdeJesus/sip.git', branch: 'main'
    ``` 
  * agrega la gema `dotenv-rails` en una sección sólo para modos development y test
  * si hace falta en la sección `development` agrega la gema `puma`

