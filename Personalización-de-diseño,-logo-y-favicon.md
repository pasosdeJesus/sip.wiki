Un diseño (layout) por omisión para todas las páginas se ubica en ```app/views/layouts/sip/application.html.erb```, incluye soporte para:
* Encabezado fijo, pie de página y espacio para el contenido
* Una imagen de portada que debe ubicar en ```public/images.jpg```
* favicons de diversos tamaños. Desde http://faviconit.com/ podrá generar los necesarios a partir de una imagen al menos de 300x300.  Ubiquelos en el directorio ```public/images``` con los nombres dados por esa página.
* Un titulo que se puede especificar en la sección ```titulo``` y aparecerá como título de la página y al lado izquierdo de la barra de navegación
* Diseño adaptable (responsive) basado en bootstrap, que reubica menus como desplegables en dispositivos móbiles y escala imagen de portada
* Un menú que se puede especificar en la sección ```menu```
* Una guía-rastro (breadcrumb) especificable en la sección ```breadcrumb```
* Un pie de página especificable en la sección ```piedepagina```