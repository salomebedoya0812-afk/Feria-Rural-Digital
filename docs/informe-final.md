# Informe final de entrega

## 1. Datos generales

* Nombre del estudiante: Salomé Bedoya Arenas
* Grupo: Jornada noche
* Fecha: 18 de junio de 2026
* Nombre del proyecto: Feria Rural Digital

---

## 2. Resumen del trabajo realizado

Durante el desarrollo del taller se ejecutó el proyecto web en Visual Studio Code utilizando Vite y JSON Server. Se revisó el funcionamiento del formulario de registro de visitantes, las validaciones, el almacenamiento de datos en la base de datos local, la actualización de la tabla de registros y la generación del gráfico de intereses.

Además, se realizaron pruebas funcionales, se documentaron los resultados obtenidos, se registraron evidencias mediante capturas de pantalla y se aplicaron mejoras al proyecto, especialmente en la validación del teléfono y en el diseño responsive para dispositivos móviles.

---

## 3. Funcionalidades revisadas

| Funcionalidad           | Estado    | Observación                                                                                                           |
| ----------------------- | --------- | --------------------------------------------------------------------------------------------------------------------- |
| Formulario de registro  | Funcional | Se validan correctamente los campos antes de guardar la información.                                                  |
| Guardado en JSON Server | Funcional | Los registros se almacenan correctamente en `db.json` mediante la ruta `/registros`.                                  |
| Tabla de registros      | Funcional | La tabla se actualiza automáticamente después de guardar un nuevo registro.                                           |
| Gráfico de intereses    | Funcional | El gráfico se actualiza de forma dinámica con la información almacenada.                                              |
| Diseño responsive       | Funcional | Se realizaron ajustes de espaciado, botones y tamaños de texto para mejorar la visualización en dispositivos móviles. |

---

## 4. Correcciones aplicadas

Las principales correcciones realizadas fueron:

* Se modificó la validación del teléfono para exigir exactamente 10 dígitos.
* Se agregaron atributos `required` en los campos del formulario como una capa adicional de validación.
* Se mejoró el diseño responsive mediante ajustes de espaciados, tamaños de texto y botones en pantallas pequeñas.
* Se verificó el manejo de errores de conexión con JSON Server utilizando mensajes de SweetAlert2.
* Se realizaron pruebas de carga, almacenamiento y visualización de datos para garantizar el correcto funcionamiento del sistema.

---

## 5. Evidencias entregadas

Las capturas incluidas en la entrega fueron:

1. Proyecto ejecutándose en el navegador.
2. Consola del navegador sin errores críticos.
3. Validaciones del formulario mostrando mensajes de error.
4. Registro almacenado en `http://localhost:3001/registros`.
5. Tabla de registros actualizada.
6. Gráfico de intereses actualizado.
7. Vista responsive en dispositivo móvil.
8. Capturas del antes y después de las correcciones realizadas.

---

## 6. Conclusiones

Con este taller aprendí que el desarrollo de software no consiste únicamente en programar, sino también en validar la información, documentar el proceso, registrar las pruebas realizadas y preparar evidencias que demuestren el funcionamiento del sistema.

Asimismo, comprendí la importancia de utilizar herramientas como Vite, JSON Server, Bootstrap, SweetAlert2 y Chart.js para construir aplicaciones web más organizadas, funcionales y fáciles de mantener.

Como mejora futura implementaría funcionalidades de edición y eliminación de registros, un sistema de búsqueda y filtrado de información y la conexión con una base de datos real para ampliar las capacidades del proyecto.
