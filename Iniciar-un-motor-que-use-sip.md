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

Poner username, password y cambiar nombres de bases en devolpment: test: y production:



! Referencias
{1} https://guides.rubyonrails.org/engines.html