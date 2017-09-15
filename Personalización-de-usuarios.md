
Recomendamos emplear `usuario` como nombre de tabla y modelo para usuarios del sistema.  Al hacerlo pueden aprovecharse las diversas características que se han desarrollado para sip, comenzando porque se ha construido sobre Sip::Modelo así que las vistas son automáticas y el esfuerzo para desarrollar y mantener controladores y modelo es menor.


# 1. En aplicaciones

# 1.1 Modelo

El modelo usuario ubicado en `app/models/usuario.rb` debe incluir Sip::Concerns::Models::Usuario (u otro modulo de un motor que a su vez lo incluya).  Por ejemplo:
```
# encoding: UTF-8

require 'sip/concerns/models/usuario'

class Usuario < ActiveRecord::Base
  include Sip::Concerns::Models::Usuario
end
```

# 1.2 Controlador

El controlador se hace de manera análoga pero descendiente de Sip::ModelosController, por ejemplo `app/controllers/usuario_controller.rb`:
```
# encoding: UTF-8
require 'sip/concerns/controllers/usuarios_controller'

class UsuariosController < Sip::ModelosController
  include Sip::Concerns::Controllers::UsuariosController
end
```

Tal como en modelo en lugar de incluir el modulo de sip puede incluirse el de otro motor que a su vez incluya el de SIP.

## 1.3 Vistas

Se personalizan como otras vistas de modelos Sip::Modelo (ver <https://github.com/pasosdeJesus/sip/wiki/Vistas-autom%C3%A1ticas-con-Sip::Modelo-y-Sip::ModelosController>).


# 2. En motores

Definir particularidades del model en lib/mimotor/concerns/models/usuario.rb por ejemplo:
```
# encoding: UTF-8

require 'sip/concerns/models/usuario'

module Sivel2Gen
  module Concerns
    module Models
      module Usuario
        extend ActiveSupport::Concern
        include Sip::Concerns::Models::Usuario

        included do
          has_many :caso_usuario, foreign_key: "id_usuario", validate: true,
            class_name: 'Sivel2Gen::CasoUsuario'

          has_many :caso_etiqueta, foreign_key: "id_usuario", validate: true,
            class_name: 'Sivel2Gen::CasoEtiqueta'
        end
      end
    end
  end
end
```
En la aplicación de prueba `test/dummy` operar como en el caso de aplicaciones.

## 2.2 Controlador

## 2.3 Vistas

Si por ejemplo se necesita personalizar el campo presentado en un filtro poner el control por usar en `app/views/mimotor/usuario/_filtro_campo.html.erb`
