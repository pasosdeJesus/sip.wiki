En general ha sido un proceso sencillo y se nota aumento en la velocidad de arranque con la gema bootsnap.

Lo que se ha hecho es:

1. En el `Gemfile` cambiar la versión de rails por 5.2.1 (cuando salga), pero antes mejor usar una solución sobre 5.2.0 descrita en https://github.com/rails/rails/commit/4887f97bd8a8859294ad02ccea20d83a94ec0812 que resuelve el error `plugin_rails_options.rb uninitialized constant Minitest::Rails::TestUnit` como se describe en https://github.com/blowmage/minitest-rails/issues/209:

```
gem "rails", '~> 5.2.0', git: 'https://github.com/rails/rails.git', ref: '4887f97bd8a8859294ad02ccea20d83a94ec0812'
```
y agregar
```
gem 'bootsnap', '>=1.1.0', require: false
```

2. En `config/boot.rb` (o en el caso de motores en `test/dummy/config/boot.rb`) agregar:
```
require 'bootsnap/setup'
```

3. Eliminar de `config/initializers/new_framework_defaults.rb`  (o `test/dummy/config/initializers/new_framework_defaults.rb` en el caso de motores) las líneas 
```
# Require `belongs_to` associations by default. Previous versions had false
Rails.application.config.active_record.belongs_to_required_by_default = false
```


4. En sitios de producción cifrar secretos con:
```sh
EDITOR=vim rails credentials:edit
RAILS_ENV=production EDITOR=vim rails credentials:edit
```