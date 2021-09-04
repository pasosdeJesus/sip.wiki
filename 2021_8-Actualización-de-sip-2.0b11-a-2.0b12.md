Ver novedades en:
<https://github.com/pasosdeJesus/sip/releases/tag/v2.0b12>

Para actualizar:

* Aumentar versión de bootstrap en `package.json` a  `^5.1.0`
* Asegurar que `package.json` tiene `"popper.js": "^2.0.0-next.4"`
* Ejecutar
```
y add @popperjs/core 
```
* Agregar a `app/packs/entrypoints/application.js`
```
import * as bootstrap from 'bootstrap'
```

Detalles de la implementación del cambio:
* Webpacker 6 y Webpack 5:  en https://github.com/pasosdeJesus/sip/issues/62
* Bootstrap 5: 

