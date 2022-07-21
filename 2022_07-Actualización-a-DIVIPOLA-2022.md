Si ha desarrollado un motor o una aplicación sobre sip, para realizar esta actualización en la base de datos de su aplicación
basta que actualice gemas y que corra migraciones:
```
bundle update; bundle
bin/rails db:migrate
```

En este documento, describimos a nivel técnico como se realizó la actualización del DIVIPOLA 2021 al DIVIPOLA 2022-07 en el motor [sip](<https://github.com/pasosdeJesus/sip/>) --motor para Ruby on Rails que facilita el desarrollo de sistemas de información.

Si no está interesado en los detalles técnicos sino en los cambios del DIVIPOLA 2021 a DIVIPOLA 2022-07 puede consultar un [resumen ejecutivo](https://github.com/pasosdeJesus/sip/wiki/2022_07-Resumen-ejecutivo-de-la-actualizaci%C3%B3n-a-DIVIPOLA-2022)

En sip la actualización del DIVIPOLA se concreta en:
1. Una migración que hace las modificaciones a la base de datos de aplicaciones y motores existentes basados en sip:<https://github.com/pasosdeJesus/sip/blob/main/db/migrate/>
2. Cambio a la semilla con datos básicos que puede verse en [esta contribución](OJO).

La edición 2022-07 del DIVIPOLA respecto al 2021 tuvo varios cambios a nivel técnico:
* Ahora consta de 3 archivos CSV para Departamentos, Municipios y Centros Poblados.
* Ahora cada registro tiene latitud y longitud (un punto al interior del área)
* Ahora los registros de municipios tienen un tipo que puede ser "Municipio" o "Área no Municipalizada"


# 1. Fuente de datos

Empleamos los CSVs descargados el 13.Jul.2022 de <https://geoportal.dane.gov.co/geovisores/territorio/consulta-divipola-division-politico-administrativa-de-colombia/> cambiando codificación de LATIN1 a UTF-8 y coma por punto en cifras para facilitar importación directamente en PostgreSQL que no soporta localización de números con decimales.

Cuenta con 33 departamentos (son 32 pero el DIVIPOLA incluye a Bogotá D.C. como departamento), 1121 municipios (son 1101 pero el DIVIPOLA cuenta como municipios 20 áreas no municipalizadas y la Isla de San Andrés), 7845 centros poblados (58 menos que en el DIVIPOLA 2020) de los cuales 1103 tienen tipo CM (Cabecera Municipal) y 6742 con tipo CP (Centro Poblado).


# 2. Preparación de datos
 
Ya el DANE nos aclaró, en respuesta a derecho de petición (ver https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/respuesta_derecho_de_peticion_DIVIPOLA/20202400198471%20-%20CARLOS%20DURAN%20-%20Posibles%20errores%20en%20DIVIPOLA%20vigente%20y%202019.pdf)  el uso de paréntesis y de guiónes en diversos nombres de centros poblados y municipios: los guiones suelen indicar nombres alternativos empleados por moradores y los paréntesis puede contener nombres antiguos o referencias para distinguir la ubicación de otras.  Lo consignamos aquí porque no hemos visto una publicación del DANE donde se aclare esto.

En el CSV se renombraron columnas a nombres que típicamente usamos.



# 3. Importación a base de datos de sip sobre PostgreSQL


## 3.1 Departamentos

El CSV de departamentos se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola202207_dep (
        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        latitud DOUBLE precision,
        longitud DOUBLE precision
);

COPY divipola202207_dep FROM '/var/division-politica/Colombia/2022/DIVIPOLA_Departamentos-2022-07.csv' DELIMITER ';' CSV HEADER;
```
Que da una cuenta de 33 registros.

Se verifica que todo código de departamento está en sip:

```sql
SELECT coddep FROM divipola202207_dep 
  WHERE coddep NOT IN (SELECT DISTINCT id_deplocal 
    FROM sip_departamento AS sd 
      WHERE sd.fechadeshabilitacion IS NULL 
      AND sd.id_pais=170 
      AND sd.nombre<>'EXTERIOR'
  )
;
```

Y se buscan códigos de sip que no estén en DIVIPOLA
```sql
SELECT sd.id, id_deplocal, sd.nombre FROM sip_departamento AS sd
    WHERE sd.fechadeshabilitacion IS NULL 
    AND sd.id_pais=170 
    AND sd.nombre<>'EXTERIOR'
    AND id_deplocal NOT IN (SELECT coddep FROM divipola202207_dep)
;
```

Pero no se encuentran, así que coinciden códigos.

Se buscan departamentos con nombres diferentes, pero no se encuentran, los nombres de todos coinciden:
```sql
SELECT coddep, departamento, sd.nombre
  FROM divipola202207_dep AS d 
  JOIN sip_departamento AS sd 
    ON sd.fechadeshabilitacion IS NULL 
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
    AND d.coddep=sd.id_deplocal 
  WHERE d.departamento<>upper(sd.nombre)
;
```

Se miden distancias de la latitud y longitud que vienen ahora en DIVIPOLA con las que tenemos en sip:
```sql
SELECT coddep, departamento, sqrt((d.latitud-sd.latitud)^2+(d.longitud-sd.longitud)^2) as dist, d.latitud, d.longitud
  FROM divipola202207_dep AS d 
  JOIN sip_departamento AS sd 
    ON sd.fechadeshabilitacion IS NULL 
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
  WHERE d.coddep=sd.id_deplocal
;
```

La máxima es 1.99 y hay 5 superiores a 1 que se revisan en un mapa, resultando también ubicadas dentro del departamento.

Preferimos usar los puntos de latitud y longitud publicados por el DANE.  Que se facilita con:
```sql
SELECT 'UPDATE sip_departamento SET latitud=''' || d.latitud || 
  ''', longitud=''' || d.longitud || ''' WHERE id=' || sd.id || '; -- ' || sd.nombre 
  FROM divipola202207_dep AS d JOIN sip_departamento AS sd 
    ON sd.fechadeshabilitacion IS NULL 
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
    AND d.coddep=sd.id_deplocal;
```



## 3.2 Municipios

El CSV de municipio se importó así:
```sql
CREATE TABLE divipola202207_mun (

        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        codmun integer,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        tipomun VARCHAR(512) COLLATE es_co_utf_8,
        latitud DOUBLE precision,
        longitud DOUBLE precision
);

COPY divipola202207_mun FROM '/var/division-politica/Colombia/2022/DIVIPOLA_Municipios-2022-07.csv' DELIMITER ';' CSV HEADER;
```

Que importa 1121 registros.

Se verifica consistencia en los 1121 municipios con departamentos con:
```sql
SELECT count(*) FROM divipola202207_mun AS m JOIN divipola202207_dep AS d ON d.coddep=m.coddep;
```

Y que todo departamento tenga municipios con:
```sql
SELECT d.coddep, COUNT(codmun) FROM divipola202207_mun AS m 
  JOIN divipola202207_dep AS d ON d.coddep=m.coddep 
  GROUP BY 1 
  HAVING COUNT(codmun)=0
```

Se verifica que todo código de municipio esté en sip:

```sql
SELECT codmun FROM divipola202207_mun 
  WHERE codmun NOT IN (SELECT DISTINCT id_deplocal*1000+id_munlocal 
    FROM sip_municipio AS sm 
    JOIN sip_departamento AS sd 
      ON sm.id_departamento=sd.id 
      AND sd.fechadeshabilitacion IS NULL 
      AND sd.id_pais=170 
      AND sd.nombre<>'EXTERIOR'
    WHERE sm.fechadeshabilitacion IS NULL);
```

Se determina que no hay códigos de municipio de sip que no están en DIVIPOLA con:

```sql
SELECT sm.id, id_deplocal*1000+id_munlocal, sm.nombre FROM sip_municipio AS sm
  JOIN sip_departamento AS sd ON sm.id_departamento=sd.id 
    AND sd.fechadeshabilitacion IS NULL 
    AND sd.id_pais=170 
    AND sd.nombre<>'EXTERIOR'
    AND sm.fechadeshabilitacion IS NULL 
  WHERE id_deplocal*1000+id_munlocal NOT IN (SELECT codmun FROM divipola202207_mun)
;
```

Se ubican nombres de municipios diferentes:
```sql
SELECT sm.id, id_deplocal*1000+id_munlocal AS codmun, upper(sm.nombre) AS sip, m.municipio AS div220207 
  FROM sip_municipio AS sm                                                       
  JOIN sip_departamento AS sd ON sm.id_departamento=sd.id 
    AND sd.fechadeshabilitacion IS NULL 
    AND sd.id_pais=170 
    AND sd.nombre<>'EXTERIOR'
    AND sm.fechadeshabilitacion IS NULL 
  JOIN divipola202207_mun AS m ON id_deplocal*1000+id_munlocal=codmun 
  WHERE upper(sm.nombre)<>municipio;
;
```

Que da un registro:
|  id  | codmun |       sip        |    div220207     |
|------|--------|--------------------|------------------|
| 1230 |  19760 | SOTARÁ - PAISPAMBA | SOTARÁ PAISPAMBA |

Que se actualiza en sip.

Se miden distancias de la latitud y longitud que vienen ahora en DIVIPOLA con las que tenemos en sip:
```sql
SELECT codmun, departamento, municipio, sqrt((m.latitud-sm.latitud)^2+(m.longitud-sm.longitud)^2) as dist, m.latitud, m.longitud
  FROM divipola202207_mun AS m 
  JOIN sip_departamento AS sd 
    ON sd.fechadeshabilitacion IS NULL 
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
    AND sd.id_deplocal=m.coddep
  JOIN sip_municipio AS sm ON sm.id_departamento=sd.id 
    AND sm.fechadeshabilitacion IS NULL 
    AND id_deplocal*1000+id_munlocal=codmun
;
```

La máxima distancia es 17.9 y 6 mayores que 2 fueron. Esto evidenció un problema con la ubicación en sip de 3 municipios que confirma decisíon de usar latitud y longitud de DIVIPOLA tras verificar las 6 de distancia superior a 2.  Se facilita con:

```sql
SELECT 'UPDATE sip_municipio SET latitud=''' || m.latitud || 
  ''', longitud=''' || m.longitud || ''' WHERE id=' || sm.id || 
  '; -- ' || sm.nombre || ' / ' || sd.nombre 
  FROM divipola202207_mun AS m
  JOIN sip_departamento AS sd 
    ON sd.fechadeshabilitacion IS NULL 
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
    AND m.coddep=sd.id_deplocal
  JOIN sip_municipio AS sm 
    ON sm.id_departamento=sd.id 
    AND sm.fechadeshabilitacion IS NULL 
    AND m.codmun=id_deplocal*1000+id_munlocal
    ORDER BY sd.nombre, sm.nombre
;
```

## 3.3 Centros poblados 

El CSV de Centros poblados se importó así:
```sql
CREATE TABLE divipola202207_cp (
        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        codmun integer,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        codcp integer,
        centropoblado VARCHAR(512) COLLATE es_co_utf_8,
        tipocp VARCHAR(16),
        latitud DOUBLE precision,
        longitud DOUBLE precision
);

COPY divipola202207_cp FROM '/var/division-politica/Colombia/2022/DIVIPOLA_CentrosPoblados-2022-07.csv' DELIMITER ';' CSV HEADER;
```

Que importa 7730 registros.


Se verifica consistencia con municipios con:
```sql
SELECT count(*) FROM divipola202207_cp AS c JOIN divipola202207_mun AS m ON c.codmun=m.codmun;
```

Y que todo municipio tenga centros poblados con:
```sql
SELECT m.codmun, COUNT(codcp) FROM divipola202207_cp AS c 
  JOIN divipola202207_mun AS m ON m.codmun=c.codmun 
  GROUP BY 1 
  HAVING COUNT(codcp)=0
```

Se crea vista que facilita comparaciones:
```sql
CREATE OR REPLACE VIEW divipola_sip AS (SELECT
  sd.id_deplocal AS coddep,
  upper(sd.nombre) AS departamento,
  sd.id_deplocal*1000+sm.id_munlocal AS codmun,
  upper(sm.nombre) AS municipio,
  sd.id_deplocal*1000000 +
  sm.id_munlocal*1000+sc.id_clalocal AS codcp,
  upper(sc.nombre) AS  centropoblado,
  sc.id_tclase AS tipocp,
  sc.latitud AS latitud,
  sc.longitud AS longitud,
  sc.observaciones AS observaciones,
  sc.id AS sip_idcp
  FROM sip_clase AS sc 
  JOIN sip_municipio AS sm ON 
    sc.fechadeshabilitacion IS NULL
    AND sm.fechadeshabilitacion IS NULL
    AND sc.id_municipio=sm.id
  JOIN sip_departamento AS sd ON
    sd.fechadeshabilitacion IS NULL
    AND sd.nombre<>'EXTERIOR'
    AND sd.id_pais=170
    AND sm.id_departamento=sd.id
  WHERE sc.id < 100000
  ORDER BY 2, 4, 6 );
```

Esta daba una cuenta de 7845 registros correspondientes a los vigentes en 2021 (es decir el DIVIPOLA 2022 tiene 15 menos).


### 3.3.1 Centros poblados que se sacaron de DIVIPOLA 2022 respecto a los que tenía sip

Ubicamos los que están en sip pero no en DIVIPOLA 2022:
```sql
SELECT s.codcp, s.departamento, s.municipio, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola202207_cp as d
) ORDER BY 1;
```
Dan 136 registros:

|  codcp   |  departamento   |       municipio       |     centropoblado      |
|----------|-----------------|-----------------------|------------------------|
 |11001016 | BOGOTÁ, D.C.       | BOGOTÁ, D.C.            | SANTO DOMINGO               | 
 |11001017 | BOGOTÁ, D.C.       | BOGOTÁ, D.C.            | TIERRA NUEVA                | 
 |13052007 | BOLÍVAR            | ARJONA                  | CONDOMINIO HACIENDA         | 
 |13688019 | BOLÍVAR            | SANTA ROSA DEL SUR      | SANTA ISABEL                | 
 |20517007 | CESAR              | PAILITAS                | MATA DE BARRO               | 
 |23068016 | CÓRDOBA            | AYAPEL                  | SEHEVE                      | 
 |23300002 | CÓRDOBA            | COTORRA                 | LOS GÓMEZ                   | 
 |23555029 | CÓRDOBA            | PLANETA RICA            | SAN JERÓNIMO (GOLERO)       | 
 |23678017 | CÓRDOBA            | SAN CARLOS              | CAROLINA                    | 
 |23807001 | CÓRDOBA            | TIERRALTA               | CALLEJAS                    | 
 |25793002 | CUNDINAMARCA       | TAUSA                   | ROMA (TAUSA VIEJO)          | 
 |27001036 | CHOCÓ              | QUIBDÓ                  | GITRADO                     | 
 |27001037 | CHOCÓ              | QUIBDÓ                  | MOJAUDO                     | 
 |27025010 | CHOCÓ              | ALTO BAUDÓ              | YUCAL                       | 
 |27025012 | CHOCÓ              | ALTO BAUDÓ              | BELLA VISTA                 | 
 |27025018 | CHOCÓ              | ALTO BAUDÓ              | IRUTO                       | 
 |27025025 | CHOCÓ              | ALTO BAUDÓ              | NUNCIDÓ                     | 
 |27025028 | CHOCÓ              | ALTO BAUDÓ              | SANTA MARIA DE CONDOTO      | 
 |27025032 | CHOCÓ              | ALTO BAUDÓ              | GUINEO                      | 
 |27025034 | CHOCÓ              | ALTO BAUDÓ              | PLAYITA                     | 
 |27025039 | CHOCÓ              | ALTO BAUDÓ              | PUNTO CAIMINTO              | 
 |27073003 | CHOCÓ              | BAGADÓ                  | DABAIBE                     | 
 |27073007 | CHOCÓ              | BAGADÓ                  | SAN MARINO                  | 
 |27077022 | CHOCÓ              | BAJO BAUDÓ              | PUNTA DE IGUA               | 
 |27150001 | CHOCÓ              | CARMEN DEL DARIÉN       | BRISAS                      | 
 |27150017 | CHOCÓ              | CARMEN DEL DARIÉN       | CHINTADO MEDIO              | 
 |27160001 | CHOCÓ              | CÉRTEGUI                | LA TOMA                     | 
 |27160003 | CHOCÓ              | CÉRTEGUI                | PAREDES                     | 
 |27205006 | CHOCÓ              | CONDOTO                 | MANDINGA                    | 
 |27245009 | CHOCÓ              | EL CARMEN DE ATRATO     | EL 21                       | 
 |27250004 | CHOCÓ              | EL LITORAL DEL SAN JUAN | CORRIENTE PALO              | 
 |27250007 | CHOCÓ              | EL LITORAL DEL SAN JUAN | CHARAMBIRÁ                  | 
 |27250009 | CHOCÓ              | EL LITORAL DEL SAN JUAN | DESCOLGADERO                | 
 |27250023 | CHOCÓ              | EL LITORAL DEL SAN JUAN | PAPAYO                      | 
 |27250025 | CHOCÓ              | EL LITORAL DEL SAN JUAN | CARRA                       | 
 |27250028 | CHOCÓ              | EL LITORAL DEL SAN JUAN | QUEBRADA DE PICHIMÁ         | 
 |27250035 | CHOCÓ              | EL LITORAL DEL SAN JUAN | TROJITA                     | 
 |27250036 | CHOCÓ              | EL LITORAL DEL SAN JUAN | VENADO                      | 
 |27413004 | CHOCÓ              | LLORÓ                   | LAS HAMACAS                 | 
 |27413009 | CHOCÓ              | LLORÓ                   | NIPORDU                     | 
 |27413019 | CHOCÓ              | LLORÓ                   | SAN JORGE                   | 
 |27430004 | CHOCÓ              | MEDIO BAUDÓ             | BELLA VISTA                 | 
 |27430005 | CHOCÓ              | MEDIO BAUDÓ             | BERIGUADÓ                   | 
 |27430007 | CHOCÓ              | MEDIO BAUDÓ             | PUERTO PLATANARES           | 
 |27450002 | CHOCÓ              | MEDIO SAN JUAN          | BOCA DE SURUCO              | 
 |27450003 | CHOCÓ              | MEDIO SAN JUAN          | CHIQUICHOQUI                | 
 |27450004 | CHOCÓ              | MEDIO SAN JUAN          | DIPURDÚ EL GUASIMO          | 
 |27450005 | CHOCÓ              | MEDIO SAN JUAN          | EL GUAMO                    | 
 |27450012 | CHOCÓ              | MEDIO SAN JUAN          | SAN MIGUEL                  | 
 |27450014 | CHOCÓ              | MEDIO SAN JUAN          | ISLA DE CRUZ                | 
 |27450016 | CHOCÓ              | MEDIO SAN JUAN          | MACEDONIA                   | 
 |27450018 | CHOCÓ              | MEDIO SAN JUAN          | SAN JERÓNIMO                | 
 |27450019 | CHOCÓ              | MEDIO SAN JUAN          | UNIÓN WAUNAÁN               | 
 |27491003 | CHOCÓ              | NÓVITA                  | IRABUBÚ                     | 
 |27491008 | CHOCÓ              | NÓVITA                  | URABARÁ                     | 
 |27491009 | CHOCÓ              | NÓVITA                  | CURUNDÓ                     | 
 |27491013 | CHOCÓ              | NÓVITA                  | CARMEN DE SURAMA            | 
 |27491018 | CHOCÓ              | NÓVITA                  | TORRA                       | 
 |27580001 | CHOCÓ              | RÍO IRÓ                 | ALTO CHATO                  | 
 |27580007 | CHOCÓ              | RÍO IRÓ                 | CHARA                       | 
 |27580009 | CHOCÓ              | RÍO IRÓ                 | LA GUAMA                    | 
 |27580010 | CHOCÓ              | RÍO IRÓ                 | TODOSITICO                  | 
 |27580011 | CHOCÓ              | RÍO IRÓ                 | VIRO                        | 
 |27615012 | CHOCÓ              | RIOSUCIO                | TRUANDÓ                     | 
 |27615019 | CHOCÓ              | RIOSUCIO                | LA RAYA                     | 
 |27615024 | CHOCÓ              | RIOSUCIO                | LA ISLETA                   | 
 |27745004 | CHOCÓ              | SIPÍ                    | TAPARAL                     | 
 |27745016 | CHOCÓ              | SIPÍ                    | BARRANCON                   | 
 |27745017 | CHOCÓ              | SIPÍ                    | BARRANCONCITO               | 
 |27745018 | CHOCÓ              | SIPÍ                    | CHARCO HONDO                | 
 |27745019 | CHOCÓ              | SIPÍ                    | CHARCO LARGO                | 
 |27800012 | CHOCÓ              | UNGUÍA                  | EL ROTO                     | 
 |44430013 | LA GUAJIRA         | MAICAO                  | YOTOJOROY                   | 
 |44650015 | LA GUAJIRA         | SAN JUAN DEL CESAR      | LA PEÑA DE LOS INDIOS       | 
 |44650020 | LA GUAJIRA         | SAN JUAN DEL CESAR      | POTRERITO                   | 
 |50001025 | META               | VILLAVICENCIO           | CONDOMINIO SANTA BÁRBARA    | 
 |50330004 | META               | MESETAS                 | MIRADOR                     | 
 |50711020 | META               | VISTAHERMOSA            | EL TRIUNFO                  | 
 |52227002 | NARIÑO             | CUMBAL                  | MAYASQUER                   | 
 |52520014 | NARIÑO             | FRANCISCO PIZARRO       | VUELTA DEL GALLO            | 
 |52683024 | NARIÑO             | SANDONÁ                 | 20 DE JULIO                 | 
 |52835189 | NARIÑO             | SAN ANDRÉS DE TUMACO    | EL PROGRESO - SANTO DOMINGO | 
 |52835199 | NARIÑO             | SAN ANDRÉS DE TUMACO    | LA BRAVA                    | 
 |5284012  | ANTIOQUIA          | FRONTINO                | JENGAMECODA                 | 
 |54174008 | NORTE DE SANTANDER | CHITAGÁ                 | CARRILLO                    | 
 |54206008 | NORTE DE SANTANDER | CONVENCIÓN              | SOLEDAD                     | 
 |54245003 | NORTE DE SANTANDER | EL CARMEN               | LA CULEBRITA                | 
 |54250001 | NORTE DE SANTANDER | EL TARRA                | BELLA VISTA                 | 
 |54250006 | NORTE DE SANTANDER | EL TARRA                | LAS TORRES                  | 
 |54250008 | NORTE DE SANTANDER | EL TARRA                | LA MOTILANDIA               | 
 |54810001 | NORTE DE SANTANDER | TIBÚ                    | BARCO LA SILLA              | 
 |5591010  | ANTIOQUIA          | PUERTO TRIUNFO          | EL ALTO DEL POLLO           | 
 |5604011  | ANTIOQUIA          | REMEDIOS                | CHORRO DE LAGRIMAS          | 
 |5631008  | ANTIOQUIA          | SABANETA                | PAN DE AZÚCAR               | 
 |5660015  | ANTIOQUIA          | SAN LUIS                | MONTELORO                   | 
 |5893004  | ANTIOQUIA          | YONDÓ                   | CUATRO BOCAS                | 
 |66170025 | RISARALDA          | DOSQUEBRADAS            | GAITAN LA PLAYA             | 
 |70001010 | SUCRE              | SINCELEJO               | LAS HUERTAS                 | 
 |70001018 | SUCRE              | SINCELEJO               | LAS PALMAS                  | 
 |70001028 | SUCRE              | SINCELEJO               | SANTA CRUZ                  | 
 |70110002 | SUCRE              | BUENAVISTA              | CALIFORNIA                  | 
 |70429030 | SUCRE              | MAJAGUAL                | TOTUMAL                     | 
 |70702002 | SUCRE              | SAN JUAN DE BETULIA     | HATO VIEJO                  | 
 |73555003 | TOLIMA             | PLANADAS                | LA ESTRELLA                 | 
 |76109008 | VALLE DEL CAUCA    | BUENAVENTURA            | CISNEROS                    | 
 |76109066 | VALLE DEL CAUCA    | BUENAVENTURA            | LA DELFINA                  | 
 |76109117 | VALLE DEL CAUCA    | BUENAVENTURA            | BETANIA                     | 
 |76109119 | VALLE DEL CAUCA    | BUENAVENTURA            | EL CREDO                    | 
 |76109120 | VALLE DEL CAUCA    | BUENAVENTURA            | EL EDEN                     | 
 |76109126 | VALLE DEL CAUCA    | BUENAVENTURA            | PLAYA LARGA                 | 
 |76126003 | VALLE DEL CAUCA    | CALIMA                  | JIGUALES                    | 
 |76126013 | VALLE DEL CAUCA    | CALIMA                  | PUENTE TIERRA               | 
 |76250005 | VALLE DEL CAUCA    | EL DOVIO                | LA CABAÑA                   | 
 |76250012 | VALLE DEL CAUCA    | EL DOVIO                | PLAYA RICA                  | 
 |81300004 | ARAUCA             | FORTUL                  | MATECAÑA                    | 
 |81736005 | ARAUCA             | SARAVENA                | PUENTE DE BOJABÁ            | 
 |81736019 | ARAUCA             | SARAVENA                | TINAJAS                     | 
 |81794023 | ARAUCA             | TAME                    | LA ARENOSA                  | 
 |85125001 | CASANARE           | HATO COROZAL            | CORRALITO                   | 
 |85125004 | CASANARE           | HATO COROZAL            | MANARE                      | 
 |85125012 | CASANARE           | HATO COROZAL            | SANTA BÁRBARA               | 
 |85125014 | CASANARE           | HATO COROZAL            | EL GUAFAL                   | 
 |85125015 | CASANARE           | HATO COROZAL            | LAS CAMELIAS                | 
 |8560007  | ATLÁNTICO          | PONEDERA                | CASCAJAL                    | 
 |86573008 | PUTUMAYO           | PUERTO LEGUÍZAMO        | LA VICTORIA                 | 
 |94343004 | GUAINÍA            | BARRANCOMINAS           | MINITAS                     | 
 |94884001 | GUAINÍA            | PUERTO COLOMBIA         | SEJAL (MAHIMACHI)           | 
 |94887001 | GUAINÍA            | PANA PANA               | BOCAS DE YARI               | 
 |95015002 | GUAVIARE           | CALAMAR                 | LA UNION                    | 
 |95025007 | GUAVIARE           | EL RETORNO              | MIROLINDO                   | 
 |95025008 | GUAVIARE           | EL RETORNO              | LA CRISTALINA               | 
 |95025009 | GUAVIARE           | EL RETORNO              | LA NUEVA PRIMAVERA          | 
 |97001007 | VAUPÉS             | MITÚ                    | MANDÍ                       | 
 |97666001 | VAUPÉS             | TARAIRA                 | COMUNIDAD DE CURUPIRA       | 
 |97889001 | VAUPÉS             | YAVARATÉ                | PAPURÍ                      | 
 |99773021 | VICHADA            | CUMARIBO                | EL TUPARRO                  | 





Para actualizar información se realiza la consulta:
```sql
SELECT 'UPDATE sip_clase SET observaciones=completa_obs(observaciones, ''No está en DIVIPOLA 2022.''),' || 
'  fechadeshabilitacion=''2022-07-21'' ' ||
'  WHERE id=''' || sip_idcp || '''; -- ' || s.codcp || ' ' || s.centropoblado 
FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola202207_cp as d
) ORDER BY s.codcp;
```

Con \copy este resultado se envía a un archivo en el sistema de archivos para posteriormente agregarlo a la migración.

```sql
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
## 6.2 Centros poblados que se agregaron 
Examinando los nuevos de DIVIPOLA 2021:
```sql
SELECT d.codcp, d.departamento, d.municipio, d.centropoblado FROM divipola202207_cp AS d
  WHERE d.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_sip as s
) ORDER BY codcp;
```
Encontramos 19:

|  codcp   | departamento |       municipio        |       centropoblado       |
|----------|--------------|------------------------|---------------------------|
|  5659006 | ANTIOQUIA    | SAN JUAN DE URABÁ      | BALSILLA|
| 18753011 | CAQUETÁ      | SAN VICENTE DEL CAGUÁN | LOS POZOS |                  
| 18753023 | CAQUETÁ      | SAN VICENTE DEL CAGUÁN | LA TUNIA|
| 18753034 | CAQUETÁ      | SAN VICENTE DEL CAGUÁN | VILLA CARMONA|
| 27077034 | CHOCÓ        | BAJO BAUDÓ             | TOCASINA - DUBASA|
| 27372009 | CHOCÓ        | JURADÓ                 | CUPICA|
| 41357006 | HUILA        | ÍQUIRA                 | SAN MIGUEL|
| 50573015 | META         | PUERTO LÓPEZ           | PUEBLO NUEVO - GETSEMANÍ|
| 50686003 | META         | SAN JUANITO            | SAN JOSÉ|
| 52520007 | NARIÑO       | FRANCISCO PIZARRO      | BOCAS DE CURAY|
| 52520015 | NARIÑO       | FRANCISCO PIZARRO      | OLIVO CURAY|
| 52520016 | NARIÑO       | FRANCISCO PIZARRO      | SANDER CURAY|
| 52520017 | NARIÑO       | FRANCISCO PIZARRO      | SOLEDAD CURAY I|
| 52520018 | NARIÑO       | FRANCISCO PIZARRO      | SOLEDAD CURAY II|
| 68575031 | SANTANDER    | PUERTO WILCHES         | INVASIÓN LA INDEPENDENCIA|
| 86571014 | PUTUMAYO     | PUERTO GUZMÁN          | LOS GUADUALES|
| 97001011 | VAUPÉS       | MITÚ                   | MARGEN IZQUIERDO|
| 97001012 | VAUPÉS       | MITÚ                   | 12 DE OCTUBRE|
| 97001013 | VAUPÉS       | MITÚ                   | TAPURUCUARA|


Buscamos entre los ya registrados en sip con el mismo código:
```sql
SELECT d.departamento, d.municipio, d.centropoblado,d.codcp, cla.nombre FROM divipola202207_cp AS d 
  JOIN sip_departamento AS dep ON dep.id_deplocal=d.coddep AND dep.id_pais=170 
  JOIN sip_municipio AS mun ON mun.id_departamento=dep.id AND mun.id_munlocal=d.codmun%1000 
  JOIN sip_clase AS cla ON cla.id_municipio=mun.id AND cla.id_clalocal=d.codcp%1000 
  WHERE d.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_sip as s
  ) ORDER BY d.codcp;
```
Y encontramos 3, uno con nombre idéntico y los otros 2 con leve cambio en el nombre:

| departamento |       municipio        | centro poblado  |  codcp   |        nombre anterior | observación |
|--------------|------------------------|----------------|----------|-----------------------|---|
| CAQUETÁ      | SAN VICENTE DEL CAGUÁN | LOS POZOS      | 18753011 | LOS POZOS |  No está en DIVIPOLA 2018 |
| CAQUETÁ      | SAN VICENTE DEL CAGUÁN | LA TUNIA       | 18753023 | LA TUNIA (CAQUETANIA) | No está en DIVIPOLA 2018 |
| NARIÑO       | FRANCISCO PIZARRO      | BOCAS DE CURAY | 52520007 | BOCA DE CURAY | No está en DIVIPOLA 2018 |


También buscamos entre los ya registrados en sip con código diferente pero en el mismo municipio y con nombre similar pero no obtuvimos registros adicionales:
```sql
SELECT d.codcp, d.departamento, d.municipio, d.centropoblado, cla.nombre 
  FROM divipola202207_cp AS d 
  JOIN sip_departamento AS dep ON dep.id_pais=170 AND dep.id_deplocal=d.coddep 
  JOIN sip_municipio AS mun ON mun.id_departamento=dep.id AND mun.id_munlocal=d.codmun%1000 
  JOIN sip_clase AS cla ON cla.id_municipio=mun.id 
  WHERE d.codcp NOT IN ( 
        SELECT DISTINCT codcp
        FROM divipola_sip as s
  ) 
  AND (soundexesp(cla.nombre)=soundexesp(d.centropoblado) OR 
    cla.nombre LIKE ('%' || d.centropoblado || '%') OR
    d.centropoblado LIKE ('%' || cla.nombre || '%') ) 
  ORDER BY d.codcp;
```

Revisando listados históricos del DIVIPOLA encontramos que los 3 estaban presentes con el mismo código en los DIVIPOLAs del 2008 al 2017 y que los 3 fueron retirado en el DIVIPOLA 2018.  Notamos también que hay 3 centro poblados con los mismos nombres pero en diferente municipio que eliminaron en el DIVIPOLA 2021.  Por lo visto fueron movidos erradamente de municipio desde 2018 hasta mediados de 2020.

Esos 3 se actualizan y se vuelven a habilitar.  Los demás se insertan con ayuda de:
```sql
SELECT 'INSERT INTO sip_clase (id, nombre, id_municipio, id_clalocal, observaciones) ' || 
  ' VALUES (, ''' || d.centropoblado || ''', ' || mun.id || ', ' || (d.codcp%1000)::varchar || ', ''Agregado en DIVIPOLA 2021'')'
  FROM divipola_oficial_2021 AS d 
  JOIN sip_departamento AS dep ON dep.id_deplocal=d.coddep AND dep.id_pais=170
  JOIN sip_municipio AS mun ON mun.id_departamento=dep.id AND mun.id_munlocal=d.codmun%1000 
  WHERE d.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_sip as s
) ORDER BY codcp;
```
 
## 6.3 Diferencias en centro poblados con códigos comunes

Se encuentra 1 diferencia

```sql
SELECT s.sip_idcp, s.codcp, s.centropoblado, d.centropoblado FROM 
  divipola_sip AS s JOIN divipola202207_cp AS d 
  ON s.codcp=d.codcp
  WHERE s.centropoblado != d.centropoblado
  ORDER BY s.codcp
;
```


Pero no se encuentran diferencias

## 6.4 Cambio en tipo de centro poblado

Se encuentra uno introducido con DIVIPOLA 2020 pero que nos había hecho falta cambiar:
```sql
SELECT s.sip_idcp, s.codcp, s.departamento, s.municipio, s.centropoblado, s.tipocp, d.tipocp FROM 
  divipola_sip AS s JOIN divipola_oficial_2021_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.tipocp != UPPER(d.tipocp)
  ORDER BY s.codcp
;
```

| sip_idcp |  codcp   | departamento |     municipio     | centropoblado | tipocp | tipocp  |
|----------|----------|--------------|-------------------|---------------|--------|--------|
|     8117 | 52224001 | NARIÑO       | CUASPUD CARLOSAMA | MACAS         | IPD    | CP |


# 7. Verificación de la migración

Se aplica la migración completa y se vuelven a ejecutar las comparaciones de este documento para asegurar (1) que la cantidad de departamentos, municipios y centros poblados es la misma, (2) que no hay cambio en los códigos y (3) que los cambios en nombres son intencionales, (4) que no hay diferencia en los tipos de centro poblados.

# 8. Cambio a la semilla con datos básicos

Después de ejecutar la migración se hizo con:
```
cd test/dummy
bin/rails sip:vuelcabasicas
cp db/datos-basicas.sql ../../db/
```
