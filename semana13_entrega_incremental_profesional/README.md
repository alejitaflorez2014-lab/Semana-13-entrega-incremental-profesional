# Semana 13 - Entrega incremental del proyecto: validación, datos y UX

## Nombre del proyecto
**Registro Inteligente de Talleres Comunitarios**

Este proyecto es una actividad práctica para abrir en **Visual Studio Code**, ejecutar en el navegador, analizar el código, probar validaciones, mejorar la experiencia de usuario y entregar una versión funcional incremental.

La actividad trabaja tres ideas centrales:

1. **Validación de formularios:** comprobar que los datos ingresados cumplen reglas antes de guardarse.
2. **Integridad de datos:** evitar información vacía, duplicada, incoherente o imposible de usar.
3. **Experiencia de usuario (UX):** hacer que el formulario sea claro, accesible, visualmente ordenado y fácil de corregir cuando el usuario comete errores.

---

## Qué debe hacer el estudiante

Al abrir este proyecto en VS Code, el estudiante debe seguir la guía de la carpeta `docs/` y completar la entrega incremental:

1. Ejecutar el proyecto en el navegador.
2. Explorar la estructura de archivos.
3. Probar el formulario con datos correctos e incorrectos.
4. Revisar el código HTML, CSS y JavaScript.
5. Modificar o mejorar una característica del sitio.
6. Ejecutar pruebas manuales y automáticas básicas.
7. Completar las evidencias de entrega.
8. Comprimir la carpeta y entregarla en Moodle.

---

## Estructura del proyecto

```text
semana13_entrega_incremental_profesional/
|
├── index.html                  # Estructura principal de la aplicación web
├── css/
│   └── styles.css              # Diseño visual, responsive y UX
├── js/
│   └── app.js                  # Validaciones, registros, filtros, estadísticas y exportación
├── docs/
│   ├── 01_LEE_PRIMERO.md
│   ├── 02_GUIA_ESTUDIANTE_PASO_A_PASO.md
│   ├── 03_EXPLICACION_BLOQUE_A_BLOQUE.md
│   ├── 04_REQUISITOS_Y_CHECKLIST.md
│   ├── 05_INVESTIGACION_GUIADA.md
│   ├── 06_GLOSARIO_TECNICO.md
│   ├── 07_ENTREGA_EN_MOODLE.md
│   ├── 08_TEXTO_ACTIVIDAD_MOODLE.md
│   └── GUIA_ESTUDIANTE_IMPRIMIBLE.html
├── evidencias/
│   ├── checklist_requisitos.md
│   ├── matriz_pruebas.md
│   ├── bitacora_cambios.md
│   ├── informe_final.md
│   └── capturas/
│       └── LEER.md
├── datos/
│   ├── ejemplo_registros.json
│   └── estructura_datos.md
├── tests/
│   ├── casos_prueba.json
│   └── guia_pruebas.md
├── retos-avanzados/
│   ├── 01_mejoras_ux.md
│   ├── 02_base_datos.md
│   └── 03_exportacion_csv_json.md
└── .vscode/
    ├── extensions.json
    └── settings.json
```

---

## Cómo ejecutarlo

### Opción recomendada

1. Abrir la carpeta completa en VS Code.
2. Instalar la extensión **Live Server** si no está instalada.
3. Clic derecho sobre `index.html`.
4. Elegir **Open with Live Server**.

### Opción simple

También se puede abrir `index.html` directamente con doble clic, aunque Live Server permite una experiencia más cercana al desarrollo web real.

---

## Producto esperado

Al finalizar, el estudiante debe entregar una versión funcional del sitio con:

- Formulario validado.
- Registros guardados en el navegador mediante `localStorage`.
- Tabla de inscritos.
- Filtro de búsqueda.
- Estadísticas básicas.
- Exportación de datos.
- Evidencias de pruebas.
- Checklist de requisitos.
- Bitácora de cambios.
- Informe final corto.

---

## Recomendación para trabajar

No empieces modificando todo. Primero ejecuta, observa, prueba, toma notas y luego cambia una característica pequeña. En desarrollo de software profesional, una buena entrega incremental no significa hacer muchas cosas sin control; significa mejorar el producto de manera clara, demostrable y comprobada.
