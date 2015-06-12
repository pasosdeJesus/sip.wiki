
La página principal, el listado de tablas básicas y el acceso a "Acerca de" se definen en el controlador ```app/controllers/sip/hogar_controller.rb``` y sus vistas ```app/views/sip/hogar```.  
Para modificar el controlador en otro motor Mimotor se recomienda en ```app/controllers/Mimotor/hogar_controller.rb``` que herede de Sip::HogarController, que modifique lo necesario y que sea referenciado desde el config/routes.rb .

Se recomienda modificar la vista hogar en  ```app/views/sip/hogar``` que por lo menos debería incluir en repositorio git ```_local.html.erb.plantilla``` que se espera copiar y modificar en instalaciones locales como  ```_local.html.erb```

El controlador de la aplicación completa ```app/controllers/application_controller.rb``` no se necesita en motores, en aplicaciones basta que sea:
```
# encoding: UTF-8
require 'sip/application_controller'
class ApplicationController < Sip::ApplicationController
  protect_from_forgery with: :exception
end
```

