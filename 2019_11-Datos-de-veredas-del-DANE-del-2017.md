
Describimos el procesamiento que se hizo a datos veredales del 2017 obtenidos del DANE:

# 1. Fuente de datos

A 18.Nov.2019 desde el sitio del DANE http://geoportal.dane.gov.co/servicios/descarga-y-metadatos/descarga-nivel-de-referencia-de-veredas/ se elige 2017 y en el enlace que dice SHP se descarga una capa con veredas de Colombia en 2017 según el DANE.

Según https://geoportal.dane.gov.co/acerca-del-geoportal/licencia-y-condiciones-de-uso/ esta información tiene licenciamiento Creative Commons que sólo exige crédito.

Del comprimido se extrae CRVeredas_2017.dbf que se abre con LibreOffice Calc, se guarda como CSV y se deja una copia en https://github.com/pasosdeJesus/sip/blob/datos/CRVeredas_2017.csv

# 2. Pruebas de consistencia con DIVIPOLA 2018

Se hacen pruebas de consistencia respecto al DIVIPOLA 2018 inicialmente disponible en: https://geoportal.dane.gov.co/metadatos/historicos/archivos/Listado_2018.xls
con copia en 
https://danzadoresdejesucristo.onlyoffice.com/products/files/doceditor.aspx?fileid=6068570&action=view&doc=WWNOSk1PeXpYVVpOUWhNaVMxUUJsUk9WTzkwV0NUMWpxWjV1VFpCUlpqUT0_IjYwNjg1NzAi0

Se encuentran los siguientes errores:
- En 73 registros el departamento no es correcto
- En 183 registros el municipio no es correcto
- 2930 registros corresponden a veredas con nombre repetido en el mismo municipio (en 70 registros con el mismo código de vereda).
- 2779 registros son veredas con nombre SIN DEFINIR y 3 con nombre SD (podría agregarseles el código de la vereda para diferenciarlos).
- 93 registros emplean guión, paréntesis o punto de manera errada.

El detalle de los errores se deja en una hoja de cálculo:
https://github.com/pasosdeJesus/sip/raw/datos/geografia/problemas_CRVeredas_2017_Dane.ods

Por otra parte encontramos que 4034 veredas tienen el mismo nombre que un Centro Poblado en el DIVIPOLA de referencia que se usó. Algunos pueden estar bien (las que hayan pasado de ser veredas a ser centros poblados del 2017 al 2018). El listado se ha dejado en:
https://github.com/pasosdeJesus/sip/raw/datos/geografia/CRVeredas_2017_Dane_CP_DIVIPOLA_2018.ods


# 3. Otras observaciones

También notamos que 24 veredas tienen un nombre que es un número (e.g. 274058, 275057, etc) que en su gran mayoría como fuente dicen CÓDIGO POSTAL.

Encontramos 112 veredas cuya vigencia dice `ESRI` (aún cuando las demás tienen un año entre 1990 y 2017 o la palabra `INDF`).

# 4. Correcciones 
- Se corrigieron los 73 departamentos y los 183 municipios que eran diferentes en DIVIPOLA 2018 privilegiando los del DIVIPOLA 2018.
- De las veredas repetidas se detectaron 70 que tenían el mismo código (aunque diferente área), las cuales se eliminaron 
- De las veredas repetidas 138 tenían un nombre que no era 'SIN DEFINIR' ni 'SD'
- A todas las veredas de nombre repetido se les agregó el código de la vereda al final entre paréntesis


# 5. Reporte al DANE

Para el caso del DIVIPOLA 2018 fue efectivo enviar reporte por Twitter en el sentido que aunque no nos respondieron, en una revisión reciente encontramos corregidos una muestra aleatoria de los errores reportados (ver https://github.com/pasosdeJesus/sip/wiki/Actualizaci%C3%B3n-a-Divipola-2018).  

El 19.Nov.2019 se envía un derecho de petición referenciando lo que se encontró al correo a sige@dane.gov.co, se publica  en https://github.com/pasosdeJesus/sip/raw/datos/geografia/derecho_de_peticion_correcciones_veredas_2017.pdf y se referencia en Twit: https://twitter.com/pasosdeJesus/status/1196913073354883072 

El 22.Jul.2020 se vuelve a enviar el derecho de petición corrigiendo enlaces (que habían sido por LibreOffice en el PDF).

Se recibió respuesta del DANE el 21.Ago.2020, la respuesta se publica en:
https://github.com/pasosdeJesus/sip/blob/datos/geografia/20202400205841%20-%20VIVIANA%20GUZMAN%20-%20Rta_VladimirTamara.pdf
