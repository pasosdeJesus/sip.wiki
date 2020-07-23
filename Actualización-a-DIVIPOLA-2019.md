Describimos a nivel técnico como se realizó la actualización de datos de SIP a los del DIVIPOLA 2019,
mediante la creación de una migración ().

Puede consultar un resumen ejecutivo menos técnico en 

# 1. Fuente de datos

Se descargó de http://geoportal.dane.gov.co/servicios/descarga-y-metadatos/descarga-historicos-de-codificacion-divipola/

Se hizo copia de lo descargado en:  https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/Listado_2019.xlsx

Se trata de 33 departamentos, 1121 municipios y 7977 centros poblados (39 menos que en el DIVIPOLA 2018).  

Los centros poblados se organizan en columnas:
- Código del departamento (2 dígitos puede empezar con 0)
- Nombre del Departamento (mayúsculas)
- Código del municipio (5 dígitos empezando con los 2 del código del departamento)
- Nombre del municipio (mayúsculas)
- Código del centro poblado (8 dígitos comenzando con los 5 del código del municipio)
- Nombre del centro poblado (mayúsculas)
- Sigla del tipo de centro poblado (CM, CM*, CP y CP* --CM* y CP* solo usada en 5 centros poblados de Barrancominas / Guianía que entraron en rigor desde el 1.Dic.2019 como explica el documento)

Notamos el cambio en el tipo de centro poblado pues en 2018 se usaban C, CAS, CP, IPD, y en la nota al pie de este dice CM (Cabecera Municipal), CP (Centro Poblado), ANM (Área no municipalizada) --aunque no hay dato con tipo ANM.

# 2. Preparación de datos

Aún no tenemos respuesta del DANE sobre la diferencia entre el uso de paréntesis y guiones en los nombres de municipios y de centros poblados (ver <https://twitter.com/pasosdeJesus/status/1112935093671268353> y derecho de petición de 2019 <https://github.com/pasosdeJesus/sip/blob/datos/geografia/derecho_de_peticion_correcciones_veredas_2017.pdf>).
Asumimos que paréntesis se usan para añadir nombres anteriores de un municipio/centro poblado y que se usan guiones cuando una de estas ubicaciones se conoce con varios nombres.

De la hoja de centros poblados, las filas de centros poblados se convirtieron a CSV, se eliminaron filas sin datos y se renombraron las columnas a: `departamento_codigo`, `departamento_nombre`, `municipio_codigo`, `municipio_nombre`, `centro_poblado_codigo`, `centro_poblado_nombre`	y `tipo`.  Se eliminó la columna con * que marcaba sólo los centros poblados de Barracominas/Guanía y se cambio el CP* por CP y el CM* por CM de ese municipio.  Notamos que la conversión (con LibreOffice 6.3) dejó como enteros (sin los ceros iniciales) las columnas con código.


# 2.1. Búsqueda de errores comunes 

Buscamos errores análogos a los que reportamos el año anterior (ver http://bit.ly/2OwFi9M), pero evidenciamos que ya fueron corregidos: 
* Espacios faltantes o sobrantes antes y después de paréntesis. Sin problema.
* Espacios faltantes o sobrantes antes y después de guion. Sin problema.
* Consistencia plural. `[^A-Z]EL [ A-Z]*S[^A-Z]`, `[^A-Z]LA [^,]*S[^A-Z]`, `[^A-Z]LAS [^,]*[^S],` `[^A-Z]LOS [^,]*[^S],`. 
* Punto final sobrante. Sin problema

Sólo resultó extraño uno que también está así en el el DIVIPOLA 2018 y que no habíamos reportado el año pasado:
*  `76109102, EL LIMONES`  en BUENAVENTURA / VALLE DEL CAUCA.
Por el momento lo cambiamos a `LOS LIMONES`

El CSV resultante se ha dejado en https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/DIVIPOLA_2019_cp_corregido.csv


# 3. Importación a base de datos de sip sobre PostgreSQL

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2019_corregido (
        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        codmun integer,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        codcp integer,
        centropoblado VARCHAR(512) COLLATE es_co_utf_8,
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2019_corregido FROM '/tmp/DIVIPOLA_2019_cp_corregido.csv' DELIMITER ',' CSV HEADER;
```
Que da una cuenta de 7978 registros.


Se hizo la vista:
```sql
CREATE OR REPLACE VIEW divipola_sip AS (SELECT
  sip_departamento.id_deplocal AS coddep,
  sip_departamento.nombre AS departamento,
  sip_departamento.id_deplocal*1000+sip_municipio.id_munlocal AS codmun,
  sip_municipio.nombre AS municipio,
  sip_departamento.id_deplocal*1000000 +
  sip_municipio.id_munlocal*1000+sip_clase.id_clalocal AS codcp,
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

Esta daba una cuenta de 8016 registros correspondientes a los vigentes en 2018.


# 4. Comparación de departamentos con los de sip

En ambos se contaron 33 departamentos:
```sql
SELECT COUNT(DISTINCT coddep) FROM divipola_oficial_2019_corregido ;
SELECT COUNT(DISTINCT coddep) FROM divipola_sip;
```

Se constató que los códigos eran iguales:
```sql
SELECT s.coddep FROM divipola_sip AS s 
  WHERE s.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_oficial_2019_corregido as d);

SELECT d.coddep FROM divipola_oficial_2019_corregido AS d   
  WHERE d.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_sip as s);
```

Se compararon nombres:
```sql
SELECT DISTINCT s.coddep,s.departamento,d.departamento FROM divipola_sip AS s 
  JOIN divipola_oficial_2019_corregido as d
  ON s.coddep=d.coddep
  WHERE s.departamento<>d.departamento
;
```
En sip faltaba tilde en QUINDÍO y faltaba coma en BOGOTÁ, D.C.

# 5. Comparación de municipios con los de sip

Se introduce esta función que facilita actualizar observaciones:
```
CREATE OR REPLACE FUNCTION completa_obs(obs VARCHAR,
        nuevaobs VARCHAR) RETURNS VARCHAR AS $$
      BEGIN
        RETURN CASE WHEN obs IS NULL THEN nuevaobs
          WHEN obs='' THEN nuevaobs
          WHEN RIGHT(obs, 1)='.' THEN obs || ' ' || nuevaobs
          ELSE obs || '. ' || nuevaobs
        END;
      END; $$
      LANGUAGE PLPGSQL;
```

Se contaron municipios:
```sql
SELECT COUNT(DISTINCT codmun) FROM divipola_oficial_2019_corregido ;
SELECT COUNT(DISTINCT codmun) FROM divipola_sip;
```
En sip había 1122 de 2018 y DIVIPOLA 2019 uno menos 1121:

Se compararon códigos:
```sql
SELECT DISTINCT s.codmun FROM divipola_sip AS s
  WHERE s.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_oficial_2019_corregido as d
);

SELECT DISTINCT d.codmun FROM divipola_oficial_2019_corregido AS d
  WHERE d.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_sip as s
);
```
Con lo que se encontró que el municipio de más en el DIVIPOLA 2018 era el 94663 MAPIRIPANA, con 2 centros poblados: 

Se buscaron diferencias en nombres
```sql
SELECT DISTINCT s.codmun,s.municipio,d.municipio FROM divipola_sip AS s
  JOIN divipola_oficial_2019_corregido as d
  ON s.codmun=d.codmun
  WHERE s.municipio<>d.municipio
;
```
Se encontraron diferencias en 10, se propuso nombre nuevo en sip teniendo en cuenta:
* Privilegiar nombre nuevo de DIVIPOLA 2019 pero dejar nombre anterior de DIVIPOLA 2018 entre paréntesis para guiar usuarios
* Nombres con esa convención del año anterior se dejan ahora sólo con nuevo nombre
* Si hay un nombre en DIVIPOLA 2019 que parece erroneo, emplear el que tenemos como correto y consultar al DANE


|codmun |    sip 2019     |      divipola 2019  | sip 2020 |
|-------|-----------------|---------------------|------|
|  13468 | SANTA CRUZ DE MOMPÓX (MOMPÓS) | SANTA CRUZ DE MOMPÓX | SANTA CRUZ DE MOMPÓX |
|  13655 | SAN JACINTO public.DEL CAUCA  | SAN JACINTO DEL CAUCA | SAN JACINTO DEL CAUCA |
|  19318 | GUAPÍ                         | GUAPI            | GUAPI            | 
|  19760 | SOTARA                        | SOTARÁ - PAISPAMBA |  SOTARÁ - PAISPAMBA |  
|  52036 | ANCUYÁ                        | ANCUYA              | ANCUYA              | 
|  52224 | CUASPÚD                       | CUASPUD CARLOSAMA    | CUASPUD CARLOSAMA    |
|  68235 | EL CARMEN DE CHUCURÍ          | EL CARMEN DE CHUCURI  | EL CARMEN DE CHUCURÍ          | 
|  70823 | TOLÚ VIEJO                    | SAN JOSÉ DE TOLUVIEJO | SAN JOSÉ DE TOLUVIEJO (TOLÚ VIEJO) |                                                                                               
|  73055 | ARMERO (ARMERO GUAYABAL)      | ARMERO         | ARMERO         |                                                                                              
|  94343 | BARRANCO MINAS                | BARRANCOMINAS* | BARRANCOMINAS |


# 6. Comparación de centros poblados con los de sip

- En sip se cuentan 8014
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_sip;
```

- Divipola cuenta 7978
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_oficial_2019_corregido ;
```

## 6.1 Centros poblados que se sacaron de DIVIPOLA 2019 respecto a los que tenía sip

Ubicamos los que están en sip pero no en DIVIPOLA 2019:
```sql
SELECT s.codcp, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_oficial_2019_corregido as d
) ORDER BY 1;
```
Dan 62 registros comenzando con  5129014 LA CORRALITA y terminando con  76130044 ZAINERA .
Estos dos centros poblados se encuentean en el DIVIPOLA 2018.

Para actualizar información se realiza la consulta:
```sql
SELECT 'UPDATE sip_clase SET observaciones=completa_obs(observaciones, ''No está en DIVIPOLA 2019.''),' || 
'  fechadeshabilitacion=''2020-07-23'' ' ||
'  WHERE id=''' || sip_idcp || '''; -- ' || s.codcp || ' ' || s.centropoblado 
FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_oficial_2019_corregido as d
) ORDER BY s.codcp;
```

la cual comienza con:
```sql
UPDATE sip_clase SET observaciones=completa_obs(observaciones, 'No está en DIVIPOLA 2019.'),  fechadeshabilitacion='2020-07-23'   WHERE id='14023'; -- 5129014 LA CORRALITA
```
y termina con 
```sql
UPDATE sip_clase SET observaciones=completa_obs(observaciones, 'No está en DIVIPOLA 2019.'),  fechadeshabilitacion='2020-07-23'   WHERE id='11879'; -- 76130044 ZAINERA
```

Con \copy este resultado se envía a un archivo en el sistema de archivo para posteriormente agregarlo a la migración.

```
\COPY (SELECT ...) TO '/tmp/deshabilita.sql';
``` 

## 6.2 Centros poblados que se agregaron respecto a los conocidos por sip

Examinando los nuevos de DIVIPOLA 2019:
```sql
SELECT d.codcp, d.centropoblado FROM divipola_oficial_2019_corregido AS d
  WHERE d.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_sip as s
) ORDER BY codcp;
```
Encontramos 26 y notamos cambios en código de unos centros poblados de DIVIPOLA 2018 (incluimos los 2 detectados con el cambio de BARRANCOMINAS):
| Código anterior | Código Nuevo | Nombre del centro poblado |
|---|---|---|
| 5129014 | 5129005 | LA CORRALITA |
| 5490017 | 5490018 | VALE PAVA |
| 94663000 | 94343001 | MAPIRIPANA |
| 94663001 |  94343005 | PUERTO ZANCUDO |


De estos identificamos 18 códigos que estaban deshabilitados en sip y volvieron a habilitarse en DIVIPOLA 2019:
```sql
SELECT d.codcp, d.centropoblado, cd.centropoblado FROM divipola_oficial_2019_corregido AS d
  JOIN (
    SELECT DISTINCT sip_departamento.id_deplocal*1000000+
      sip_municipio.id_munlocal*1000+  
      sip_clase.id_clalocal AS codcp,
      sip_clase.nombre AS centropoblado
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcp=cd.codcp ORDER BY d.codcp;
```

De esos 18 tenían exactamente el mismo nombre 11:
```sql
SELECT d.codcp, d.centropoblado, cd.centropoblado FROM divipola_oficial_2019_corregido AS d
  JOIN (
    SELECT DISTINCT sip_departamento.id_deplocal*1000000+
      sip_municipio.id_munlocal*1000+  
      sip_clase.id_clalocal AS codcp,
      sip_clase.nombre AS centropoblado
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcp=cd.codcp 
  WHERE d.centropoblado=cd.centropoblado
  ORDER BY d.codcp;
```
que son:

|  codcp   |     nombre     |
|----------|----------------|
|  5284001 | CARAUTA               |               
| 15693002 | EL IMPERIO            | 
| 15757000 | SOCHA                 | 
| 23660024 | LOS BARRILES          | 
| 25183001 | EL SISGA              | 
| 47745001 | BUENAVISTA            | 
| 47745002 | NUEVA VENECIA         | 
| 52001058 | EL ROSARIO            | 
| 52001087 | LA CALDERA            | 
| 76109044 | CABECERA RÍO SAN JUAN |
| 76890003 | JIGUALES              |

que se preparan para habilitar con:
```sql
SELECT 'UPDATE sip_clase SET fechadeshabilitacion=NULL,' || 
  ' observaciones=completa_obs(observaciones, ''Rehabilitado por DIVIPOLA 2019 el 2020-07-23.'')' ||
  ' WHERE id=''' || cd.sip_idcp || '''; -- ' || d.codcp || ' ' || d.centropoblado 
FROM divipola_oficial_2019_corregido AS d
  JOIN (
    SELECT DISTINCT sip_departamento.id_deplocal*1000000+
      sip_municipio.id_munlocal*1000+  
      sip_clase.id_clalocal  AS codcp,
      sip_clase.nombre AS centropoblado,
      sip_clase.id AS sip_idcp
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcp=cd.codcp 
  WHERE d.centropoblado=cd.centropoblado
  ORDER BY d.codcp;
```

Los otros 7 se habilitan y se les actualiza nombre después de verificar:

```sql
SELECT 'UPDATE sip_clase SET fechadeshabilitacion=NULL, nombre=''' || d.centropoblado || ''', ' || 
  ' observaciones=completa_obs(observaciones, ''Rehabilitado por DIVIPOLA 2019 el 2020-07-23, nombre anterior: ' ||
  cd.centropoblado || '.'')' ||
  ' WHERE id=''' || cd.sip_idcp || '''; -- ' || d.codcp
FROM divipola_oficial_2019_corregido AS d
  JOIN (
    SELECT DISTINCT sip_departamento.id_deplocal*1000000+
      sip_municipio.id_munlocal*1000+  
      sip_clase.id_clalocal AS codcp,
      sip_clase.nombre AS centropoblado,
      sip_clase.id AS sip_idcp
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  ) AS cd ON d.codcp=cd.codcp
  WHERE d.centropoblado<>cd.centropoblado
  ORDER BY d.codcp;
```

Finalmente los 1209 restantes deben insertarse:
```sql
SELECT 'INSERT INTO sip_clase (id, id_municipio, id_clalocal, ' || 
  'nombre, id_tclase, observaciones, ' || 
  'fechacreacion, created_at, updated_at) ' ||
  'VALUES (' || 14000+row_number() over (order by d.codcp) || ', ' || m.id::TEXT || ', ''' || d.codcp || ''', ''' ||
  d.centropoblado  || ''', ''' || UPPER(d.tipocp) || ''', ' ||  '''Aparece en DIVIPOLA 2019.'', ' ||
  '''2019-03-31'', ''2019-03-31'', ''2019-03-31'');' 
  FROM divipola_oficial_2019_corregido AS d 
  JOIN sip_departamento AS dep ON
    d.coddep = dep.id_deplocal
    AND id_pais = 170
  JOIN sip_municipio AS m ON
    dep.id = m.id_departamento AND (d.coddep+1000+m.id_munlocal) = d.codmun  
  WHERE d.codcp NOT IN (SELECT codcp FROM divipola_sip  UNION
  SELECT DISTINCT sip_departamento.id_deplocal*1000000+
      sip_municipio.id_munlocal*1000+  
      sip_clase.id_clalocal AS codcp
    FROM sip_departamento
      JOIN sip_municipio ON sip_municipio.id_departamento=sip_departamento.id
      JOIN sip_clase ON sip_clase.id_municipio=sip_municipio.id
    WHERE
      sip_departamento.id_pais=170
      AND sip_clase.fechadeshabilitacion IS NOT NULL
  )
  ORDER BY d.codcp;
```

## 6.3 Diferencias en centro poblados con códigos comunes

Se encuentran 370 diferencias que se revisaron y en general se actualizan.  

```sql
SELECT s.sip_idcp, s.codcp, s.centropoblado, d.centropoblado FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.centropoblado != d.centropoblado
  ORDER BY s.codcp
;
```


Las excepciones siguientes se dejan teniendo en cuenta:
- Si hay error ortográfico evidente
- Si el nombre cambia de manera sustancial, pusimos le nombre antiguo entre paréntesis:

|Código  	|Nombre DIVIPOLA	|Nuevo nombre SIP|
|---------------|-----------------------|----------------|
|05042002	|LAURELES	|LAURELES (GUASABRA)|
|05129001	|EL CANO	|EL CAÑO|
|05376005	|SAN NICOLÁS	|SAN NICOLÁS (VUELTECITAS)|
|05615017	|LA MOSCA	|LA MOSCA (LA PLAYA)|
|05837009	|BOCAS DEL RIO ATRATO	|BOCAS DEL RíO ATRATO|
|05893000	|YONDÓ	|YONDÓ (CASABE)|
|13468000	|SANTA CRUZ DE MOMPÓX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO	|SANTA CRUZ DE MOMPÓX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO (MOMPÓS)|
|91001026	|COMUNIDAD IMDIGENA PUERTO TRIUNFO|
|05040002	|LIBERIA	|LIBERIA (CHARCON)|
|05120010	|PIAMONTE	|PIAMONTE (SAN RAFAEL)|
|05234004	|SAN JOSÉ DE URAMA	|SAN JOSÉ DE URAMA (URAMAGRANDE)|
|05376005	|SAN NICOLÁS	|SAN NICOLÁS (VUELTECITAS)|
|05483001	|PUERTO VENUS	|PUERTO VENUS (SAMANÁ)|
|15232000	|SAN PEDRO DE IGUAQUE	|SAN PEDRO DE IGUAQUE (CHÍQUIZA)|
|15232001	|CHÍQUIZA	|CHÍQUIZA (SAN PEDRO DE IGUAQUE)|
|17013010	|EDEN	|EDÉN|
|19256029	|FONDAS	|FONDAS (VILLA AL MAR)|
|20570003	|NUEVO COLON	|NUEVO COLÓN (PALMARITO)|
|25126004	|RIO GRANDE	|RÍO GRANDE (BARRO BLANCO)|
|25126006	|LOS SERENEOS	|LOS SERENEOS (CHUNTAME)|
|25817008	|ANTONIA SANTOS	|ANTONIA SATNOS (LA ESTACIÓN)|
|27025031	|PUERTO MARTÍNEZ	|PUERTO MARTÍNEZ (BAGRERA)|
|41551005	|REGUEROS	|REGUEROS (PRADOS DEL NORTE)|
|47555021	|CINCO Y SEIS	|CINCO y SEIS (EL BAJO)|
|50150002	|PUEBLO VIEJO	|PUEBLO VIEJO (ARENALES)|
|52240003	|CANO ALTO	|CAÑO ALTO|
|52250003	|SAN PEDRO	|SAN PEDRO (BOLÍVAR)|
|54223004	|TIERRA GRATA	|TIERRA GRATA (ROMÁN)|
|54250001	|BELLA VISTA	|BELLA VISTA (NUEVA GRANADA)|
|54670004	|VISTA HERMOSA	|VISTA HERMOSA (EL ESPEJO)|
|70678006	|LOS ÁNGELES	|LOS ÁNGELES (CORRAL VIEJO)|
|76275024	|EL INGENIO	|EL INGENIO (TARRAGONA PARTE ALTA)|
|76823008	|LA QUIEBRA	|LA QUIEBRA (VENTAQUEMADA)|
|91001001	|COMUNIDAD INDIGENA SANTA SOFIA	|COMUNIDAD INDÍGENA SANTA SOFIA|
|91001002	|COMUNIDAD INDIGENA NAZARETH	|COMUNIDAD INDÍGENA NAZARETH|
|91001005	|COMUNIDAD INDIGENA TIKUNA DE ARARA	|COMUNIDAD INDÍGENA TIKUNA DE ARARA|
|91001007	|COMUNIDAD INDIGENA SAN MARTÍN DE AMACAYACÚ	|COMUNIDAD INDÍGENA SAN MARTÍN DE AMACAYACÚ|
|91001009	|COMUNIDAD INDIGENA ZARAGOZA	|COMUNIDAD INDÍGENA ZARAGOZA|
|91001011	|COMUNIDAD INDIGENA EL PROGRESO	|COMUNIDAD INDíGENA EL PROGRESO|
|91001012	|COMUNIDAD INDIGENA EL VERGEL	|COMUNIDAD INDÍGENA EL VERGEL|
|91001013	|COMUNIDAD INDIGENA PATIO DE CIENCIA DULCE KM 11	|COMUNIDAD INDIGENA PATIO DE CIENCIA DULCE KM 11|
|91001015	|COMUNIDAD INDIGENA LA LIBERTAD	|COMUNIDAD INDÍGENA LA LIBERTAD|
|91001016	|COMUNIDAD INDIGENA LA MILAGROSA	|COMUNIDAD INDÍGENA LA MILAGROSA|
|91001017	|COMUNIDAD INDIGENA SECTOR LA PLAYA	|COMUNIDAD INDÍGENA SECTOR LA PLAYA|
|91001018	|COMUNIDAD INDIGENA MALOKA YAGUAS	|COMUNIDAD INDÍGENA MALOKA YAGUAS|
|91001019	|COMUNIDAD INDIGENA LOMA LINDA	|COMUNIDAD INDÍGENA LOMA LINDA|
|91001020	|COMUNIDAD INDIGENA MACEDONIA	|COMUNIDAD INDÍGENA MACEDONIA|
|91001021	|COMUNIDAD INDIGENA MOCAGUA	|COMUNIDAD INDÍGENA MOCAGUA|
|91001022	|COMUNIDAD INDIGENA JUSSY MONILLA AMENA	|COMUNIDAD INDÍGENA JUSSY MONILLA AMENA|
|91001023	|ASENTAMIENTO HUMANO TAKANA KM 11	|ASENTAMIENTO HUMANO TAKANA KM 11 (MULTIÉTNICA)|
|91001024	|COMUNIDAD INDIGENA NUEVO JARDIN	|COMUNIDAD INDÍGENA NUEVO JARDIN 91001025	|COMUNIDAD INDIGENA PALMERAS	|COMUNIDAD INDÍGENA PALMERAS|
|91001026	|COMUNIDAD IMDIGENA PUERTO TRIUNFO	|COMUNIDAD INDÍGENA PUERTO TRIUNFO|
|91001027	|COMUNIDAD INDIGENA ISLA DE RONDA	|COMUNIDAD INDÍGENA ISLA DE RONDA|
|91001028	|COMUNIDAD INDIGENA SAN ANTONIO DE LOS LAGOS	|COMUNIDAD INDÍGENA SAN ANTONIO DE LOS LAGOS|
|94001009	|RESGUARDO CACAHUAL RIO ATABAPO	|RESGUARDO CACAHUAL RIO ATABAPO (CHAQUITA)|
|94885000	|GALILEA	|GALILEA (LA GUADALUPE)|
|97777000	|PUERTO SOLANO (PAPUNAHUA)	|PUERTO SOLANO (PAPUNAHUA; MORICHAL)|

```sql
SELECT 'UPDATE sip_clase SET nombre=''' || d.centropoblado || ''', observaciones=''Nombre cambiado por DIVIPOLA 2019. Antes era ' || s.centropoblado || '.'' WHERE id=''' || s.sip_idcp || '''; -- ' ||  s.codcp FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  JOIN sip_clase AS sc ON sc.id=s.sip_idcp WHERE s.centropoblado != d.centropoblado
  AND observaciones is null ORDER BY s.codcp
;
```

## 6.4 Cambio en tipo de centro poblado

Se encuentran 1092 diferencias:
```sql
SELECT s.sip_idcp, s.codcp, s.tipocp, d.tipocp FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.tipocp != UPPER(d.tipocp)
  ORDER BY s.codcp
;
```

Que se actualizan en sip:
```sql
SELECT 'UPDATE sip_clase SET id_tclase=''' || UPPER(d.tipocp) || ''', ' ||
  'observaciones=''Tipo de centro cambiado por DIVIPOLA 2019. Antes era ' || s.tipocp || '.'' ' ||
  ' WHERE id=''' || s.sip_idcp || '''; -- ' || s.codcp || ' ' || s.centropoblado
  FROM   divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.tipocp != UPPER(d.tipocp)
  ORDER BY s.codcp
;
```

# 7. Retroalimentación al DANE

Se hizo por twitter en:
* https://twitter.com/pasosdeJesus/status/1112934788183310336
* https://twitter.com/pasosdeJesus/status/1112935093671268353 

No hubo respuesta por Twitter pero el 18.Nov.2019 en un muestreo al DIVIPOLA más recientes se encontraron correjidos todos los errores reportados.
