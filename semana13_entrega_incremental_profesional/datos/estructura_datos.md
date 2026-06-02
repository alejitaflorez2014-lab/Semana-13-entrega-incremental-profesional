# Estructura de datos del registro

Cada inscripción se guarda como un objeto JavaScript con esta forma:

```json
{
  "id": "identificador único",
  "fullName": "Nombre completo",
  "age": 16,
  "phone": "3001234567",
  "email": "correo@dominio.com",
  "municipality": "Municipio o vereda",
  "institution": "Institución o grupo",
  "workshop": "agricultura",
  "modality": "presencial",
  "notes": "Observación opcional",
  "consent": true,
  "createdAt": "fecha de creación",
  "updatedAt": "fecha de actualización"
}
```

## Por qué esto ayuda a la integridad

- `id` permite identificar cada registro.
- `email` y `phone` se usan para evitar duplicados.
- `createdAt` y `updatedAt` permiten conocer cuándo se creó o modificó.
- `workshop` y `modality` permiten filtrar y generar estadísticas.
