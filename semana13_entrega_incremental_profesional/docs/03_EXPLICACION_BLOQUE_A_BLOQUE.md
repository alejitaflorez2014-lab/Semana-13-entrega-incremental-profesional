# 03 - Explicación bloque a bloque del proyecto

## 1. `index.html`: estructura del sitio

HTML define los elementos visibles y semánticos de la aplicación. En este proyecto no se usa HTML solamente para “mostrar cosas”, sino para organizar la experiencia del usuario.

### Bloque 1: encabezado

Presenta el nombre de la actividad, el propósito y los accesos rápidos. Sirve para que el estudiante entienda inmediatamente qué va a desarrollar.

### Bloque 2: guía rápida

Incluye los pasos: explorar, ejecutar, comprobar, mejorar y documentar. Esta sección convierte el sitio en una herramienta de aprendizaje, no solo en una aplicación.

### Bloque 3: estadísticas

Muestra información calculada a partir de los registros: total de inscritos, taller con más demanda y edad promedio. Este bloque permite conectar formularios con análisis básico de datos.

### Bloque 4: formulario

Recolecta los datos del usuario. Cada campo tiene:

- `label`: nombre visible del campo.
- `input`, `select` o `textarea`: control donde el usuario escribe o selecciona.
- `small`: ayuda antes del error.
- `p.error-message`: lugar donde JavaScript mostrará el error.

Esta estructura mejora la accesibilidad y la experiencia de usuario.

### Bloque 5: panel de apoyo UX

Explica por qué el formulario está diseñado así. Sirve para que el estudiante relacione diseño con claridad, usabilidad e integridad de datos.

### Bloque 6: zona de pruebas

Permite cargar datos válidos, inválidos y duplicados. También permite ejecutar pruebas automáticas básicas. Esto enseña que el software debe probarse de manera sistemática.

### Bloque 7: tabla de registros

Muestra los datos guardados. Incluye filtros, ordenamiento, edición, eliminación y exportación. Es el paso que convierte el formulario en una aplicación funcional.

### Bloque 8: checklist

Resume lo que se debe cumplir antes de entregar. Ayuda a revisar requisitos funcionales, validación, UX y evidencias.

---

## 2. `styles.css`: diseño, claridad y UX

CSS controla la apariencia visual. En este proyecto, el diseño se organiza con variables y bloques.

### Variables CSS

Están en `:root`. Permiten controlar colores, sombras, bordes y tamaños desde un solo lugar.

Ejemplo:

```css
--primary: #1d4ed8;
--danger: #b42318;
--success: #047857;
```

Esto permite que los colores tengan intención: principal, peligro, éxito, fondo, texto, etc.

### Diseño responsive

Los `@media` ajustan la interfaz para pantallas pequeñas. Esto es fundamental porque un sitio profesional debe funcionar en computador, tableta y celular.

### Estados de error

Las clases `.has-error`, `.alert--error` y `.error-message` permiten mostrar errores de forma visible. Esto mejora la experiencia porque el usuario sabe qué corregir.

---

## 3. `app.js`: lógica de la aplicación

JavaScript controla el comportamiento. Es el archivo más importante para la validación y la integridad de datos.

### `getFormData()`

Lee los datos del formulario y los convierte en un objeto.

Sirve para separar la captura de información de la validación y el guardado.

### `validateRegistration(data)`

Revisa si los datos cumplen reglas:

- Nombre mínimo de 3 caracteres.
- Nombre sin números.
- Edad entre 13 y 100.
- Celular de exactamente 10 dígitos.
- Correo válido.
- Municipio e institución obligatorios.
- Taller y modalidad seleccionados.
- Consentimiento marcado.
- Correo o celular no duplicados.

Esta función protege la integridad de los datos.

### `handleSubmit(event)`

Controla lo que ocurre al enviar el formulario. Primero evita el envío automático, luego valida, muestra errores si existen o guarda si todo está correcto.

### `createRecord(data)` y `updateRecord(data)`

Crean o actualizan registros. Agregan fechas y mantienen los datos organizados.

### `saveRecords()` y `loadRecords()`

Guardan y cargan datos usando `localStorage`. Esto permite que los registros sigan existiendo aunque se recargue la página.

### `renderRecordsTable()`

Dibuja la tabla de registros en pantalla. En aplicaciones web, renderizar significa convertir datos en elementos visibles.

### `exportAsJson()` y `exportAsCsv()`

Permiten descargar los datos. Esto acerca el proyecto a una práctica real de gestión de información.

### `runValidationTests()`

Ejecuta pruebas automáticas básicas sobre las reglas de validación. Ayuda a 
comprobar que los errores principales se detectan.

---

## 4. Qué debes poder explicar al final

Al entregar, estas son las respuestas completas:

1. ¿Qué datos recolecta el formulario?

   Recolecta nombre completo, edad, celular, correo electrónico, municipio o vereda, 
   institución o grupo, taller de interés, modalidad, observaciones y consentimiento.

2. ¿Qué reglas de validación aplica?

   Aplica estas reglas:

   - El nombre debe tener mínimo 3 caracteres y no puede contener números.
   - La edad debe estar entre 13 y 100.
   - El celular debe tener exactamente 10 dígitos.
   - El correo debe tener formato válido.
   - El municipio y la institución no pueden quedar vacíos.
   - El taller y la modalidad deben seleccionarse.
   - Las observaciones no deben superar 180 caracteres.
   - El consentimiento debe estar marcado.

3. ¿Cómo evita datos duplicados?

   Compara el correo y el celular del nuevo registro con los registros ya guardados. 
   Si encuentra coincidencia en cualquiera de esos campos, bloquea el guardado.

4. ¿Dónde se guardan los registros?

   Los registros se guardan en `localStorage` del navegador.

5. ¿Qué mejora incremental realizaste?

   Implementé un contador de caracteres en observaciones, un mensaje más claro 
   cuando no hay resultados en los filtros, exportación de datos visibles con fecha 
   en el nombre del archivo y un botón de modo oscuro con preferencia guardada.

6. ¿Qué pruebas ejecutaste?

   - Envío de formulario vacío.
   - Edad menor a 13.
   - Celular con letras.
   - Correo inválido.
   - Registro válido exitoso.
   - Duplicados por correo y celular.
   - Búsqueda y filtro sin resultados.
   - Exportación JSON y CSV.
   - Activación y cambio del modo oscuro.

7. ¿Cómo mejoraste la experiencia de usuario?

   Mejoré la claridad visual con mensajes específicos, ayudé al usuario a controlar 
   el límite de observaciones, hice más comprensible el estado de los filtros, añadí 
   modo oscuro para comodidad visual y conservé esa preferencia al recargar la 
   página.
