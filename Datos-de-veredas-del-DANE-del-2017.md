A 18.Nov.2019 desde el sitio del DANE http://geoportal.dane.gov.co/servicios/descarga-y-metadatos/descarga-nivel-de-referencia-de-veredas/ se elige 2017 y en el enlace que dice SHP se descarga una capa con veredas de Colombia en 2017 según el DANE.

Del comprimido se extrae CRVeredas_2017.dbf que se abre con LibreOffice Calc, se guarda como CSV y se deja una copia en https://github.com/pasosdeJesus/sip/blob/datos/CRVeredas_2017.csv

Se hacen pruebas de consistencia respecto al DIVIPOLA 2018 inicialmente disponible en: https://geoportal.dane.gov.co/metadatos/historicos/archivos/Listado_2018.xls
con copia en 
https://danzadoresdejesucristo.onlyoffice.com/products/files/doceditor.aspx?fileid=6068570&action=view&doc=WWNOSk1PeXpYVVpOUWhNaVMxUUJsUk9WTzkwV0NUMWpxWjV1VFpCUlpqUT0_IjYwNjg1NzAi0

Se encuentran los siguientes errores:
- En 73 registros el departamento no es correcto
- En 183 registro el municipio no es correcto
- 2930 registros corresponden a veredas con nombre repetido en el mismo municipio (en algunos casos con el mismo código de vereda).
- 2779 registros son veredas con nombre SIN DEFINIR (podría agregatseles el código de la vereda para diferenciarlos).

El detalle de los errores se deja en la hoja de cálculo:
https://github.com/pasosdeJesus/sip/raw/datos/geografia/problemas_CRVeredas_2017_Dane.ods