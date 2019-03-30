Titulo: Codificación de la División Político Administrativa de Colombia - DIVIPOLA. Diciembre 2018

Se descargó de:  https://geoportal.dane.gov.co/consultadivipola.html

Copia en: http://bit.ly/2Oz2Ta2

La pestaña Centros Poblados tiene 8018 centros poblados.  Se convierteron a CSV.
Se buscaron algunos patrones que revelaron lo que consideramos 33 errores de ortografía que detallamos en http://bit.ly/2OwFi9M dividos así:
* Espacio después de paréntesis
* Consistencia plural. Sin espacio antes de paréntesis
* Sin espacio antes de paréntesis
* Punto final sobrante
* Guion sin espacio

Se modificaron en el CSV.

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2018_corregido (
        coddep VARCHAR(2),
        departamento VARCHAR(512),
        codmun VARCHAR(5),
        municipio VARCHAR(512),
        codcen VARCHAR(8),
        centropoblado VARCHAR(512),
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2018_corregido FROM 'divipola_oficial_2018.csv' DELIMITER ',' CSV HEADER;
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

Se compararon departamentos:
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



