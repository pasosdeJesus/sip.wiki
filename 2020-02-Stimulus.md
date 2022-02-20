En el HTML el "área" donde operará un controlador (su alcance del inglés scope)
debe marcarse con `data-controller="__nombre-controlador__"`

lo que el controlador afecta estaría inscrito a esa área bien con:

1. target - para marcar elementos cuyo valor podría leerse o escribirse
2. elementos que generan eventos 

En el controlador pueden definirse:

* Estado con valores que se prefieren en el HTML:
  static values = { index: { type: Number, default: 2 } }
* Lista de objetivos:
  static targets = [ "nombre" ]
* Lista de clases para afectar apariencia mediante CSS:
  static classes = [ 'soportado' ]

