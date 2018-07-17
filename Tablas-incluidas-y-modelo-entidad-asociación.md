A continuación se presenta el modelo entidad-asociación de las tablas de sip:
![Modelo Entidad Asociación](https://github.com/pasosdeJesus/sip/raw/master/doc/erd.png)

Esta imagen está en el directorio `doc` de las fuentes. Se generó con graphviz y `rails-erd`. En adJ graphviz puede instalar con:
```sh
pkg_add graphviz
```
Y desde las fuentes de sip, después de ejecutar bundle puede generarse/actualizarse con:
```sh
make erd
```

Podríamos dividir las tablas en grandes bloques así (omitiremos el prefijo ```sip__```):
- Ubicación geográfica: pais, departamento, municipio, clase, tclase (tipo de clase), ubicacion, tsitio (tipo de sitio). Auxiliar: mundep
- Personas y relaciones entre personas: sip_persona, trelacion (tipo de relación entre personas), persona_trelacion
- Control de Acceso: usuario, grupo, grupo_usuario
- Anexos: anexo
- Miscelanea: etiqueta, fuenteprensa y oficina