Supongamos que en una aplicación que usa sip y que usa los 2 roles por omisión (administradores y operadores) necesita que los ambos roles administren actividades, es decir que puedan ver, crear, editar y eliminar actividades.  Una actividad constará de un nombre, un valor y una fecha.  

Si aún no tiene una aplicación que use Sip, vea primero [Iniciar un sistema de información usando Sip](https://github.com/pasosdeJesus/sip/wiki/Iniciar-un-sistema-de-informaci%C3%B3n-usando-Sip).

Como la aplicación se dirige a usuarios de Colombia todo debe verse en español (incluyendo URLs), los nombres de las actividades deben compararse en español, los valores monetarios con localización de Colombia (e.g 1.000,4) y las fechas también deben estar en el formato de Colombia (e.g 10/Ene/2010).

# 1. Generación parcial 

En una aplicación que ya use sip (ver [Iniciar un sistema de información usando Sip](https://github.com/pasosdeJesus/sip/wiki/Iniciar-un-sistema-de-informaci%C3%B3n-usando-Sip)), puede generar una migración parcial (para crear la tabla), el modelo y controlador con:
```sh
$ DISABLE_SPRING=1 bin/rails g sip:modelo actividad actividades
```
Note que se requiere la forma singular del modelo (i.e actividad) y la plural (i.e actividades), pues la tabla y el modelo usaran la forma singular, mientras que el controlador y las vistas usarán la forma plural.

Tras generar archivos, complete la aplicación siguiendo las instrucciones que el generador da y que detallamos a continuación.

# 2. Modificar la migración generada

Por ejemplo para que quede:
```rb
class CreateActividad < ActiveRecord::Migration[5.2]
  def change
    create_table :actividades do |t|
      t.text :nombre, limit: 254, null: false, collation: 'es_co_utf_8'
      t.date :fecha
      t.decimal :valor
      t.timestamp :created_at
      t.timestamp :updated_at
    end
  end
end
```

# 3. Establecer Control de Acceso

Modifique `app/models/ability.rb` agregando el control de acceso y su descripción.  Suponiendo que le quisiera dar acceso para administrar las actividades a los roles ROLADMIN y ROLANALISTA tendría que:
1. Agregar `can :manage, ::Actividad` en los casos de Ability::ROLADMIN y Ability::ROLANALISTA de la función initialize.
2. Modificar ROLES_CA para agregar la descripción de este acceso para los roles indicados (si no ha cambiado los ROLES por omisión de SIP, serán 1 para ROLADMIN y 5 para ROLANALISTA), por ejemplo:
```rb
ROLES_CA = [
      "Administrar actividades. " +
      "Crear copias de respaldo cifradas. " +
      "Administrar usuarios. " +
      "Administrar tablas básicas. " #1,
      "", #2
      "", #3
      "", #4
      "Administrar actividades. ",  #5
      "" #6
    ]
```

# 4. Inflección plural en español

Agregue manualmente la inflección no regular (para el inglés) en `config/initializers/inflections.rb` al estilo:
```rb
  inflect.irregular 'actividad', 'actividades'
```

# 5. Nombres en español

Agregue el nombre del modelo y sus campos en español en `config/locales/es.yml`, por ejemplo si no tenía otras cadena en este archivo quedaría:
```yml
es:
  activerecord:
    attributes:
      "actividad":
        actividad: Actividad
        actividades: Actividades
        nombre: Nombre de la actividad
        fecha: Fecha de la actividad
        valor: Costo
```

# 6. Editar el modelo generado

Indique por ejemplo que la fecha y el valor serán localizados, que el nombre es requerido y que cuando se presente una actividad (por ejemplo en listados) debe presentarse su identificación un guión y el nombre.

```rb
# encoding: UTF-8

class Actividad < ActiveRecord::Base
  include Sip::Modelo
  include Sip::Localizacion

  campofecha_localizado :fecha
  flotante_localizado   :valor

  validate :nombre, presence: true

  def presenta_nombre
    "#{id} - #{nombre}"
  end
end
```

# 7. Editar el controlador generado

# 8. Lanzar la aplicación
