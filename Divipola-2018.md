Describimos como se realizó la actualización de datos de SIP a los del DIVIPOLA 2018

1. Fuente de datos

Se descargó de https://geoportal.dane.gov.co/metadatos/historicos/archivos/Listado_2018.xls 
el título que tienen estos datos: 

Se hizo copia de lo descargado en: https://danzadoresdejesucristo.onlyoffice.com/products/files/doceditor.aspx?fileid=6068570&action=view&doc=WWNOSk1PeXpYVVpOUWhNaVMxUUJsUk9WTzkwV0NUMWpxWjV1VFpCUlpqUT0_IjYwNjg1NzAi0

Se trata de 8016  centros poblados organizados en columnas:
- Código del departamento
- Código del municipio
- Código del centro poblado
- Nombre del Departamento (mayúsculas y minúsculas)
- Nombre del municipio (mayúsculas)
- Nombre del centro poblado (mayúsculas)
- Sigla del tipo de centro poblado

2. Corrección inicial

Nos preguntamos diferencia entre el uso de paréntesis y guiones en los nombres de municipios y de centros poblados.
Asumimos que paréntesis se usan para añadir nombres anteriores de un municipio/centro poblado y que se usan guiones cuando una de estas ubicaciones se conoce con varios nombres.

Se convirtieron a CSV

Se buscaron algunos patrones que revelaron lo que consideramos 34 errores de ortografía que detallamos en http://bit.ly/2OwFi9M dividos así:
* Departamento del Quindío sin tilde
* Espacio después de paréntesis
* Consistencia plural. Sin espacio antes de paréntesis
* Sin espacio antes de paréntesis
* Punto final sobrante
* Guion sin espacio

Se modificó el CSV.

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2018_corregido (
        coddep VARCHAR(2),
        codmun VARCHAR(5),
        codcen VARCHAR(8),
        departamento VARCHAR(512),
        municipio VARCHAR(512),
        centropoblado VARCHAR(512),
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2018_corregido FROM 'Listado_2018_corregido.csv' DELIMITER ',' CSV HEADER;
```
Que da una cuenta de 8018 registros.

Se hizo la vista:
```sql
CREATE OR REPLACE VIEW divipola_sip AS (SELECT
  SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) AS coddep,
  sip_departamento.nombre AS departamento,
  SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
  SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) AS codmun,
  sip_municipio.nombre AS municipio,
  SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
  SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||
  SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen,
  sip_clase.nombre AS  centropoblado,
  sip_clase.id_tclase AS tipocp,
  sip_clase.id AS sip_idcp
  FROM
  sip_departamento
  JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
  JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
  WHERE
  sip_departamento.id_pais=170
  AND sip_clase.fechadeshabilitacion IS NULL
  ORDER BY 2, 4, 6 );
```

Esta da una cuenta de 9191 registros.

Se compararon 33 departamentos:
```sql
SELECT s.coddep FROM divipola_sip AS s 
  WHERE s.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_oficial_2018_corregido as d);

SELECT d.coddep FROM divipola_oficial_2018_corregido AS d   
  WHERE d.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_sip as s);

SELECT DISTINCT s.coddep,s.departamento,d.departamento FROM divipola_sip AS s 
  JOIN divipola_oficial_2018_corregido as d
  ON s.coddep=d.coddep
  WHERE s.departamento<>d.departamento
;
```
La única diferencia fue en ortografía errada en DIVIPOLA oficial del departamento del Quindío.


Respecto a 1122 municipios:
```sql
SELECT s.codmun FROM divipola_sip AS s
  WHERE s.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_oficial_2018_corregido as d
);

SELECT d.codmun FROM divipola_oficial_2018_corregido AS d
  WHERE d.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_sip as s
);
SELECT DISTINCT s.codmun,s.municipio,d.municipio FROM divipola_sip AS s
  JOIN divipola_oficial_2018_corregido as d
  ON s.codmun=d.codmun
  WHERE s.municipio<>d.municipio
;
```
Las dos primera no revelan códigos diferentes, la última muestra diferencia en 6 municipios:
```
codmun |    municipio    |      municipio
--------+-----------------+----------------------
 73055  | ARMERO GUAYABAL | ARMERO
 97777  | PAPUNAUA        | PAPUNAHUA
 52203  | COLON (GENOVA)  | COLÓN
 13468  | MOMPÓS          | SANTA CRUZ DE MOMPÓX
 19548  | PIENDAMÓ        | PIENDAMÓ - TUNÍA
 54001  | CÚCUTA          | SAN JOSÉ DE CÚCUTA
```

Que aún cuando dan 4 diferencia se dejan así:
```sql
UPDATE sip_municipio SET nombre='ARMERO (ARMERO GUAYABAL)' WHERE id='923';
UPDATE sip_municipio SET nombre='PAPUNAHUA' WHERE id='1250';
UPDATE sip_municipio SET nombre='COLÓN (GENOVA)' WHERE id='336';
UPDATE sip_municipio SET nombre='SANTA CRUZ DE MOMPÓX (MOMPÓS)' WHERE id='787';
UPDATE sip_municipio SET nombre='PIENDAMÓ - TUNÍA' WHERE id='916';
UPDATE sip_municipio SET nombre='SAN JOSÉ DE CÚCUTA (CÚCUTA)' WHERE id='32';
```

Respecto a centros poblados:
- En sip se cuentan 9191
- Divipola cuenta 8018

```sql
SELECT s.codcen, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcen NOT IN (
        SELECT DISTINCT codcen
        FROM divipola_oficial_2018_corregido as d
) ORDER BY 1;
```
Dan 2582 registros comenzando con 05001005 PEDREGAL ALTO y terminando con 99773023 WERIMA. 
Estos dos centros poblados se encuentean en el DIVIPOLA 2012 (disponible en https://geoportal.dane.gov.co/metadatos/historicos/archivos/Listado_2012.xls o de la copia que se hizo del mismo http://bit.ly/2FNDqac ).

Para actualizar información se realiza la consulta:
```sql

SELECT 'UPDATE sip_clase SET observaciones=observaciones || ''  No está en DIVIPOLA 2018.'',' || 
'  fechadeshabilitacion=''2019-03-31'' ' ||
'  WHERE id=''' || sip_idcp || '''; -- ' || s.codcen || ' ' || s.centropoblado 
FROM divipola_sip AS s
  WHERE s.codcen NOT IN (
        SELECT DISTINCT codcen
        FROM divipola_oficial_2018_corregido as d
) ORDER BY 1;

la cual comienza con:
```sql
UPDATE sip_clase SET observaciones=observaciones || '  No está en DIVIPOLA 2018.',  fechadeshabilitacion='2019-03-31'   WHERE id='6480'; -- 05001005 PEDREGAL ALTO
```
y termina con 
```sql
 UPDATE sip_clase SET observaciones=observaciones || '  No está en DIVIPOLA 2018.',  fechadeshabilitacion='2019-03-31'   WHERE id='13167'; -- 99773023 WERIMA
```

Este resultado se envía a un archivo SQL en el sistema de archivo para posteriormente agregarlo a la migración:

Se deshabilitan

SELECT d.codmun FROM divipola_oficial_2018_corregido AS d
  WHERE d.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_sip as s
);
SELECT DISTINCT s.codmun,s.municipio,d.municipio FROM divipola_sip AS s
  JOIN divipola_oficial_2018_corregido as d
  ON s.codmun=d.codmun
  WHERE s.municipio<>d.municipio
;
```
