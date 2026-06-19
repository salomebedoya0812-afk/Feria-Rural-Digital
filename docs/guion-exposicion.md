# Guion de exposición técnica

## 1. Saludo e introducción

Buenos días/tardes. Mi nombre es Salomé Bedoya y el proyecto que desarrollé se llama **Feria Rural Digital**.

Este proyecto fue desarrollado como un taller práctico enfocado en la documentación, validación, corrección y exposición técnica de un sistema web.

---

## 2. Objetivo del proyecto

El objetivo del proyecto es crear una aplicación web que permita registrar visitantes interesados en una feria rural, almacenar la información en una base de datos local y mostrar los registros de manera organizada mediante tablas y gráficos.

Este proyecto atiende la necesidad de gestionar la información de los visitantes de forma organizada, validando los datos ingresados y presentando la información de manera visual y fácil de interpretar.

---

## 3. Tecnologías utilizadas

* **HTML:** Se utilizó para crear la estructura de la página web, incluyendo formularios, tablas y secciones de información.

* **CSS:** Se utilizó para diseñar la interfaz, aplicar estilos personalizados y mejorar la apariencia visual y responsive del sistema.

* **JavaScript:** Se utilizó para desarrollar la lógica del proyecto, validar formularios, consumir la API y actualizar dinámicamente la información.

* **Vite:** Se utilizó como entorno de desarrollo para ejecutar el proyecto de manera rápida y eficiente.

* **JSON Server:** Se utilizó para simular una base de datos local y una API REST donde se almacenan los registros de los visitantes.

* **Bootstrap:** Se utilizó para crear un diseño responsive y utilizar componentes visuales predefinidos.

* **SweetAlert2:** Se utilizó para mostrar mensajes de éxito, advertencia y error de una manera más amigable para el usuario.

* **Chart.js:** Se utilizó para generar un gráfico que muestra la cantidad de visitantes según su interés principal.

---

## 4. Demostración funcional

Durante la demostración voy a realizar las siguientes acciones:

1. Abrir el proyecto en el navegador utilizando `npm run start`.
2. Mostrar el formulario de registro de visitantes.
3. Realizar una prueba de validación ingresando datos incorrectos.
4. Ingresar un registro con datos válidos.
5. Mostrar cómo el nuevo registro aparece en la tabla de registros.
6. Abrir la ruta `http://localhost:3001/registros` para verificar que el dato fue almacenado en JSON Server.
7. Mostrar cómo el gráfico de intereses se actualiza automáticamente.

---

## 5. Pruebas realizadas

Las pruebas más importantes realizadas fueron:

* Validación del correo electrónico para impedir formatos incorrectos.
* Validación del teléfono para aceptar únicamente números de exactamente 10 dígitos.
* Verificación del guardado de registros y actualización automática de la tabla y del gráfico.

---

## 6. Errores encontrados y correcciones

Los errores más importantes encontrados fueron:

* La validación del teléfono permitía números desde 7 dígitos. Se corrigió para exigir exactamente 10 dígitos.
* Se mejoró el diseño responsive ajustando tamaños de texto, botones y espaciados para dispositivos móviles.
* Se agregaron atributos `required` en los campos del formulario como una capa adicional de validación.

---

## 7. Evidencias

Las capturas de pantalla se encuentran organizadas en la carpeta `evidencias`, específicamente en las siguientes subcarpetas:

* `evidencias/consola`
* `evidencias/pruebas`
* `evidencias/responsive`
* `evidencias/antes-despues`
* `evidencias/exposicion`

Estas evidencias demuestran el funcionamiento y las pruebas realizadas en el proyecto.

---

## 8. Aprendizaje final

Con este proyecto aprendí que desarrollar software no consiste únicamente en escribir código. También es necesario validar la información, documentar las pruebas realizadas, registrar las correcciones aplicadas y preparar una presentación técnica que permita explicar claramente el funcionamiento del sistema.

Además, comprendí la importancia de la organización del proyecto y del uso de herramientas como JSON Server, Bootstrap y Chart.js para crear aplicaciones más completas y profesionales.

---

## 9. Mejora futura

En una siguiente versión implementaría funciones de edición y eliminación de registros, un sistema de búsqueda y filtrado de visitantes y la conexión con una base de datos real para permitir el uso del sistema en un entorno de producción.
