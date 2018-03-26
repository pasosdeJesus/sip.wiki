
Es bastante flexible, pues se basa en cancancan (ver {1}):

* La acción más amplia es :manage que cubre cualquier otra acción (aunque debe usarse con cuidado en caso de restringir una regla como se explica en {1}).
* Las acciones mínimas son CRUD: :create, :read, :updated y :destroy  
* Además de las 4 hay significado para otras 3 correspondientes a los controladores típicos de rails: :index, :show y :new (las cuales por omisión son alias en cancancan).
* Pueden definirse otras acciones como es típico en cancancan
* Los controladores y vistas por omisión usarán las acciones definidas de acuerdo a la autorización que se tenga así:
  * index:  
      * limitará los registros a presentar a los autorizados (usando accessible_by(current_ability)) o si hay autorización para la acción :index
      * Presentará botón de "Nuevo" si hay autorización :new para la clase
      * En cada registro: (1) si se presenta el campo id, será un enlace siempre que haya autorización :show de lo contrarió será una cadena, (2) se presenta el botón "Editar" entre las acciones siempre que hay autorización :edit, (3) se presenta el botón "Eliminar" entre las acciones siempre que haya autorización :destroy
   * show: (1) se presenta el botón "Editar" entre las acciones siempre que hay autorización :edit, (3) se presenta el botón "Eliminar" entre las acciones siempre que haya autorización :destroy


# Referencias
* {1} https://github.com/CanCanCommunity/cancancan/wiki/Authorizing-controller-actions