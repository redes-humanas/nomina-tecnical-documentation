# Crear provisión antigua

## Endpoint

```http
POST /old-provisions
```

---

# Descripción

Crea una nueva provisión antigua (old provision) asociada a un empleado de una compañía.

Para crear varias a la vez desde un archivo, ver [Cargar provisiones antiguas desde Excel](PAY-upload-old-provisions.md).

---

# Headers requeridos (AUTHENTICATION)

```http
company-nit: {company_nit}
```

---

# Body esperado

La cabecera `company-nit` debe incluir el NIT de la compañía; por tanto `company_nit` no se envía en el body.

```json
{
  "identification_number": 1000000001,
  "contract_id": 68,
  "concept_used_id": 5,
  "amount": 150000.00,
  "entered_value": 150000.00,
  "status": "CALCULATED",
  "start_date": "2026-05-01",
  "end_date": "2026-05-31"
}
```

| Campo                  | Tipo               | Obligatorio | Descripción                                             |
| ----------------------- | ------------------ | ----------- | -------------------------------------------------------- |
| identification_number   | int                | Sí          | Identificación del empleado                              |
| contract_id             | int                | No          | ID en Luciana del contrato de la persona con la empresa al que pertenece el saldo (por defecto `null`) |
| concept_used_id         | int                | Sí          | ID del concepto de nómina asociado                        |
| amount                  | decimal (12,2)     | Sí          | Valor de la provisión                                    |
| entered_value           | decimal            | No          | Valor ingresado manualmente (por defecto `null`)          |
| status                  | string             | No          | Estado de la provisión (por defecto `"CALCULATED"`)       |
| start_date              | date               | No          | Fecha de inicio (si no se envía, se guarda la fecha del día) |
| end_date                | date               | No          | Fecha de fin                                              |

---

# Campo `contract_id`

El saldo queda amarrado al contrato indicado. Al pagar provisiones antiguas (liquidación de retiro, prima, cesantías y días de vacaciones antiguos) el motor toma solo el saldo del contrato que se está liquidando; así, si a la persona la retiran y la vuelven a contratar con la misma empresa, lo pendiente del contrato anterior no se le paga en el nuevo.

| Caso                                                | Qué saldo entra en la liquidación                         |
| --------------------------------------------------- | ---------------------------------------------------------- |
| Saldo con `contract_id`                             | Solo en la liquidación de ese contrato                     |
| Saldo sin `contract_id` (`null`)                    | En la liquidación de cualquier contrato de la persona con la empresa |
| Liquidación de la que no se conoce el contrato      | Entran todos los saldos de la persona con la empresa       |

El contrato no se puede cambiar con `PUT /old-provisions/{provision_id}`: para corregirlo hay que eliminar la provisión y crearla de nuevo.

---

# Validaciones de negocio

| Regla                  | Descripción                                                                 |
| ----------------------- | ---------------------------------------------------------------------------- |
| company_nit             | Se toma del header `company-nit`, no se envía en el body. Se le quita todo lo que no sea dígito y debe quedar con entre 8 y 10 dígitos |
| amount                  | Debe cumplir el formato decimal con máximo 12 dígitos y 2 decimales          |
| reglas de dominio       | Cualquier regla adicional de negocio es validada en la capa de casos de uso; si falla, se retorna error 400 |

---

# Respuesta exitosa

```json
{
  "success": true,
  "data": {
    "id": 10,
    "identification_number": 1000000001,
    "company_nit": "900123456",
    "concept_used_id": 5,
    "amount": 150000.00,
    "entered_value": 150000.00,
    "status": "CALCULATED",
    "start_date": "2026-05-01",
    "end_date": "2026-05-31",
    "contract_id": 68
  },
  "message": "OK",
  "error": null
}
```

**Código de estado:** `201 Created`

---

# Posibles errores

## Error de validación de negocio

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
