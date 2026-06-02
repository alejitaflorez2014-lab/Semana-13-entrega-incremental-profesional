# 05 - Investigación guiada

La actividad no termina cuando el sitio funciona. Debes investigar para comprender mejor las decisiones técnicas.

## Preguntas de investigación

Respuestas completas:

1. ¿Qué es la validación de formularios?

   Es el proceso de revisar que los datos ingresados cumplan ciertas reglas antes de aceptarlos o guardarlos. Sirve para evitar errores y mejorar la calidad de la información.

2. ¿Qué diferencia hay entre validación HTML y validación con JavaScript?

   La validación HTML usa atributos como `required`, `min`, `max` o `type`, y el navegador hace comprobaciones básicas. La validación con JavaScript permite aplicar reglas más personalizadas, mostrar mensajes propios y controlar mejor el flujo del formulario.

3. ¿Por qué no conviene guardar datos incompletos o duplicados?

   Porque afectan la integridad de los datos. Si se guardan registros incompletos o repetidos, luego es más difícil buscar, analizar o confiar en esa información.

4. ¿Qué es `localStorage` y para qué sirve?

   `localStorage` es un almacenamiento local del navegador que permite guardar datos simples en el equipo del usuario. En este proyecto se usa para conservar los registros aunque la página se recargue.

5. ¿Qué limitaciones tiene `localStorage` frente a una base de datos real?

   Solo guarda información en el navegador de ese usuario, no en un servidor central. No es ideal para muchos usuarios, no ofrece consultas complejas, no tiene seguridad avanzada y depende del dispositivo o navegador.

6. ¿Qué significa experiencia de usuario en un formulario web?

   Significa qué tan claro, fácil, rápido y cómodo es usar el formulario. Incluye que los campos se entiendan, que los errores sean visibles y que el usuario sepa cómo corregirlos.

7. ¿Por qué los mensajes de error deben ser específicos?

   Porque ayudan al usuario a saber exactamente qué campo debe corregir y qué necesita cambiar. Un error genérico confunde más de lo que ayuda.

8. ¿Qué pruebas debe hacer un desarrollador antes de entregar un formulario?

   Debe probar campos vacíos, datos inválidos, duplicados, registros correctos, comportamiento en celular, persistencia de datos, filtros, exportación y mensajes de error.

9. ¿Cómo se puede mejorar la accesibilidad de un formulario?

   Usando etiquetas claras, buen contraste, ayudas de texto, mensajes de error visibles, navegación por teclado, estructura semántica correcta y compatibilidad con lectores de pantalla.

10. ¿Qué mejora harías si este proyecto fuera usado por una comunidad real?

   Agregaría una base de datos real, autenticación de usuarios, control de permisos, respaldo de información y reportes más completos para la comunidad.

---

## Palabras clave para buscar

- HTML form validation
- JavaScript form validation
- UX forms best practices
- localStorage JavaScript
- data integrity
- client-side validation
- accessibility forms
- responsive web design

---

## Producto de investigación

Entrega una respuesta breve de una página o media página donde expliques qué aprendiste y cómo se relaciona con el proyecto.
