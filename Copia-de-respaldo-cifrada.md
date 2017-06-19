
Se recomienda con periodicidad (por ejemplo mensual) descargar
y archivar un respaldo seguro de los anexos y la base de datos y almacenarlo en uno o varios discos externos que no mantengan conectados a computador alguno.
Un respaldo de estos se puede usar para reconstruir el sitio o para cambiar de hospedaje
o de plataforma si alguna vez se requiere.

Se recomienda elegir una clave que sólo las personas responsables de la
organización conozcan y cambiarla por ejemplo anualmente.

> ***Aviso***
> *La clave es indispensable para acceder al archivo de respaldo.*
> *Si olvida la clave perderá la información.*

La copia cifrada se descarga desde el menú __Administración->Respaldo cifrado__ que lo
conducirá a formulario que solicita clave y confirmación (es decir repetir la clave).

Una vez de una clave y su confirmación se descargará un archivo, se trata
de un comprimido de los anexos y de la base de datos pero cifrado con la
clave que suministró y un algoritmo de cifrado (AES-256).

Para poder descomprimir y descifrar el archivo descargado se requiere el
programa 7-zip disponible en [http://7-zip.org](http://7-zip.org).
En el caso de Ubuntu 16.04 basta instalar el paquete ```p7zip-full``` para que opere la extracción con Archive Manager (la aplicación por omisión para manejar archivos comprimidos).
