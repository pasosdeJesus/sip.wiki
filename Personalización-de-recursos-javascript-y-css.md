Los espacios de nombres de los motores aislados dan varias ventajas a la hora e personalizar modelos, controladores y clases pues hay sobrecarga y orden en el llamado, pero en el caso de recursos javascript y CSS no contamos con ellos pues todos los recursos de los motores y la aplicación son cargados y ejecutados cuando se carga la aplicación.

Por esto sip y los motores descendientes no deben agrear eventos al DOM, sino proveer una función que los agregue y que pueda ser llamada desde la aplicación.
