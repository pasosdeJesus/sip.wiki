# Configuración en servidor

Para que los usuarios puedan descargar copia de respaldo cifrada que les permite recuperar el sitio (volcado de la base de datos y anexos):
* Asegurar tener ```7z``` en servidor
* Agregar un menú o alguna manera para que los roles con permiso puedan descargar. Por ejemplo en app/views/layout/application.html.erb agregar:
```
<% if can? :manage, Sip::Respaldo7z %>
     <%= menu_item "Respaldo cifrado", sip.respaldo7z_path %>
<% end %>
```
* Agregar permiso para que los roles apropiados puedan descargar, por ejemplo entre las autorización para el rol ROLADMIN de ```app/models/ability.rb``` agregar:
```
when Ability::ROLADMIN
  can :manage, Sip::Respaldo7z
```

# Utilización por parte de usuarios finales
Se recomienda usarlo con periodicidad (por ejemplo mensual) para descargar
y archivar un respaldo seguro de los anexos y la base de datos.  Un respaldo
de estos se puede usar para reconstruir el sitio o para cambiar de hospedaje
o de plataforma si alguna vez lo requieren  (esperamos que no).

Se recomienda elegir una clave que sólo las personas responsables de la
organización conozcan y cambiarla por ejemplo anualmente.

> ![Aviso](img/aviso.png)
> ***Aviso***
> *La clave es indispensable para acceder al archivo de respaldo.*
> *Si olvidan la clave perderán la información.*

Se realiza desde el menú __Administración->Respaldo cifrado__ que lo
conducirá a formulario que solicita clave y confirmación.

Una vez de una clave y su confirmación se descargará un archivo, se trata
de un comprimido de los anexos y de la base de datos pero cifrado con la
clave que suministró y un algoritmo de cifrado (AES-256).

Para poder descomprimir y descifrar el archivo descargado se requiere el
programa 7-zip disponible en [http://7-zip.org](http://7-zip.org)

