Como se explica en {1}

  rails plugin new mimotor --mountable --database=postgresql --skip-keeps

Edite el archivo mimotor/mimotor.gemspec y modifique las descripciones que dicen TODO y agregue:

s.add_dependency "sip"

Edite el archivo Gemfile y agregue:

gem 'sip', git: "https://github.com/pasosdeJesus/sip.git"

Edite el archivo test/dummy/config/database.yml y ponga datos de la base de datos que usara para desarrollar y probar, por ejemplo en default agregar:
host: /var/www/var/run/postgresql
Poner username, password y cambiar nombres de bases en devolpment: test: y production:



! Referencias
{1} https://guides.rubyonrails.org/engines.html