A continuación se presenta el modelo entidad-asociación de las tablas de sip:
![Modelo Entidad Asociación](https://github.com/pasosdeJesus/sip/raw/master/doc/erd.png)

Esta imagen está en el directorio doc de las fuentes, se generó con 
```sh
make erd
```
Y con graphviz que en adJ se instala con  ```pkg_add graphviz```


Podríamos dividir las tablas en grandes bloques así (omitiremos el prefijo ```sip__```):
- Ubicación geográfica: pais, departamento, municipio, clase, tclase (tipo de clase), ubicacion, tsitio (tipo de sitio). Auxiliar: mundep
- Personas: sip_persona, trelacion (tipo de relación entre personas), persona_trelacion
- Control de Acceso: usuario, grupo, grupo_usuario
- Anexos: anexo
- Otros: etiqueta, fuenteprensa y oficina