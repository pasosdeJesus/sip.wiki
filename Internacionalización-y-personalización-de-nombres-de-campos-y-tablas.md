Puede hacerse en la aplicación (o motores descendientes) en:

* ```config/locale/es.yml```
* Los campos de un módelo también pueden personalizarse en ```app/modelos/mimodelo.rb``` con algo como:
```
def self.human_attribute_name(atr)
  if (atr.to_s == "{:proyecto_ids=>[]}")
    "Proyectos"        
  else 
    super(atr) 
  end 
end
```
