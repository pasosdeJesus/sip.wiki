Casi todos están en el espacio de nombres ```Sip``` excepto ```usuario``` y ```ability``` (usados por Devise y CanCanCan sin espacio de nombres).  Por esto se usan 2 técnicas para personalizar modelos:

### Mixins

Se usa con todas las tablas en espacio de nombres ```sip_```, por lo cual se definen de verdad en ```lib/sip/concerns/models``` y en ```app/models/sip``` sólo  se incluyen.  

Si motores descendientes de ```sip``` debe modificarlos, se espera que usen la misma técnica, recordando que ```concerns/models/mimodelo``` puede incluir el módulo de sip ubicado en ```lib/sip/concerns/models/mimodelo```.   Si una aplicación requiere modificar uno de estos modelos (digamos departamento) se recomienda en ```app/decorators/sip/departamento_decorator``` con:
```
Sip::Departamento.class_eval do                                                   │~
                                                                                │~
  def self.metodo_de_clase
  ...
  end
end
```
Puede ver un ejemplo completo en https://github.com/pasosdeJesus/sivel2_sjrcol/blob/master/app/decorators/sivel2_gen/caso_decorator.rb

Las tablas básicas no requieren que se definan vistas, sino que su módelo incluya ```Sip::Basica``` y que su  controlador sea descendiente de ```Sip::Admin::BasicasController```, ver [Tablas Básicas](https://github.com/pasosdeJesus/sip/wiki/Tablas-B%C3%A1sicas)

### Herencia con ```ability``` y ```usuarios```

Por si se quiere usar el método de mixins, al igual que en otros modelos se definen ```lib/sip/concerns/models/{ability,usuario}.rb``` y en ```app/models/sip/{ability,usuario}.rb``` sólo se incluyen.   Las vistas de usuario se definen en ```app/views/sip/usuarios,``` incluyendo una vista parcial ```_usuario.html.erb```

En motores descendientes podría usarse la misma técnica, pero es más breve definir ```app/models/mimotor/{ability,usuario}.rb``` como clases descendientes de Sip::Ability y Sip::Usuario respectivamente y personalizar.  Pueden personalizarse las vistas de usuarios redefiniendolas en ```app/views/sip/usuarios```, puede aprovechar la vista parcial, como se hace en https://github.com/pasosdeJesus/cor1440_gen/tree/master/app/views/sip/usuarios

Se espera que las aplicaciones creen ```app/models/ability.rb``` y  ```app/models/usuario.rb``` que hereden respectivamente de Sip::Ability y Sip::Usuario (o sus equivalentes en otros motores descendientes de sip, como por ejemplo https://github.com/pasosdeJesus/cor1440/blob/master/app/models/ability.rb y https://github.com/pasosdeJesus/cor1440/blob/master/app/models/usuario.rb ).
  
Una convención respecto a permiso de ingresar a la página principal por parte de un usuario autenticado es que tenga la habilidad de CanCanCan: ```:contar,  Sip::Ubicacion``` Por esto en motores que sobrecargen la función ```initialize``` de ```ability.rb``` debe asegurarse de pemitir esta operación a todos los usuarios:
```
  can :contar, Sip::Ubicacion
```
