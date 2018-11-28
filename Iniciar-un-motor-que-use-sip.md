Como se explica en {1}
```sh
rails plugin new mimotor --mountable --database=postgresql --skip-keeps
```

Pase al directorio mimotor y edite el archivo `mimotor.gemspec` para modificar  las descripciones que dicen TODO y agregar:
```ruby
s.add_dependency "sip"
```

Edite el archivo `Gemfile` y agregue:
```ruby
gem 'sip', git: "https://github.com/pasosdeJesus/sip.git"
```

Cree el archivo app/models/mimotor/ability.rb donde se configurará control de acceso, inicialmente con:
```ruby
# encoding: UTF-8
module Mimotor
  class Ability  < Sip::Ability

    BASICAS_PROPIAS = []

    def tablasbasicas
      Sip::Ability::BASICAS_PROPIAS +
        Mimotor::Ability::BASICAS_PROPIAS
    end
  end
end
```

Antes de comenzar a crear tablas básicas y otras tablas, es conveniente que vea corriendo la aplicación de prueba disponible en test/dummy para eso siga las instrucciones de https://github.com/pasosdeJesus/sip/wiki/Iniciar-un-sistema-de-informaci%C3%B3n-usando-Sip

En esas instrucciones tener en cuenta:

Usar el nuevo ability.rb desde `test/dummy/app/models/ability.rb`:

```ruby
# encoding: UTF-8
class Ability  < Heb412Gen::Ability

  # Autorizacion con CanCanCan
  def initialize(usuario = nil)
    # Sin autenticación puede consultarse información geográfica 

    can :read, [Sip::Pais, Sip::Departamento, Sip::Municipio, Sip::Clase]
    if !usuario || usuario.fechadeshabilitacion
      return
    end
  end
end
```

Tras crear la base de datos es conveniente que la inicialice con la estructura y datos semillas de sip.
Descargue la estructura de las fuentes de sip directorio test/dummy/db/structure.rb usela así (remplace miusuariopg por el usuario en postgresql que configuró en database.yml y sipd_des por la base de datos de desarrollo):

```sh
$ cd test/dummy
$ bin/rails dbconsole
sipd_des=# \i ~/tmp/sip/test/dummy/db/structure.sql
sipd_des=# create collation es_co_utf_8 (locale = 'es_CO.UTF-8'); --en caso de que tenga problemas con es_co_utf-8 pero remplazando es_CO.UTF-8 con el nombre del locale en su sistema
sipd_des=# \q
```

Prepare como semillas iniciales para su base de datos las que provienen de sip editando:
`test/dummy/db/seeds.rb`:
```ruby
# encoding: UTF-8
conexion = ActiveRecord::Base.connection();

# De motores
Sip::carga_semillas_sql(conexion, 'sip', :datos)
motor = ['sipd', '../..']
motor.each do |m|
    Sip::carga_semillas_sql(conexion, m, :cambios)
    Sip::carga_semillas_sql(conexion, m, :datos)
end

# Usuario para primer ingreso sip, sip
conexion.execute("INSERT INTO usuario 
  (nusuario, email, encrypted_password, password, 
  fechacreacion, created_at, updated_at, rol) 
  VALUES ('sip', 'heb412@localhost', 
  '$2a$10$uPICXBx8K/csSb5q3uNsPOwuU1h.9O5Kj9dyQbaCy8gF.5rrPJgG.',
  '', '2014-08-14', '2014-08-14', '2014-08-14', 1);")
```

# Referencias
{1} https://guides.rubyonrails.org/engines.html