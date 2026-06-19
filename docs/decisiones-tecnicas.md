# Decisiones técnicas del proyecto

## 1. Tecnologías usadas

| Tecnología  | ¿Por qué se usó?                                                                                                 | ¿Qué aporta al proyecto?                                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Vite        | Se utilizó porque permite crear y ejecutar proyectos web modernos de forma rápida y sencilla.                    | Facilita el desarrollo, ofrece recarga automática de cambios y mejora el rendimiento durante la programación.                 |
| JSON Server | Se utilizó para simular una base de datos y una API REST sin necesidad de un servidor real.                      | Permite guardar, consultar y administrar los registros de visitantes de manera sencilla durante las pruebas del proyecto.     |
| Bootstrap   | Se utilizó para diseñar la interfaz de manera rápida y responsive.                                               | Proporciona componentes y estilos predefinidos que mejoran la apariencia y la adaptación a diferentes dispositivos.           |
| SweetAlert2 | Se utilizó para mostrar mensajes de alerta más claros y atractivos que las ventanas tradicionales del navegador. | Mejora la experiencia del usuario al presentar mensajes de éxito, advertencia y error de forma más amigable.                  |
| Chart.js    | Se utilizó para representar gráficamente la información de los registros almacenados.                            | Permite visualizar de manera dinámica la cantidad de visitantes según sus intereses y facilita el análisis de la información. |

## 2. Estructura del proyecto

Separar HTML, CSS, JavaScript, documentos y evidencias permite mantener una mejor organización del proyecto. El archivo HTML se encarga de la estructura de la página, CSS controla el diseño y la presentación, mientras que JavaScript administra la lógica y la interacción con la base de datos. Además, los documentos y las evidencias facilitan la comprensión, el mantenimiento y la presentación del proyecto, permitiendo que otros desarrolladores puedan entender y ejecutar la aplicación de manera más sencilla.

## 3. Validaciones

Las validaciones son importantes porque evitan que se almacenen datos incorrectos o incompletos en el sistema. También mejoran la experiencia del usuario al indicar oportunamente los errores encontrados. En este proyecto se validó la longitud mínima del nombre y del comentario, el formato del correo electrónico, la selección del interés principal y que el teléfono tuviera exactamente 10 dígitos antes de guardar la información.

## 4. Evidencias

Las capturas de pantalla permiten demostrar que las pruebas fueron realizadas y que las funcionalidades del sistema operan correctamente. Las evidencias sirven como soporte del proceso de desarrollo, muestran las correcciones aplicadas y facilitan la explicación del proyecto durante la entrega y la exposición técnica.

## 5. Mejoras realizadas

Las mejoras más importantes aplicadas en el proyecto fueron:

* Se corrigió la validación del teléfono para exigir exactamente 10 dígitos.
* Se agregaron atributos `required` en los campos del formulario como una capa adicional de validación.
* Se mejoró el diseño responsive para dispositivos móviles ajustando tamaños de texto, botones y espaciados.
* Se verificó el manejo de errores de conexión con JSON Server mediante alertas de SweetAlert2.
* Se realizaron pruebas de guardado, actualización de la tabla y actualización del gráfico de intereses para garantizar el correcto funcionamiento de la aplicación.
