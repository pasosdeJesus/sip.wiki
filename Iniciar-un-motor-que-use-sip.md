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

Edite el archivo `test/dummy/config/database.yml  y ponga datos de la base de datos que usara para desarrollar y probar, por ejemplo en default agregar:
```yaml
host: /var/www/var/run/postgresql
```

Establezca username, password y cambiar nombres de bases en devolpment: test: y production:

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

Y uselo desde el nuevo archivo de prueba `test/dummy/app/models/ability.rb`:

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
Suponiendo que ya tiene un usuario `miusuariopg` que puede crear bases en PostgreSQL y que lo haya configurado en test/dummy/config/database.yml, cree  e inicialice base de datos de ejemplo (digamos que haya configurado sipd_des en config/database.yml):

```sh
$ createdb -U miusuariopg -h /var/www/var/run/postgresql sipd_des
$ cd test/dummy
$ bin/rails dbconsole
sipd_des=# \i ~/tmp/sip/test/dummy/db/structure.sql
sipd_des=# create collation es_co_utf_8 (locale = 'es_CO.UTF-8');
sipd_des=# \q
$ bin/rails db:setup
```

Prepare como semillas iniciles para su base de datos las que provienen de sip 

# Referencias
{1} https://guides.rubyonrails.org/engines.html