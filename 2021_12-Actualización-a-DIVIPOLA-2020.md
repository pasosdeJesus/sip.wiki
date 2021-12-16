Describimos a nivel técnico como se realizó la actualización del DIVIPOLA 2019 al DIVIPOLA 2020 en el motor sip --motor para Ruby on Rails que facilita el desarrollo de sistemas de información.   

Puede consultar un resumen ejecutivo de los resultado, sin los detalles técnicos en  
https://github.com/pasosdeJesus/sip/wiki/Resumen-ejecutivo-de-la-actualizaci%C3%B3n-a-DIVIPOLA-2020

La actualización del DIVIPOLA se concreta en dos migraciones que hacen las modificaciones a la base de datos: 

A continuación se detalla como se hicieron esas migraciones.


# 1. Fuente de datos

Dado que el goportal DANE ha estado fuera de servicio a final de 2021, se empleó un DIVIPOLA de Agosto de 2020 suministrado por el DANE en respuesta a derecho de petición y disponible en <https://gitlab.com/pasosdeJesus/division-politica/-/tree/main/Colombia/2020>

Se trata de 33 departamentos, 1121 municipios y 7884 centros poblados (94 centros poblados menos que en el DIVIPOLA 2019).

Los centros poblados se organizan en columnas:
- Código del departamento (2 dígitos puede empezar con 0)
- Nombre del Departamento (mayúsculas)
- Código del municipio (5 dígitos empezando con los 2 del código del departamento)
- Nombre del municipio (mayúsculas)
- Código del centro poblado (8 dígitos comenzando con los 5 del código del municipio)
- Nombre del centro poblado (mayúsculas)
- Sigla del tipo de centro poblado (CM, CP).  Hay 1103 con tipo CM (Cabecera Municipal) y 6781 con tipo CP (Centro Poblado).

# 2. Preparación de datos
 
Ya el DANE nos aclaró, en respuesta a derecho de petición (ver https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/respuesta_derecho_de_peticion_DIVIPOLA/20202400198471%20-%20CARLOS%20DURAN%20-%20Posibles%20errores%20en%20DIVIPOLA%20vigente%20y%202019.pdf),  el uso de paréntesis y de guiónes en diversos nombres de centros poblados y municipios: los guiones suelen indicar nombres alternativos empleados por moradores y los paréntesis puede contener nombres antiguos o referencias para distinguir la ubicación de otras.

La hoja de centros poblados se convirtió a CSV, se eliminaron filas sin datos y se renombraron las columnas a: `cod_departamento`, `departamento`, `cod_municipio`, `municipio`, `cod_centropoblado`, `centropoblado`	y `tipo_centropoblado`.  Notamos que la conversión (con LibreOffice 6.3) dejó como enteros (sin los ceros iniciales) las columnas con código.

# 2.1. Búsqueda de errores comunes 

Buscamos errores análogos a unos reportados anteriormente (ver http://bit.ly/2OwFi9M y <https://gitlab.com/pasosdeJesus/division-politica/-/blob/main/Colombia/2019/correcciones/Derecho_de_peticion_correcciones_DIVIPOLA_2019.pdf>), pero evidenciamos que ya fueron corregidos: 
* Espacios faltantes o sobrantes antes y después de paréntesis. Sin problema.
* Espacios faltantes o sobrantes antes y después de guion. Sin problema.
* Consistencia plural. `[^A-Z]EL [ A-Z]*S[^A-Z]`, `[^A-Z]LA [^,]*S[^A-Z]`, `[^A-Z]LAS [^,]*[^S],` `[^A-Z]LOS [^,]*[^S],`. 
* Punto final sobrante. Sin problema

El CSV resultante se ha dejado en <https://gitlab.com/pasosdeJesus/division-politica/-/blob/main/Colombia/2020/DIVIPOLA_DANE_2020_08.csv>


# 3. Importación a base de datos de sip sobre PostgreSQL

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2020 (
        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        codmun integer,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        codcp integer,
        centropoblado VARCHAR(512) COLLATE es_co_utf_8,
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2020 FROM '/tmp/DIVIPOLA_DANE_2020_08.csv' DELIMITER ',' CSV HEADER;
```
Que da una cuenta de 7884 registros.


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

Esta daba una cuenta de 7978 registros correspondientes a los vigentes en 2018.


# 4. Comparación de departamentos con los de sip

En ambos se contaron 33 departamentos:
```sql
SELECT COUNT(DISTINCT coddep) FROM divipola_oficial_2020;
SELECT COUNT(DISTINCT coddep) FROM divipola_sip;
```

Se constató que los códigos eran iguales:
```sql
SELECT s.coddep FROM divipola_sip AS s 
  WHERE s.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_oficial_2020 as d);

SELECT d.coddep FROM divipola_oficial_2019_corregido AS d   
  WHERE d.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_sip as s);
```

Se compararon nombres:
```sql
SELECT DISTINCT s.coddep,s.departamento,d.departamento FROM divipola_sip AS s 
  JOIN divipola_oficial_2020 as d
  ON s.coddep=d.coddep
  WHERE s.departamento<>d.departamento
;
```

# 5. Comparación de municipios con los de sip

Se contaron 1121 municipios en ambos:
```sql
SELECT COUNT(DISTINCT codmun) FROM divipola_oficial_2020 ;
SELECT COUNT(DISTINCT codmun) FROM divipola_sip;
```

Se compararon códigos sin encontrar diferencias:
```sql
SELECT DISTINCT s.codmun FROM divipola_sip AS s
  WHERE s.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_oficial_2020 as d
);

SELECT DISTINCT d.codmun FROM divipola_oficial_2020 AS d
  WHERE d.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_sip as s
);
```

Se buscaron diferencias en nombres
```sql
SELECT DISTINCT s.codmun,s.municipio,d.municipio FROM divipola_sip AS s
  JOIN divipola_oficial_2020 as d
  ON s.codmun=d.codmun
  WHERE s.municipio<>d.municipio
;
```
Se encontraron diferencias en 2. Se propone dejar en sip el nombre que aparece en DIVIPOLA2020:

|codmun |    sip 2020     |      divipola 2020  | sip 2021 |
|-------|-----------------|---------------------|------|
|  70823 | SAN JOSÉ DE TOLUVIEJO (TOLÚ VIEJO) | SAN JOSÉ DE TOLUVIEJO | SAN JOSÉ DE TOLUVIEJO |
|  13468 | SANTA CRUZ DE MOMPÓX               | SANTA CRUZ DE MOMPOX | SANTA CRUZ DE MOMPOX |

# 6. Comparación de centros poblados con los de sip

- En sip se cuentan 7978
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_sip;
```

- Divipola 2020  cuenta 7884
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_oficial_2020 ;
```

## 6.1 Centros poblados que se sacaron de DIVIPOLA 20202 respecto a los que tenía sip

Ubicamos los que están en sip pero no en DIVIPOLA 2020:
```sql
SELECT s.codcp, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_oficial_2020 as d
) ORDER BY 1;
```
Dan 98 registros:

|  codcp   |    departamento    |        municipio        |                centropoblado                |
|----------|--------------------|-------------------------|---------------------------------------------|
|  5266022 | ANTIOQUIA          | ENVIGADO                | PARCELACIÓN TORRE LUNERA|
|  5315011 | ANTIOQUIA          | GUADALUPE               | PUENTE ACACÍAS|
|  5543005 | ANTIOQUIA          | PEQUE                   | TOLDAS|
|  5615038 | ANTIOQUIA          | RIONEGRO                | PARCELACIÓN CONJUNTO CAMPESTRE LLANO GRANDE|
|  5615040 | ANTIOQUIA          | RIONEGRO                | PARCELACION LAS BRUMAS|
|  5615041 | ANTIOQUIA          | RIONEGRO                | PARCELACIÓN LLANOS DE NORMANDÍA|
|  5615042 | ANTIOQUIA          | RIONEGRO                | PARCELACION NORMANDIA|
|  5615044 | ANTIOQUIA          | RIONEGRO                | PARCELACIÓN SIERRA ALTA|
|  5667001 | ANTIOQUIA          | SAN RAFAEL              | SAN JULIÁN|
|  5893020 | ANTIOQUIA          | YONDÓ                   | LA RINCONADA|
|  8549004 | ATLÁNTICO          | PIOJÓ                   | PUNTA ASTILLEROS|
|  8606006 | ATLÁNTICO          | REPELÓN                 | EL PORVENIR (LAS COMPUERTAS)|
|  8832014 | ATLÁNTICO          | TUBARÁ                  | PUERTO CAIMÁN|
| 13654010 | BOLÍVAR            | SAN JACINTO             | CASA DE PIEDRA|
| 13655002 | BOLÍVAR            | SAN JACINTO DEL CAUCA   | BERMÚDEZ|
| 13673010 | BOLÍVAR            | SANTA CATALINA          | PALMARITO|
| 15507011 | BOYACÁ             | OTANCHE                 | MIRADOR|
| 17442007 | CALDAS             | MARMATO                 | LA GARRUCHA|
| 17495001 | CALDAS             | NORCASIA                | KILÓMETRO 40|
| 17513014 | CALDAS             | PÁCORA                  | SAN LORENZO|
| 17513015 | CALDAS             | PÁCORA                  | FILO BONITO|
| 18753030 | CAQUETÁ            | SAN VICENTE DEL CAGUÁN  | LA CHORRERA|
| 18756009 | CAQUETÁ            | SOLANO                  | PEÑA ROJA DEL CAGUAN|
| 18756010 | CAQUETÁ            | SOLANO                  | LA MANÁ|
| 18785006 | CAQUETÁ            | SOLITA                  | KILÓMETRO 36|
| 19418015 | CAUCA              | LÓPEZ DE MICAY          | SAN ISIDRO|
| 19418016 | CAUCA              | LÓPEZ DE MICAY          | SAN PEDRO DE NAYA|
| 19418033 | CAUCA              | LÓPEZ DE MICAY          | BOCA GRANDE|
| 19418037 | CAUCA              | LÓPEZ DE MICAY          | CASAS VIEJAS|
| 20175026 | CESAR              | CHIMICHAGUA             | DARDANELOS DOS|
| 20175042 | CESAR              | CHIMICHAGUA             | PAJARITO|
| 23162031 | CÓRDOBA            | CERETÉ                  | CONDOMINIO LAGOS DE SANTA RITA|
| 23672014 | CÓRDOBA            | SAN ANTERO              | EL TRIBUTO|
| 23675017 | CÓRDOBA            | SAN BERNARDO DEL VIENTO | BARCELONA|
| 23807034 | CÓRDOBA            | TIERRALTA               | BONITO VIENTO|
| 25040005 | CUNDINAMARCA       | ANOLAIMA                | BOQUERÓN DE ILO|
| 25181001 | CUNDINAMARCA       | CHOACHÍ                 | ALTO DEL PALO|
| 25183001 | CUNDINAMARCA       | CHOCONTÁ                | EL SISGA|
| 25293002 | CUNDINAMARCA       | GACHALÁ                 | MONTECRISTO|
| 25297008 | CUNDINAMARCA       | GACHETÁ                 | LOS LÓPEZ|
| 25815008 | CUNDINAMARCA       | TOCAIMA                 | SAN CARLOS|
| 25899023 | CUNDINAMARCA       | ZIPAQUIRÁ               | SAN GABRIEL|
| 27025002 | CHOCÓ              | ALTO BAUDÓ              | AMPARRADO|
| 27150005 | CHOCÓ              | CARMEN DEL DARIÉN       | TURRIQUITADÓ|
| 27425016 | CHOCÓ              | MEDIO ATRATO            | SAN FRANCISCO DE TAUCHIGADO|
| 27430031 | CHOCÓ              | MEDIO BAUDÓ             | PUERTO CÓRDOBA|
| 27615034 | CHOCÓ              | RIOSUCIO                | CAMPO ALEGRE|
| 27745020 | CHOCÓ              | SIPÍ                    | PLAYA RICA|
| 41001006 | HUILA              | NEIVA                   | ÓRGANOS|
| 41001035 | HUILA              | NEIVA                   | SANTA BARBARA|
| 44001037 | LA GUAJIRA         | RIOHACHA                | LA GLORIA|
| 44090009 | LA GUAJIRA         | DIBULLA                 | RÍO NEGRO|
| 44430010 | LA GUAJIRA         | MAICAO                  | MARAÑAMANA|
| 44847024 | LA GUAJIRA         | URIBIA                  | TAGUAYRA|
| 44847026 | LA GUAJIRA         | URIBIA                  | COMUNIDAD ETDANA|
| 44847030 | LA GUAJIRA         | URIBIA                  | PASADENA|
| 47570008 | MAGDALENA          | PUEBLOVIEJO             | ISLA DE CATAQUITA|
| 50330003 | META               | MESETAS                 | BRISAS DEL DUDA|
| 50350006 | META               | LA MACARENA             | LA CATALINA|
| 50350009 | META               | LA MACARENA             | ALTO MORROCOY (NUEVO HORIZONTE)|
| 50686002 | META               | SAN JUANITO             | LA CANDELARIA|
| 52696016 | NARIÑO             | SANTA BÁRBARA           | LAS MARÍAS|
| 52835064 | NARIÑO             | SAN ANDRÉS DE TUMACO    | PAPAYAL LA PLAYA|
| 52835132 | NARIÑO             | SAN ANDRÉS DE TUMACO    | MILAGROS|
| 52835165 | NARIÑO             | SAN ANDRÉS DE TUMACO    | VUELTA DEL GALLO|
| 52835192 | NARIÑO             | SAN ANDRÉS DE TUMACO    | IMBILI EL GUABO|
| 52835195 | NARIÑO             | SAN ANDRÉS DE TUMACO    | INGUAPI DEL GUAYABO|
| 52835215 | NARIÑO             | SAN ANDRÉS DE TUMACO    | SAN FRANCISCO|
| 52835225 | NARIÑO             | SAN ANDRÉS DE TUMACO    | TRUJILLO|
| 54206001 | NORTE DE SANTANDER | CONVENCIÓN              | BALCONES|
| 54206014 | NORTE DE SANTANDER | CONVENCIÓN              | HONDURAS LA MOTILONA|
| 54223005 | NORTE DE SANTANDER | CUCUTILLA               | SAN MIGUEL|
| 63548001 | QUINDÍO            | PIJAO                   | BARRAGÁN|
| 66170012 | RISARALDA          | DOSQUEBRADAS            | GAITÁN|
| 66170013 | RISARALDA          | DOSQUEBRADAS            | LA DIVISA|
| 70204004 | SUCRE              | COLOSÓ                  | EL CERRO|
| 70508032 | SUCRE              | OVEJAS                  | ALMAGRA SECTOR LAS PASAS|
| 70678006 | SUCRE              | SAN BENITO ABAD         | LOS ÁNGELES|
| 70708022 | SUCRE              | SAN MARCOS              | CUATRO BOCAS|
| 70717010 | SUCRE              | SAN PEDRO               | RANCHO LARGO|
| 73001026 | TOLIMA             | IBAGUÉ                  | CHARCO RICO|
| 76109052 | VALLE DEL CAUCA    | BUENAVENTURA            | CALLE LARGA|
| 76109072 | VALLE DEL CAUCA    | BUENAVENTURA            | SAN JOAQUÍN|
| 76109101 | VALLE DEL CAUCA    | BUENAVENTURA            | LAS PALMAS|
| 76109105 | VALLE DEL CAUCA    | BUENAVENTURA            | PITAL|
| 76109114 | VALLE DEL CAUCA    | BUENAVENTURA            | CALLE LARGA - RIO MAYORQUIN|
| 76364035 | VALLE DEL CAUCA    | JAMUNDÍ                 | LA CÁRCEL|
| 76563019 | VALLE DEL CAUCA    | PRADERA                 | SAN ISIDRO|
| 81065003 | ARAUCA             | ARAUQUITA               | LOS ANGELITOS|
| 81736015 | ARAUCA             | SARAVENA                | PUERTO SALCEDO|
| 81736016 | ARAUCA             | SARAVENA                | QUESQUALITO|
| 85010011 | CASANARE           | AGUAZUL                 | TURUA|
| 85430002 | CASANARE           | TRINIDAD                | GUAMAL|
| 91540016 | AMAZONAS           | PUERTO NARIÑO           | SANTAREN|
| 95001041 | GUAVIARE           | SAN JOSÉ DEL GUAVIARE   | TIENDA NUEVA|
| 97001001 | VAUPÉS             | MITÚ                    | BOCAS DE QUERARÍ|
| 97001003 | VAUPÉS             | MITÚ                    | MACUANA|
| 97001004 | VAUPÉS             | MITÚ                    | TRINIDAD DEL TIQUIÉ|


Para actualizar información se realiza la consulta:
```sql
SELECT 'UPDATE sip_clase SET observaciones=completa_obs(observaciones, ''No está en DIVIPOLA 2020.''),' || 
'  fechadeshabilitacion=''2021-12-16'' ' ||
'  WHERE id=''' || sip_idcp || '''; -- ' || s.codcp || ' ' || s.centropoblado 
FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_oficial_2020 as d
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

Note que se usa la función `completa_obs` cuya definición es:
```sql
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

Finalmente los 8 restantes deben insertarse:
```sql
SELECT 'INSERT INTO sip_clase (id, id_municipio, id_clalocal, ' || 
  'nombre, id_tclase, observaciones, ' || 
  'fechacreacion, created_at, updated_at) ' ||
  'VALUES (' || 15300+row_number() over (order by d.codcp) || ', ' || m.id::TEXT || ', ''' || RIGHT(d.codcp, 3) || ''', ''' ||
  d.centropoblado  || ''', ''' || UPPER(d.tipocp) || ''', ' ||  '''Aparece en DIVIPOLA 2019.'', ' ||
  '''2020-07-23'', ''2020-07-23'', ''2020-07-23'');' 
  FROM divipola_oficial_2019_corregido AS d 
  JOIN sip_departamento AS dep ON
    d.coddep = dep.id_deplocal
    AND id_pais = 170
  JOIN sip_municipio AS m ON
    dep.id = m.id_departamento AND (d.coddep*1000+m.id_munlocal) = d.codmun  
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

Se encuentran 57 diferencias que se revisaron y en general se actualizan.  

```sql
SELECT s.sip_idcp, s.codcp, s.centropoblado, d.centropoblado FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.centropoblado != d.centropoblado
  ORDER BY s.codcp
;
```

La que no se aplicaron y se reportan al DANE son:


|Código  	|Nombre DIVIPOLA 2019	| SIP 2020 |
|---------------|-----------------------|----------------|
| 68235000 | EL CARMEN DE CHUCURI                                                     | EL CARMEN DE CHUCURÍ|
| 94343000 | BARRANCOMINAS*                                                           | BARRANCOMINAS |
| 13066 | 94343001 | MAPIRIPANA           | MAPIRIPANA* |
| 94343002 | ARRECIFAL*                                                               | ARRECIFAL|
| 94343004 | MINITAS*                                                                 | MINITAS |


```sql
SELECT 'UPDATE sip_clase SET nombre=''' || d.centropoblado || ''', observaciones=''Nombre cambiado por DIVIPOLA 2019. Antes era ' || s.centropoblado || '.'' WHERE id=''' || s.sip_idcp || '''; -- ' ||  s.codcp FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  JOIN sip_clase AS sc ON sc.id=s.sip_idcp WHERE s.centropoblado != d.centropoblado
  AND observaciones is null ORDER BY s.codcp
;
```

## 6.4 Cambio en tipo de centro poblado

Se encuentran 4703 diferencias:
```sql
SELECT s.sip_idcp, s.codcp, s.tipocp, d.tipocp FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.tipocp != UPPER(d.tipocp)
  ORDER BY s.codcp
;
```
Debidas al cambio en tipo de centro que ahora solo tiene valores CP (Centro Poblado) y CM (Cabecera Municipal).

Se actualizan en sip con:
```sql
    UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era C.' WHERE id_tclase='C' AND fechadeshabilitacion IS
 NULL;
    UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era CAS.' WHERE id_tclase='CAS' AND fechadeshabilitacio
n IS NULL;
    UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era IPD.' WHERE id_tclase='IPD' AND fechadeshabilitacio
n IS NULL;
    UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era IP.' WHERE id_tclase='IP' AND fechadeshabilitacion
IS NULL;
   UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era IPM.' WHERE id_tclase='IPM' AND fechadeshabilitacio
n IS NULL;
    UPDATE sip_clase SET id_tclase='CP', observaciones='Tipo de centro cambiado por DIVIPOLA 2019. Antes era CD.' WHERE id_tclase='CD' AND fechadeshabilitacion 
IS NULL;
    UPDATE sip_clase SET id_tclase='CM' WHERE id=13064; --BARRANCOMINAS
;
```

# 7. Verificación de la migración

Se aplica la migración completa y se vuelven a ejecutar las comparaciones de este documento para asegurar (1) que la cantidad de departamentos, municipios y centros poblados es la misma, (2) que no hay cambio en los códigos y (3) que los cambios en nombres son intencionales, (4) que no hay diferencia en los tipos de centro poblados.

# 8. Retroalimentación al DANE

Se preparó derecho de petición con correcciones:
* <https://github.com/pasosdeJesus/sip/raw/datos2020/geografia/Derecho_de_peticion_correcciones_DIVIPOLA_2019.pdf>

Referencia al derecho de petición en Twitter: 
* <https://twitter.com/pasosdeJesus/status/1286716754685841408>

Respuesta del DANE del 10.Ago.2020: 
* Reconoció 3 de los errores que les informamos en el DIVIPOLA vigente hasta entonces: https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/respuesta_derecho_de_peticion_DIVIPOLA/20202400198471%20-%20CARLOS%20DURAN%20-%20Posibles%20errores%20en%20DIVIPOLA%20vigente%20y%202019.pdf
* Nuevo DIVIPOLA resultante: <https://github.com/pasosdeJesus/sip/raw/datos2020/geografia/respuesta_derecho_de_peticion_DIVIPOLA/Listados_DIVIPOLA%20(6).xlsx>

Agradecimiento por respuesta:
* Por correo y por Twitter: <https://twitter.com/pasosdeJesus/status/1293845244459585538>

