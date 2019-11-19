
Describimos el procesamiento que se hizo a datos veredales del 2017 obtenidos del DANE:

# 1. Fuente de datos

A 18.Nov.2019 desde el sitio del DANE http://geoportal.dane.gov.co/servicios/descarga-y-metadatos/descarga-nivel-de-referencia-de-veredas/ se elige 2017 y en el enlace que dice SHP se descarga una capa con veredas de Colombia en 2017 según el DANE.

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
  - 34264,15001,15001005,BOYACÁ,TUNJA,PIRGUA,2012,CATASTRO IGAC,NULL,1,"169,137616447",15,
  - 34307,85440,85440010,CASANARE,VILLANUEVA,EL TRIUNFO,INDF,CORPORINOQUIA REVISIÓN EOT 2010,NULL,1,"645,469041258",85,
  -  34320,63690,63690017,QUINDÍO,SALENTO,EL ROBLE,2017,POT SALENTO,CON CENTRO POBLADO,1,"637,072989831",63,
  - 34322,63470,63470011,QUINDÍO,MONTENEGRO,LA CABAÑA,2017,POT MONTENEGRO,NULL,1,"24,2093589042",63,
  - 34326,63001,63001041,QUINDÍO,ARMENIA,VEREDA SANTA ANA,2017,POT 2017,NULL,1,"59,1269185651",63,
  - 34375,17001,17001052,CALDAS,MANIZALES,MORROGACHO PARTE,2009,DANE - ESRI,NULL,1,"140,926840678",17,
  - 34428,50001,50001021,META,VILLAVICENCIO,LA CECILIA,2009,POT,NULL,1,"362,963873637",50,
  - 34461,05129,05129008,ANTIOQUIA,CALDAS,LA CORRALA,2000,POT MUNICIPIO DE CALDAS,NULL,1,"2455,401088",05,
  -34463,05001,05001032,ANTIOQUIA,MEDELLÍN,LAS PALMAS,2006,ALCALDIA MUNICIPAL,NULL,1,"1225,52626878",05,
  - 34496,23660,23660006,CÓRDOBA,SAHAGÚN,CABECERA,2011,POT,CAMBIO DE CODIGO Y NOMBRE DE MPIO,1,"513,89223375",23,
  - 34508,08001,08001002,ATLÁNTICO,BARRANQUILLA,JUAN MINA (2 veces)
  - 34543,47245,47245008,MAGDALENA,EL BANCO,PUERTO ESTRELLA,INDF,DEFENSORIA,NULL,1,"22873,4467108",47,
  - 19807040,CAUCA,TIMBÍO,TIMBIO (repetido 2 veces)
  - 76364014,VALLE DEL CAUCA,JAMUNDÍ,SAN ISIDRO,2010,PBOT JAMUNDI (repetido 1 vez)
  
