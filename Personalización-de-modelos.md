Casi todos están en el espacio de nombres ```Sip``` excepto ```usuario``` y ```ability``` (usados por Devise y CanCanCan sin espacio de nombres).  Por esto se usan 2 técnicas para personalizar modelos:

### Mixins

Se usa con todas las tablas en espacio de nombres ```sip_```, por lo cual se definen de verdad en ``lib/sip/concerns/models``` y en ```app/models/sip``` sólo  se incluyen.  

Si motores descendientes de ```sip``` debe modificarlos, se espera que usen la misma técnica, recordando que ```concerns/models/mimodelo``` puede incluir el módulo de sip ubicado en ```lib/sip/concerns/models/mimodelo```.   Si una aplicación requiere modificar uno de estos modelos puede hacerlo con la misma técnica o en ```app/models/sip``` incluir ```lib/sip/concerns/models/mimodelo``` y modificarlo.

### Herencia con ```ability``` y ```usuarios```

Por si se quiere usar el método de mixins, al igual que en otros modelos se definen ```lib/sip/concerns/models/{ability,usuario}.rb``` y en ```app/models/sip/{ability,usuario}.rb``` sólo se incluyen.  

En motores descendientes podría usarse la misma técnica, pero es más breve definir ```app/models/mimotor/{ability,usuario}.rb``` como clases descendientes de Sip::Ability y Sip::Usuario respectivamente y personalizar.

Se espera que las aplicaciones creen ```app/models/ability.rb``` y  ```app/models/usuario.rb``` que hereden respectivamente de Sip::Ability y Sip::Usuario (o sus equivalentes en otros motores descendientes de sip, como Mimotor::Ability y Mimotor::Usuario).
  

