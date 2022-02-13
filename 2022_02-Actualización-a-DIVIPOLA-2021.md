Si ha desarrollado un motor o una aplicación sobre sip, para realizar esta actualización en la base de datos de su aplicación
basta que actualice gemas y que corra migraciones:
```
bundle update; bundle
bin/rails db:migrate
```

En este documento, describimos a nivel técnico como se realizó la actualización del DIVIPOLA 2020 al DIVIPOLA 2021 en el motor [sip](<https://github.com/pasosdeJesus/sip/>) --motor para Ruby on Rails que facilita el desarrollo de sistemas de información.

Si no está interesado en los detalles técnicos sino en los cambios del DIVIPOLA 2020 a DIVIPOLA 2021 puede consultar un resumen ejecutivo en  
<https://github.com/pasosdeJesus/sip/wiki/2022_02 Resumen-ejecutivo-de-la-actualizaci%C3%B3n-a-DIVIPOLA-2021>

En sip la actualización del DIVIPOLA se concreta en:
1. Una migración que hace las modificaciones a la base de datos de aplicaciones y motores existentes basados en sip:<https://github.com/pasosdeJesus/sip/blob/main/db/migrate/>
2. Cambio a la semilla con datos básicos que puede verse en [esta contribución](https://github.com/pasosdeJesus/sip/commit/).

La edición 2021 del DIVIPOLA respecto al 2020 tuvo menos cambios y más simples que los de la edición 2020 respecto al 2019 (ver <https://github.com/pasosdeJesus/sip/wiki/2021_12-Actualizaci%C3%B3n-a-DIVIPOLA-2020> ).

# 1. Fuente de datos

Dado que el geoportal DANE ha estado fuera de servicio desde finales de 2021, se empleó un DIVIPOLA de Diciembre de 2021 suministrado por el DANE en respuesta a derecho de petición de Diciembre.2021 y disponible en <https://gitlab.com/pasosdeJesus/division-politica/-/blob/main/Colombia/2020/correcciones/Derecho_de_peticion_correcciones_Veredal_2020.pdf>

Se trata de 33 departamentos (son 32 pero el DIVIPOLA incluye a Bogotá D.C. como departamento), 1121 municipios (son 1101 pero el DIVIPOLA cuenta como municipios 20 áreas no municipalizadas y la Isla de San Andrés) y 7884 centros poblados (xx centros poblados menos que en el DIVIPOLA 2019).

Se trata de un listado de centros poblados, cada uno con código, departamento, municpio y tipo de centro poblado 
--son 1103 con tipo CM (Cabecera Municipal) y 6781 con tipo CP (Centro Poblado).

# 2. Preparación de datos
 
Ya el DANE nos aclaró, en respuesta a derecho de petición (ver https://github.com/pasosdeJesus/sip/blob/datos2020/geografia/respuesta_derecho_de_peticion_DIVIPOLA/20202400198471%20-%20CARLOS%20DURAN%20-%20Posibles%20errores%20en%20DIVIPOLA%20vigente%20y%202019.pdf),  el uso de paréntesis y de guiónes en diversos nombres de centros poblados y municipios: los guiones suelen indicar nombres alternativos empleados por moradores y los paréntesis puede contener nombres antiguos o referencias para distinguir la ubicación de otras.  Lo consignamos aquí porque no hemos visto una publicación del DANE donde se aclare esto.

La hoja de centros poblados se convirtió a CSV, se eliminaron filas sin datos y se renombraron las columnas a: `cod_departamento`, `departamento`, `cod_municipio`, `municipio`, `cod_centropoblado`, `centropoblado`	y `tipo_centropoblado`.  Notamos que la conversión (con LibreOffice 7) dejó como enteros (sin los ceros iniciales) las columnas con código.

# 2.1. Búsqueda de errores comunes 

Buscamos errores análogos a unos reportados anteriormente (ver http://bit.ly/2OwFi9M y <https://gitlab.com/pasosdeJesus/division-politica/-/blob/main/Colombia/2019/correcciones/Derecho_de_peticion_correcciones_DIVIPOLA_2019.pdf>), pero evidenciamos que ya fueron corregidos: 
* Espacios faltantes o sobrantes antes y después de paréntesis. Sin problema.
* Espacios faltantes o sobrantes antes y después de guion. Sin problema.
* Consistencia plural. `[^A-Z]EL [ A-Z]*S[^A-Z]`, `[^A-Z]LA [^,]*S[^A-Z]`, `[^A-Z]LAS [^,]*[^S],` `[^A-Z]LOS [^,]*[^S],`. 
* Punto final sobrante. Sin problema

El CSV resultante se ha dejado en <https://gitlab.com/pasosdeJesus/division-politica/-/blob/main/Colombia/2021/DIVIPOLA_DANE_2021.csv>


# 3. Importación a base de datos de sip sobre PostgreSQL

El CSV se importó a una base de datos de sip así:

```sql
CREATE TABLE divipola_oficial_2021 (
        coddep integer,
        departamento VARCHAR(512) COLLATE es_co_utf_8,
        codmun integer,
        municipio VARCHAR(512) COLLATE es_co_utf_8,
        codcp integer,
        centropoblado VARCHAR(512) COLLATE es_co_utf_8,
        tipocp VARCHAR(6)
);

COPY divipola_oficial_2021 FROM '/tmp/DIVIPOLA_DANE_2021.csv' DELIMITER ',' CSV HEADER;
```
Que da una cuenta de 7845 registros.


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

Esta daba una cuenta de 7884 registros correspondientes a los vigentes en 2020.


# 4. Comparación de departamentos con los de sip

En ambos se contaron 33 departamentos:
```sql
SELECT COUNT(DISTINCT coddep) FROM divipola_oficial_2021;
SELECT COUNT(DISTINCT coddep) FROM divipola_sip;
```

Se constató que los códigos eran iguales:
```sql
SELECT s.coddep FROM divipola_sip AS s 
  WHERE s.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_oficial_2021 as d);

SELECT d.coddep FROM divipola_oficial_2021 AS d   
  WHERE d.coddep NOT IN (SELECT DISTINCT coddep FROM divipola_sip as s);
```

Se compararon nombres y resultaron todos iguales:
```sql
SELECT DISTINCT s.coddep,s.departamento,d.departamento FROM divipola_sip AS s 
  JOIN divipola_oficial_2021 as d
  ON s.coddep=d.coddep
  WHERE s.departamento<>d.departamento
;
```

# 5. Comparación de municipios con los de sip

Se contaron 1121 municipios en ambos:
```sql
SELECT COUNT(DISTINCT codmun) FROM divipola_oficial_2021 ;
SELECT COUNT(DISTINCT codmun) FROM divipola_sip;
```

Se compararon códigos sin encontrar diferencias:
```sql
SELECT DISTINCT s.codmun FROM divipola_sip AS s
  WHERE s.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_oficial_2021 as d
);

SELECT DISTINCT d.codmun FROM divipola_oficial_2021 AS d
  WHERE d.codmun NOT IN (
        SELECT DISTINCT codmun
        FROM divipola_sip as s
);
```

Se buscaron diferencias en nombres
```sql
SELECT DISTINCT s.codmun,s.municipio,d.municipio FROM divipola_sip AS s
  JOIN divipola_oficial_2021 as d
  ON s.codmun=d.codmun
  WHERE s.municipio<>d.municipio
;
```
Se encontró 1 diferencia:

|codmun |    sip 2021     |      divipola 2021  | sip 2022 |
|-------|-----------------|---------------------|------|
| 50683 | SAN JUAN DE ARAMA | SAN JUANITO | SAN JUANITO | 

# 6. Comparación de centros poblados con los de sip

- En sip se cuentan 7884
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_sip;
```

- Divipola 2021  cuenta 7845
```sql
SELECT COUNT(DISTINCT codcp) FROM divipola_oficial_2021 ;
```

## 6.1 Centros poblados que se sacaron de DIVIPOLA 2021 respecto a los que tenía sip

Ubicamos los que están en sip pero no en DIVIPOLA 2021:
```sql
SELECT s.codcp, s.centropoblado FROM divipola_sip AS s
  WHERE s.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_oficial_2021 as d
) ORDER BY 1;
```
Dan 58 registros:

|  codcp   |  departamento   |       municipio       |     centropoblado      |
|----------+-----------------+-----------------------+------------------------|
|  5001012 | ANTIOQUIA       | MEDELLÍN              | LA LOMA|
|  5040003 | ANTIOQUIA       | ANORÍ                 | MONTEFRÍO|
|  5045007 | ANTIOQUIA       | APARTADÓ              | LOS NARANJALES|
|  5045008 | ANTIOQUIA       | APARTADÓ              | VIJAGUAL|
|  5154025 | ANTIOQUIA       | CAUCASIA              | CAMPO ALEGRE|
|  5543001 | ANTIOQUIA       | PEQUE                 | BARBACOAS|
|  5656006 | ANTIOQUIA       | SAN JERÓNIMO          | MESTIZAL|
|  5656007 | ANTIOQUIA       | SAN JERÓNIMO          | POLEAL|
|  5656011 | ANTIOQUIA       | SAN JERÓNIMO          | EL POMAR|
|  5660006 | ANTIOQUIA       | SAN LUIS              | EL PRODIGIO|
|  5736004 | ANTIOQUIA       | SEGOVIA               | EL CENIZO|
|  5736005 | ANTIOQUIA       | SEGOVIA               | EL CRISTO|
|  5736007 | ANTIOQUIA       | SEGOVIA               | LA CALIENTE|
| 13160008 | BOLÍVAR         | CANTAGALLO            | LA ESPERANZA|
| 13160013 | BOLÍVAR         | CANTAGALLO            | LEJANÍAS|
| 13160020 | BOLÍVAR         | CANTAGALLO            | YANACUÉ|
| 19573005 | CAUCA           | PUERTO TEJADA         | PERICO NEGRO|
| 19701005 | CAUCA           | SANTA ROSA            | SANTA MARTHA|
| 19701015 | CAUCA           | SANTA ROSA            | SECTOR MANDIYACO|
| 20001033 | CESAR           | VALLEDUPAR            | VERACRUZ|
| 23417011 | CÓRDOBA         | LORICA                | SAN ANTERITO|
|25307001 | CUNDINAMARCA    | GIRARDOT              | SAN LORENZO|
| 25785011 | CUNDINAMARCA    | TABIO                 | LOURDES|
| 25839009 | CUNDINAMARCA    | UBALÁ                 | SOYA|
| 27025015 | CHOCÓ           | ALTO BAUDÓ            | DOCACINA|
| 27050004 | CHOCÓ           | ATRATO                | REAL DE TANANDÓ|
| 27075001 | CHOCÓ           | BAHÍA SOLANO          | CUPICA|
| 27150008 | CHOCÓ           | CARMEN DEL DARIÉN     | APARTADÓ BUENA VISTA|
| 27413003 | CHOCÓ           | LLORÓ                 | LA VUELTA|
| 27413010 | CHOCÓ           | LLORÓ                 | OGODÓ
| 41078010 | HUILA           | BARAYA                | LA UNIÓN
| 41078011 | HUILA           | BARAYA                | TURQUESTÁN
| 41396003 | HUILA           | LA PLATA              | MOSCOPÁN
| 47555022 | MAGDALENA       | PLATO                 | LAS PLANADAS
| 50001028 | META            | VILLAVICENCIO         | PARCELAS DEL PROGRESO
| 50001031 | META            | VILLAVICENCIO         | SAN CARLOS|
| 50245006 | META            | EL CALVARIO           | SAN JOSE|
| 50350002 | META            | LA MACARENA           | LOS POZOS|
| 50350011 | META            | LA MACARENA           | LA TUNIA|
| 50350016 | META            | LA MACARENA           | VILLA CARDONA|
| 50711001 | META            | VISTAHERMOSA          | CAMPO ALEGRE|
| 52405005 | NARIÑO          | LEIVA                 | NARIÑO|
| 52405013 | NARIÑO          | LEIVA                 | FLORIDA BAJA|
| 52560011 | NARIÑO          | POTOSÍ                | CUASPUD NUCLEO|
|52573001 | NARIÑO          | PUERRES               | EL PÁRAMO|
| 52621013 | NARIÑO          | ROBERTO PAYÁN         | PALOSECO|
| 52683008 | NARIÑO          | SANDONÁ               | BOHÓRQUEZ|
| 52683019 | NARIÑO          | SANDONÁ               | LA REGADERA|
| 52835055 | NARIÑO          | SAN ANDRÉS DE TUMACO  | BOCAS DE CURAY|
| 52835206 | NARIÑO          | SAN ANDRÉS DE TUMACO  | OLIVO CURAY|
| 52835220 | NARIÑO          | SAN ANDRÉS DE TUMACO  | SANDER CURAY|
| 52835222 | NARIÑO          | SAN ANDRÉS DE TUMACO  | SOLEDAD CURAY I|
| 52835223 | NARIÑO          | SAN ANDRÉS DE TUMACO  | SOLEDAD CURAY II|
| 70523002 | SUCRE           | PALMITO               | GUAIMARAL|
| 76109094 | VALLE DEL CAUCA | BUENAVENTURA          | KATANGA|
| 76823003 | VALLE DEL CAUCA | TORO                  | LA PRADERA|
| 85139006 | CASANARE        | MANÍ                  | SAN JOAQUÍN DE GARIBAY |
| 95001011 | GUAVIARE        | SAN JOSÉ DEL GUAVIARE | PUERTO OSPINA |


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
## 6.2 Centros poblados que se agregaron 
Examinando los nuevos de DIVIPOLA 2020:
```sql
SELECT d.codcp, d.centropoblado FROM divipola_oficial_2020 AS d
  WHERE d.codcp NOT IN (
        SELECT DISTINCT codcp
        FROM divipola_sip as s
) ORDER BY codcp;
```
Encontramos 4:

| coddep | Departamento | codmun | Municipio | codcp | Centro Poblado | 
-------------|----------|-------------|---------------------------|----------|---------------|
|          19 | CAUCA    |         142 | CALOTO                    | 19142051 | MORALES       |
|          23 | CÓRDOBA  |         586 | PURÍSIMA DE LA CONCEPCIÓN | 23586007 | CERROPETRONA  |
|          52 | NARIÑO   |         224 | CUASPUD CARLOSAMA         | 52224001 | MACAS         |
|          95 | GUAVIARE |           1 | SAN JOSÉ DEL GUAVIARE     | 95001046 | LA CATALINA   |

De estos, ya estaban en sip MORALES Y MACAS con  códigos internos 2197 y 8117. Sus códigos DIVIPOLA son los mismos y según el comentario fueron deshabilitados por el DIVIPOLA 2018.

## 6.3 Diferencias en centro poblados con códigos comunes

Se encuentran 5 diferencias

```sql
SELECT s.sip_idcp, s.codcp, s.centropoblado, d.centropoblado FROM 
  divipola_sip AS s JOIN divipola_oficial_2020 AS d 
  ON s.codcp=d.codcp
  WHERE s.centropoblado != d.centropoblado
  ORDER BY s.codcp
;
```


|Código  	| sip2020	| Divipola2020 |
|---------------|-----------------------|----------------|
| 5129006 |   LA PRIMAVERA| LA PRIMAVERA SANTA CRUZ |
| 13468000 | SANTA CRUZ DE MOMPÓX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO | SANTA CRUZ DE MOMPOX, DISTRITO ESPECIAL, TURÍSTICO, CULTURAL E HISTÓRICO |
| 68081000| BARRANCABERMEJA | BARRANCABERMEJA, DISTRITO ESPECIAL, PORTUARIO, BIODIVERSO, INDUSTRIAL Y TURÍSTICO |
| 76109102 | LOS LIMONES | LIMONES |
| 94343005 | PUERTO ZANCUDO* | PUERTO ZANCUDO |


Se revisaron y se actualizan en sip.


## 6.4 Cambio en tipo de centro poblado

No se encuentran diferencias:
```sql
SELECT s.sip_idcp, s.codcp, s.tipocp, d.tipocp FROM 
  divipola_sip AS s JOIN divipola_oficial_2019_corregido AS d 
  ON s.codcp=d.codcp
  WHERE s.tipocp != UPPER(d.tipocp)
  ORDER BY s.codcp
;
```

# 7. Verificación de la migración

Se aplica la migración completa y se vuelven a ejecutar las comparaciones de este documento para asegurar (1) que la cantidad de departamentos, municipios y centros poblados es la misma, (2) que no hay cambio en los códigos y (3) que los cambios en nombres son intencionales, (4) que no hay diferencia en los tipos de centro poblados.

# 8. Cambio a la semilla con datos básicos

Después de ejecutar la migración se hizo con:
```
cd test/dummy
bin/rails sip:vuelcabasicas
cp db/datos-basicas.sql ../../db/
```
