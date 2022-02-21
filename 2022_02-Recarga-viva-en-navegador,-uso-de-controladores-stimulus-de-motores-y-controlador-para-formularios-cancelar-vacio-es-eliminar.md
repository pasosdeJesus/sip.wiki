
#  Recarga viva en navegador

# Controladores stimulus de motores disponibles en aplicación

* Dejar los controladores stimulus de motoroes en `app/javascript/controllers`
* En la aplicación donde se vayan a usar, una vez el motor esté en el Gemfile ejecutar
```
bin/rails sip:stimulus_motores
```
Esta es una tarea rake que enlazará los directorios `app/javascript/controllers` de cada motor usado por la aplicación en `app/javascript/controllers` de la aplicación (en un directorio con el nombre del motor) y después ejecutará la tarea stimulus:manifest:udpate que regenerará el archivo `app/javascript/controllers/index.js` referenciando los controladores de la aplicación y de los motores.   Así un controlador del motor sip de nombre mi-controlador se podrá referenicar como sip--mi-controlador.
* esbuild podrá operar con estos siempre que al compilar se use la opción --preserve-symlinks. Por eso si hace falta edit su archivo package.json y cambie la tarea build para agregarla. i.e:
```json
"scripts": {
    "build": "esbuild app/javascript/*.* --preserve-symlinks --bundle --sourcemap --outdir=app/assets/builds"
}
```
o si emplea el API de esbuild añada al objeto pasado al método build:
```
preserveSymlinks: true
```

```
