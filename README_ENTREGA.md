Documentación técnica del proyecto
1. Nombre del proyecto

Feria Rural Digital

2. Descripción general

El proyecto Feria Rural Digital es una aplicación web que permite registrar visitantes interesados en una feria rural. Los usuarios pueden ingresar sus datos mediante un formulario, los cuales se almacenan en una base de datos local simulada con JSON Server. Además, la información registrada se visualiza en una tabla y se representa mediante un gráfico que muestra los intereses de los visitantes.

3. Objetivo del proyecto

El objetivo del proyecto es desarrollar una aplicación web funcional que permita capturar, validar y visualizar información de usuarios de forma organizada. También busca fortalecer habilidades en desarrollo frontend, validación de formularios, consumo de APIs simuladas y generación de gráficos dinámicos.

4. Tecnologías utilizadas
Tecnología	Uso dentro del proyecto
HTML	Estructura principal de la página web
CSS	Diseño visual y estilos personalizados
JavaScript	Lógica del sistema, validaciones y consumo de API
Vite	Entorno de desarrollo para ejecutar el proyecto rápidamente
JSON Server	Simulación de base de datos y API REST
Bootstrap	Diseño responsive y componentes visuales
SweetAlert2	Alertas interactivas y mensajes al usuario
Chart.js	Generación de gráficos dinámicos
5. Instalación
npm install
6. Ejecución
npm run start
7. Estructura de carpetas
Archivo o carpeta	Función
index.html	Estructura principal de la aplicación web
src/css/styles.css	Estilos personalizados del proyecto
src/js/main.js	Punto de entrada y control principal de la aplicación
src/js/api.js	Comunicación con JSON Server (GET y POST)
src/js/validaciones.js	Validación de datos del formulario
db.json	Base de datos local simulada
docs/	Documentación técnica, pruebas y guías del proyecto
evidencias/	Capturas de pantalla del funcionamiento del sistema
8. Funcionalidades principales
Registro de visitantes mediante formulario web.
Validación de datos antes de guardar la información.
Almacenamiento de registros en JSON Server.
Visualización de registros en una tabla dinámica.
Generación de gráfico de intereses actualizado automáticamente.
9. Validaciones implementadas
Campo	Validación aplicada
Nombre	Mínimo 3 caracteres
Correo	Formato de correo válido
Teléfono	Exactamente 10 dígitos
Interés	Selección obligatoria
Comentario	Mínimo 15 caracteres
10. Pruebas realizadas
Prueba	Resultado
Envío de formulario vacío	Bloqueado por validaciones
Registro válido	Guardado correctamente en JSON Server
Teléfono incorrecto	Error mostrado correctamente
Actualización de tabla	Se actualiza automáticamente
Visualización del gráfico	Se actualiza con nuevos datos
11. Errores encontrados y correcciones aplicadas
Error encontrado	Corrección aplicada	Archivo modificado
Validación de teléfono permitía menos de 10 dígitos	Se cambió a validación estricta de 10 dígitos	src/js/validaciones.js
Diseño poco adaptable en móviles	Se mejoró el responsive con media queries	src/css/styles.css
Falta de validación visual HTML	Se agregaron atributos required	index.html
12. Evidencias
Evidencia	Ubicación
Proyecto funcionando	evidencias/pruebas
Consola sin errores	evidencias/consola
Formulario validando	evidencias/pruebas
Registro en JSON Server	evidencias/pruebas
Vista responsive	evidencias/responsive
13. Conclusiones

Con este proyecto aprendí a desarrollar una aplicación web completa utilizando herramientas modernas como Vite, JSON Server y Chart.js. También reforcé mis conocimientos en validación de formularios, consumo de APIs simuladas y diseño responsive.

Además, comprendí la importancia de documentar el proceso de desarrollo, realizar pruebas y registrar evidencias para demostrar el funcionamiento correcto del sistema. Como mejora futura, implementaría funciones de edición y eliminación de registros, así como una base de datos real para un entorno de producción.