# Matriz de pruebas

Completa esta tabla después de probar el proyecto.

| Nº | Caso de prueba | Datos usados | Resultado esperado | Resultado obtenido | ¿Aprobó? | Evidencia |
|---:|---|---|---|---|---|---|
| 1 | Enviar formulario vacío | Todos los campos vacíos | Mostrar errores y no guardar | Muestra 10 errores de validación | ✅ | Captura screenshot 1 |
| 2 | Edad menor a 13 | Edad: 12 | Mostrar error de edad | Error: "La edad debe ser un número entre 13 y 100" | ✅ | Incluido en test 1 |
| 3 | Celular inválido | Celular: abc123 | Mostrar error de celular | Error: "El celular debe tener exactamente 10 dígitos numéricos" | ✅ | Incluido en test 1 |
| 4 | Correo inválido | Correo: prueba | Mostrar error de correo | Error: "Escribe un correo con formato válido" | ✅ | Incluido en test 1 |
| 5 | Registro correcto | Laura Gómez, 17, 3001234567, laura1780403249896@correo.com, El Progreso, Agricultura, Presencial | Guardar y mostrar en tabla | Se guardó correctamente y apareció en tabla | ✅ | Captura screenshot 2 |
| 6 | Nombre con números | Juan123, edad 25, datos válidos | Bloquear por nombre con números (MEJORA) | Error: "El nombre no debe contener números" | ✅ | Captura screenshot 3 |
| 7 | Nombre válido sin números | Juan Pérez, 25, datos válidos | Permitir el registro | Se guardó correctamente | ✅ | Captura screenshot 4 |
| 8 | Registro duplicado celular | 3001234567 (ya existe) | Bloquear duplicado | Error: "Ya existe un registro con este número de celular" | ✅ | Implícito en test 6 |
| 9 | Búsqueda en tabla | "Juan" | Filtrar tabla por nombre | La tabla filtró correctamente | ✅ | Funcionalidad verificada |
| 10 | Mejora incremental | Validación de números en nombre | Funciona sin dañar el sistema | El sistema completo sigue funcionando | ✅ | Captura screenshot 4 |
