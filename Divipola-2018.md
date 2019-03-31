Describimos como se realizó la actualización de datos de SIP a los del DIVIPOLA 2018,
mediante la creación de una migración.


# 1. Fuente de datos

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

# 2. Corrección inicial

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

# 3. Importación y preparando para comparar

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2018_corregido (
        coddep VARCHAR(2),
        codmun VARCHAR(5),
        codcen VARCHAR(8),
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        centropoblado VARCHAR(512) COLLATE es_co_utf_8,
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2018_corregido FROM 'Listado_2018_corregido.csv' DELIMITER ',' CSV HEADER;
```
Que da una cuenta de 8016 registros.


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


# 4. Comparación de departamentos con los de sip

En ambos se contaron 33 departamentos:
```sql
SELECT COUNT(DISTINCT coddep) FROM divipola_oficial_2018_corregido ;
SELECT COUNT(DISTINCT coddep) FROM divipola_sip;
```

Se constató que los códigos son iguales:
```sql
SELECT s.coddep FROM divipola_sip AS s 
  WHERE s.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_oficial_2018_corregido as d);

SELECT d.coddep FROM divipola_oficial_2018_corregido AS d   
  WHERE d.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_sip as s);
```

Se compararon nombres (pasando a mayúsculas):
```sql
SELECT DISTINCT s.coddep,s.departamento,d.departamento FROM divipola_sip AS s 
  JOIN divipola_oficial_2018_corregido as d
  ON s.coddep=d.coddep
  WHERE s.departamento<>UPPER(d.departamento)
;
```
La única diferencia con el DIVIPOLA oficial era falta de tilde en este en el departamento  Quindío.

# 5. Comparación de municipios con los de sip

En ambos se cuentan 1122 municipios:
```sql
SELECT COUNT(DISTINCT codmun) FROM divipola_oficial_2018_corregido ;
SELECT COUNT(DISTINCT codmun) FROM divipola_sip;
```

Se constata que no hay diferencia entre los códigos de municipios:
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
```

Se encuentran diferencia en el nombre de 6 municipios:
```sql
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

Se prepara corrección en sip (que dejará 4 diferencias en todo caso pero preferimos mantenerlas para ubicar a investigadores) y se añade al migración.
```sql
UPDATE sip_municipio SET nombre='ARMERO (ARMERO GUAYABAL)' WHERE id='923';
UPDATE sip_municipio SET nombre='PAPUNAHUA' WHERE id='1250';
UPDATE sip_municipio SET nombre='COLÓN (GENOVA)' WHERE id='336';
UPDATE sip_municipio SET nombre='SANTA CRUZ DE MOMPÓX (MOMPÓS)' WHERE id='787';
UPDATE sip_municipio SET nombre='PIENDAMÓ - TUNÍA' WHERE id='916';
UPDATE sip_municipio SET nombre='SAN JOSÉ DE CÚCUTA (CÚCUTA)' WHERE id='32';
```

# 6. Comparación de centros poblados con los de sip


- En sip se cuentan 9191
```sql
SELECT COUNT(DISTINCT codcen) FROM divipola_sip;
```

- Divipola cuenta 8016
```sql
SELECT COUNT(DISTINCT codcen) FROM divipola_oficial_2018_corregido ;
```

## 6.1 Centros poblados que se sacaron de DIVIPOLA 2018 respecto a los que tenía sip

Ubicamos los que están en sip pero no en DIVIPOLA 2018:
```sql
SELECT s.codcen, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcen NOT IN (
        SELECT DISTINCT codcen
        FROM divipola_oficial_2018_corregido as d
) ORDER BY 1;
```
Dan 2584 registros comenzando con 05001005 PEDREGAL ALTO y terminando con 99773023 WERIMA. 
Estos dos centros poblados se encuentean en el DIVIPOLA 2012 (disponible en https://geoportal.dane.gov.co/metadatos/historicos/archivos/Listado_2012.xls o en la copia que se hizo del mismo http://bit.ly/2FNDqac ).

Para actualizar información se realiza la consulta:
```sql
SELECT 'UPDATE sip_clase SET observaciones=observaciones || ''  No está en DIVIPOLA 2018.'',' || 
'  fechadeshabilitacion=''2019-03-31'' ' ||
'  WHERE id=''' || sip_idcp || '''; -- ' || s.codcen || ' ' || s.centropoblado 
FROM divipola_sip AS s
  WHERE s.codcen NOT IN (
        SELECT DISTINCT codcen
        FROM divipola_oficial_2018_corregido as d
) ORDER BY s.codcen;
```

la cual comienza con:
```sql
UPDATE sip_clase SET observaciones=observaciones || '  No está en DIVIPOLA 2018.',  fechadeshabilitacion='2019-03-31'   WHERE id='6480'; -- 05001005 PEDREGAL ALTO
```
y termina con 
```sql
 UPDATE sip_clase SET observaciones=observaciones || '  No está en DIVIPOLA 2018.',  fechadeshabilitacion='2019-03-31'   WHERE id='13167'; -- 99773023 WERIMA
```

Con \copy este resultado se envía a un archivo en el sistema de archivo para posteriormente agregarlo a la migración.

## 6.2 Centros poblados que se agregaron respecto a los conocidos por sip

Son 1409 nuevos o que se volvieron a habilitar
```sql
SELECT d.codcen, d.centropoblado FROM divipola_oficial_2018_corregido AS d
  WHERE d.codcen NOT IN (
        SELECT DISTINCT codcen
        FROM divipola_sip as s
) ORDER BY codcen;
```

De estos identificamos 200 códigos que estaban deshabilitados en sip y volvieron a habilitarse en DIVIPOLA 2018:
```sql
SELECT d.codcen, d.centropoblado, cd.centropoblado FROM divipola_oficial_2018_corregido AS d
  JOIN (
    SELECT DISTINCT SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
      SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||  
      SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen,
      sip_clase.nombre AS centropoblado
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcen=cd.codcen ORDER BY d.codcen;
```

De esos 200 tenían el mismo nombre 131:
```sql
SELECT d.codcen, d.centropoblado, cd.centropoblado FROM divipola_oficial_2018_corregido AS d
  JOIN (
    SELECT DISTINCT SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
      SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||  
      SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen,
      sip_clase.nombre AS centropoblado
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcen=cd.codcen 
  WHERE d.centropoblado=cd.centropoblado
  ORDER BY d.codcen;
```
comenzando por
```
 05030004 | LA FERREIRA          | LA FERREIRA
```
y terminando en
```
99001006 | GUARIPA              | GUARIPA
```
que se preparan para habilitar con:
```sql
SELECT 'UPDATE sip_clase SET fechadeshabilitacion=NULL,' || 
  ' observaciones=observaciones || ''  Rehabilitado por DIVIPOLA 2018 el 2019-03-31.''' ||
  ' WHERE id=''' || cd.sip_idcp || '''; -- ' || d.codcen || ' ' || d.centropoblado 
FROM divipola_oficial_2018_corregido AS d
  JOIN (
    SELECT DISTINCT SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
      SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||  
      SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen,
      sip_clase.nombre AS centropoblado,
      sip_clase.id AS sip_idcp
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcen=cd.codcen 
  WHERE d.centropoblado=cd.centropoblado
  ORDER BY d.codcen;
```

Los otros 69 se habilitan y se les actualiza nombre después de verificar:

```sql
SELECT 'UPDATE sip_clase SET fechadeshabilitacion=NULL, nombre=''' || d.centropoblado || ''', ' || 
  ' observaciones=observaciones || ''  Rehabilitado por DIVIPOLA 2018 el 2019-03-31, nombre anterior: ' ||
  cd.centropoblado || '.''' ||
  ' WHERE id=''' || cd.sip_idcp || '''; -- ' || d.codcen 
FROM divipola_oficial_2018_corregido AS d
  JOIN (
    SELECT DISTINCT SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
      SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||  
      SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen,
      sip_clase.nombre AS centropoblado,
      sip_clase.id AS sip_idcp
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcen=cd.codcen 
  WHERE d.centropoblado<>cd.centropoblado
  ORDER BY d.codcen;
```

Finalmente los 1209 restantes deben insertarse:
```sql
SELECT 'INSERT INTO sip_clase (id, id_municipio, id_clalocal, ' || 
  'nombre, id_tclase, observaciones, ' || 
  'fechacreacion, created_at, updated_at) ' ||
  'VALUES (' || 14000+row_number() over (order by d.codcen) || ', ' || m.id::TEXT || ', ''' || d.codcen || ''', ''' ||
  d.centropoblado  || ''', ''' || UPPER(d.tipocp) || ''', ' ||  '''Aparece en DIVIPOLA 2018.'', ' ||
  '''2019-03-31'', ''2019-03-31'', ''2019-03-31'');' 
  FROM divipola_oficial_2018_corregido AS d 
  JOIN sip_departamento AS dep ON
    d.coddep::numeric = dep.id_deplocal
    AND id_pais = 170
  JOIN sip_municipio AS m ON
    dep.id = m.id_departamento AND (d.coddep ||
      SUBSTRING(TO_CHAR(m.id_munlocal,'000') FROM 2)) = d.codmun  
  WHERE d.codcen NOT IN (SELECT codcen FROM divipola_sip  UNION
  SELECT DISTINCT SUBSTRING(TO_CHAR(sip_departamento.id_deplocal,'00') FROM 2) ||
      SUBSTRING(TO_CHAR(sip_municipio.id_munlocal,'000') FROM 2) ||  
      SUBSTRING(TO_CHAR(sip_clase.id_clalocal,'000') FROM 2) AS codcen
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  )
  ORDER BY d.codcen;
```

## 6.3 Diferencias en centro poblados con códigos comunes

Se encuentran 370 diferencias que se revisaron y en general se actulizan.  Las excepciones siguientes se dejan teniendo en cuenta:
- Si hay error ortográfico evidente
- Si el nombre cambia de manera sustancial, pusimos le nombre antiguo entre paréntesis:

05042002 | LAURELES                                                                                        | LAURELES (GUASABRA)
05129001 | EL CANO                                                                                         | EL CAÑO
05376005 | SAN NICOLÁS                                                                                     | SAN NICOLÁS (VUELTECITAS)
05615017 | LA MOSCA                                                                                        | LA MOSCA (LA PLAYA)
05837009 | BOCAS DEL RIO ATRATO                                                                            | BOCAS DEL RíO ATRATO
05893000 | YONDÓ                                                                                           | YONDÓ (CASABE)
13468000 | SANTA CRUZ DE MOMPÓX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO                        | SANTA CRUZ DE MOMPÓX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO (MOMPÓS)
 91001026 | COMUNIDAD IMDIGENA PUERTO TRIUNFO
05040002 | LIBERIA                                                                                         | LIBERIA (CHARCON)
05120010 | PIAMONTE                                                                                        | PIAMONTE (SAN RAFAEL)
05234004 | SAN JOSÉ DE URAMA                                                                               | SAN JOSÉ DE URAMA (URAMAGRANDE)
05376005 | SAN NICOLÁS                                                                                     | SAN NICOLÁS (VUELTECITAS)
05483001 | PUERTO VENUS                                                                                    | PUERTO VENUS (SAMANÁ)
15232000 | SAN PEDRO DE IGUAQUE                                                                            | SAN PEDRO DE IGUAQUE (CHÍQUIZA)
15232001 | CHÍQUIZA                                                                                        | CHÍQUIZA (SAN PEDRO DE IGUAQUE)
 17013010 | EDEN                                                                                            | EDÉN
19256029 | FONDAS                                                                                          | FONDAS (VILLA AL MAR)
 20570003 | NUEVO COLON                                                                                     | NUEVO COLÓN (PALMARITO)
 25126004 | RIO GRANDE                                                                                      | RÍO GRANDE (BARRO BLANCO)
 25126006 | LOS SERENEOS                                                                                    | LOS SERENEOS (CHUNTAME)
25817008 | ANTONIA SANTOS                                                                                  | ANTONIA SATNOS (LA ESTACIÓN)
27025031 | PUERTO MARTÍNEZ                                                                                 | PUERTO MARTÍNEZ (BAGRERA)
41551005 | REGUEROS                                                                                        | REGUEROS (PRADOS DEL NORTE)            