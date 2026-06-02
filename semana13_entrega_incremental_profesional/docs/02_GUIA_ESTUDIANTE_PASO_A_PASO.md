# 02 - Guía del estudiante paso a paso

## Propósito de la actividad

Realizar una **entrega incremental** de un sitio web. Esto significa que tomarás una versión funcional del proyecto, la analizarás, la probarás y le agregarás una mejora demostrable.

La entrega debe evidenciar que sabes ejecutar y adaptar código, modificar fragmentos, realizar pruebas, corregir errores y explicar técnicamente lo que hiciste.

---

## Paso 1: Abrir el proyecto en VS Code

1. Descomprime el ZIP.
2. Abre VS Code.
3. Selecciona **File > Open Folder**.
4. Elige la carpeta `semana13_entrega_incremental_profesional`.
5. Verifica que se vean los archivos `index.html`, `css/styles.css` y `js/app.js`.

Evidencia sugerida: captura de la carpeta abierta en VS Code.

---

## Paso 2: Ejecutar el proyecto

Opción recomendada:

1. Instala la extensión **Live Server**.
2. Clic derecho sobre `index.html`.
3. Selecciona **Open with Live Server**.
4. Revisa que el sitio abra en el navegador.

Evidencia sugerida: captura del sitio funcionando.

---

## Paso 3: Probar el formulario sin modificarlo

Realiza estas pruebas iniciales:

| Prueba | Qué debes observar |
|---|---|
| Enviar formulario vacío | Deben aparecer mensajes de error. |
| Escribir edad menor a 13 | Debe impedir el registro. |
| Escribir celular con letras | Debe impedir el registro. |
| Escribir correo inválido | Debe mostrar error. |
| Registrar datos correctos | Debe guardar y mostrar en la tabla. |
| Registrar correo o celular repetido | Debe bloquear el duplicado. |

Evidencia sugerida: capturas de errores y registro exitoso.

---

## Paso 4: Revisar el código por bloques

### En `index.html`

Busca estas partes:

- Encabezado del proyecto.
- Guía rápida de trabajo.
- Formulario de inscripción.
- Zona de pruebas.
- Tabla de registros.
- Checklist de entrega.

Pregúntate: ¿qué parte de la página se encarga de recolectar datos?, ¿qué parte muestra resultados?, ¿qué parte ayuda al estudiante a entender el proceso?

Respuesta:

- La parte que recolecta datos es el formulario de inscripción.
- La parte que muestra resultados es la tabla de registros y el panel de estadísticas.
- La parte que ayuda al estudiante a entender el proceso es la guía rápida, el panel de apoyo UX y la sección de checklist.

### En `styles.css`

Busca estos bloques:

- Variables de color.
- Encabezado.
- Botones.
- Formulario.
- Tabla.
- Responsive.

Pregúntate: ¿cómo ayuda el diseño a que el usuario entienda el formulario?

Respuesta:

El diseño ayuda porque organiza la información por bloques, usa títulos claros, 
separa cada campo con suficiente espacio, muestra mensajes de ayuda antes del error 
y resalta visualmente los estados de éxito y error. Además, la versión responsive 
permite que el formulario se lea bien en celular y en computador.

### En `app.js`

Busca estas funciones:

- `getFormData()`
- `validateRegistration()`
- `handleSubmit()`
- `createRecord()`
- `saveRecords()`
- `renderRecordsTable()`
- `runValidationTests()`

Pregúntate: ¿cuál función valida?, ¿cuál guarda?, ¿cuál muestra datos?, ¿cuál prueba el sistema?

Respuesta:

- `validateRegistration()` valida los datos.
- `saveRecords()` guarda los datos en `localStorage`.
- `renderRecordsTable()` muestra los datos en pantalla.
- `runValidationTests()` prueba el sistema de validación.
- `handleSubmit()` coordina el envío, decide si guardar o mostrar errores y conecta 
todo el flujo.

---

## Paso 5: Realizar una mejora incremental

Debes implementar mínimo una mejora. Elige una opción:

### Opción A: mejora de validación

Agregar una regla nueva. Ejemplos:

- El nombre no debe contener números.
- El correo debe terminar en `.com`, `.edu.co` o `.co`.
- La observación no debe contener menos de 10 caracteres si se diligencia.

### Opción B: mejora de interfaz UX

Mejorar la experiencia del usuario. Ejemplos:

- Cambiar el color de los mensajes de éxito.
- Agregar una instrucción más clara antes del formulario.
- Mejorar el diseño de la tabla en celular.

### Opción C: mejora de datos

Agregar una característica relacionada con gestión de información. Ejemplos:

- Agregar un nuevo campo: “responsable” o “jornada”.
- Crear un nuevo filtro por modalidad.
- Mostrar una nueva estadística.

---

## Paso 6: Probar después de modificar

Después de cambiar el código, repite las pruebas iniciales. No basta con decir “funciona”. Debes demostrarlo con evidencias.

Completa el archivo:

`evidencias/matriz_pruebas.md`

---

## Paso 7: Documentar los cambios

Completa:

- `evidencias/checklist_requisitos.md`
- `evidencias/bitacora_cambios.md`
- `evidencias/informe_final.md`

---

## Paso 8: Preparar entrega

La carpeta final debe incluir:

- Código completo.
- Evidencias diligenciadas.
- Capturas de pantalla.
- Informe final.

Comprime la carpeta en `.zip` y entrégala en Moodle.
