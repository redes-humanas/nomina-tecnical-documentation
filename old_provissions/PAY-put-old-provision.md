# Actualizar provisión antigua

## Endpoint

```http
PUT /old-provisions/{provision_id}
```

---

# Descripción

Actualiza parcialmente los datos de una provisión antigua existente. Solo se modifican los campos enviados en el body.

---

# Headers requeridos (AUTHENTICATION)

Este endpoint no requiere el header `company-nit`.

---

# Parámetros de ruta

| Parámetro     | Tipo | Obligatorio | Descripción                       |
| ------------- | ---- | ----------- | ---------------------------------- |
| provision_id  | int  | Sí          | ID de la provisión a actualizar    |

---

# Body esperado

Todos los campos son opcionales; únicamente se actualizan los campos incluidos en la petición.

```json
{
  "concept_used_id": 6,
  "amount": 180000.00,
  "entered_value": 180000.00,
  "status": "paid",
  "start_date": "2026-05-01",
  "end_date": "2026-05-31"
}
```

| Campo             | Tipo               | Obligatorio | Descripción                                |
| ------------------ | ------------------ | ----------- | -------------------------------------------- |
| concept_used_id    | int                | No          | ID del concepto de nómina asociado           |
| amount             | decimal            | No          | Valor de la provisión                        |
| entered_value      | decimal            | No          | Valor ingresado manualmente                  |
| status             | string             | No          | Estado de la provisión                       |
| start_date         | date               | No          | Fecha de inicio                              |
| end_date           | date               | No          | Fecha de fin                                 |

---

# Validaciones de negocio

| Regla          | Descripción                                                          |
| -------------- | ----------------------------------------------------------------------|
| provision_id   | Debe corresponder a una provisión existente                          |
| campos vacíos  | Solo los campos explícitamente enviados (`exclude_unset`) se actualizan |

---

# Respuesta exitosa

```json
{
  "success": true,
  "data": {
    "id": 10,
    "identification_number": 123456789,
    "company_nit": "900123456",
    "concept_used_id": 6,
    "amount": 180000.00,
    "entered_value": 180000.00,
    "status": "paid",
    "start_date": "2026-05-01",
    "end_date": "2026-05-31",
    "contract_id": 68
  },
  "message": "OK",
  "error": null
}
```

---

# Campos que no se pueden actualizar

| Campo              | Descripción                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| contract_id        | No hace parte del body. Para cambiar el contrato de un saldo hay que eliminar la provisión y crearla de nuevo  |
| paid_in_period_id  | Campo interno: solo lo escribe la liquidación. Ver [Listar todas las provisiones antiguas](PAY-get-old-provisions.md) |

Cambiar `status` a `"paid"` por esta ruta no registra el período que pagó la provisión: al reliquidar, esa provisión no vuelve a pendiente.

Un campo enviado en `null` no se modifica: la ruta solo cambia los campos que llegan con valor.

---

# Campo `contract_id` de la respuesta

| Campo        | Tipo         | Descripción                                                                                                   |
| ------------ | ------------ | ------------------------------------------------------------------------------------------------------------- |
| contract_id  | int o `null` | ID en Luciana del contrato al que pertenece el saldo. `null` en las provisiones cargadas sin contrato          |

Al pagar provisiones antiguas el motor toma solo el saldo del contrato que se liquida; el saldo sin contrato (`null`) vale para cualquier contrato de la persona con la empresa. Ver [Crear provisión antigua](PAY-create-old-provision.md).

---

# Posibles errores

## Provisión no encontrada

```json
{
  "success": false,
  "data": null,
  "message": "<mensaje indicando que no fue encontrada>",
  "error": "ValueError"
}
```

**Código de estado:** `404 Not Found`

## Error de validación

```json
{
  "success": false,
  "data": null,
  "message": "<mensaje de error de validación>",
  "error": "ValueError"
}
```

**Código de estado:** `400 Bad Request`

## Error interno del servidor

```json
{
  "success": false,
  "data": null,
  "message": "Internal server error<detalle>",
  "error": "Exception"
}
```

**Código de estado:** `500 Internal Server Error`
