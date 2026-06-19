# Bitacora de validacion y correccion

Completa esta bitacora con minimo 5 pruebas reales. Cada fila debe corresponder a una accion que realizaste en el proyecto.

| Fecha      | Prueba realizada                                             | Resultado esperado                                                          | Resultado obtenido                                             | Error encontrado                                             | Corrección aplicada                                                                          | Archivo modificado                                   | Evidencia                                  |
| ---------- | ------------------------------------------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------ |
| 18/06/2026 | Ingresar un nombre con menos de 3 caracteres ("An")          | Mostrar mensaje de error y no guardar el registro                           | El sistema mostró el mensaje y bloqueó el envío                | Ninguno, la validación funcionó correctamente                | Se verificó la regla de longitud mínima del nombre                                           | `src/js/validaciones.js`                             | Captura del formulario mostrando el error  |
| 18/06/2026 | Ingresar un correo sin formato válido ("salomegmail.com")    | Mostrar mensaje de correo inválido                                          | El sistema mostró el mensaje y no permitió guardar             | Ninguno                                                      | Se confirmó el funcionamiento de la expresión regular del correo                             | `src/js/validaciones.js`                             | Captura de la validación del correo        |
| 18/06/2026 | Ingresar un teléfono de 7 dígitos                            | El sistema debía exigir exactamente 10 dígitos                              | El sistema aceptó el número de 7 dígitos                       | La validación era insuficiente (`telefonoLimpio.length < 7`) | Se modificó la condición a `telefonoLimpio.length !== 10` y se actualizó el mensaje de error | `src/js/validaciones.js`                             | Captura antes y después de la corrección   |
| 18/06/2026 | Intentar guardar un registro con JSON Server apagado         | Mostrar advertencia de conexión y no cargar datos                           | Apareció una alerta indicando que JSON Server no estaba activo | Ninguno                                                      | Se comprobó el manejo de errores mediante SweetAlert2                                        | `src/js/main.js` y `src/js/api.js`                   | Captura de la alerta de conexión           |
| 18/06/2026 | Guardar un registro válido y verificar la tabla y el gráfico | El registro debía almacenarse, aparecer en la tabla y actualizar el gráfico | El registro se guardó correctamente y el gráfico se actualizó  | Ninguno                                                      | Se verificó la integración entre formulario, API y Chart.js                                  | `src/js/main.js`, `src/js/ui.js`, `src/js/charts.js` | Captura de la tabla, gráfico y JSON Server |


## Preguntas de reflexion

1. Cual fue el error mas importante que encontraste?
    El error más importante fue la validación del teléfono, ya que el sistema aceptaba números desde 7 dígitos cuando el requisito era exigir exactamente 10 dígitos. Esto podía permitir el almacenamiento de información incorrecta en la base de datos.

2. Como comprobaste que la correccion funciono?
    Después de cambiar la condición:
        if (telefonoLimpio.length !== 10)
    se realizaron nuevas pruebas ingresando teléfonos de 7, 8 y 9 dígitos, los cuales fueron rechazados. Luego se ingresó un número de 10 dígitos y el sistema permitió guardar el registro correctamente.

3. Que prueba te parecio mas dificil y por que?
    La prueba de conexión con JSON Server fue la más difícil porque implicó detener el servidor, revisar la consola, identificar el error de conexión y verificar que las alertas de SweetAlert2 aparecieran correctamente.

4. Que aprendiste sobre la importancia de registrar evidencias?
    Aprendí que las evidencias permiten demostrar que las pruebas realmente se realizaron, facilitan la identificación de errores, documentan las correcciones aplicadas y sirven como soporte técnico durante la entrega y exposición del proyecto. Además, ayudan a otros desarrolladores a comprender el proceso de validación y mantenimiento del sistema.
