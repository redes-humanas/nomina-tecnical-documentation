# Listar todas las provisiones antiguas

## Endpoint

```http
GET /old-provisions
```

---

# Descripción

Obtiene el listado completo de provisiones antiguas registradas para una compañía.

---

# Headers requeridos (AUTHENTICATION)

```http
company-nit: {company_nit}
```

---

# Body esperado

Este endpoint no recibe body. El filtrado se realiza únicamente por la compañía indicada en el header `company-nit`.

---

# Validaciones de negocio

| Regla          | Descripción                                                        |
| -------------- | ------------------------------------------------------------------- |
| company-nit    | Es obligatorio; se usa para filtrar las provisiones de la compañía |

---

# Respuesta exitosa

```json
{
  "success": true,
  "data": {
    "provisions": [
      {
        "id": 10,
        "identification_number": 123456789,
        "company_nit": "900123456",
        "concept_used_id": 5,
        "amount": 150000.00,
        "entered_value": 150000.00,
        "status": "accrued",
        "start_date": "2026-05-01",
        "end_date": "2026-05-31",
        "contract_id": 68
      }
    ],
    "total": 1
  },
  "message": "OK",
  "error": null
}
```

Si no existen provisiones registradas para la compañía, `provisions` será una lista vacía y `total` será `0`.

---

# Campo `contract_id` de la respuesta

| Campo        | Tipo         | Descripción                                                                                                   |
| ------------ | ------------ | ------------------------------------------------------------------------------------------------------------- |
| contract_id  | int o `null` | ID en Luciana del contrato al que pertenece el saldo. `null` en las provisiones cargadas sin contrato          |

Al pagar provisiones antiguas el motor toma solo el saldo del contrato que se liquida; el saldo sin contrato (`null`) vale para cualquier contrato de la persona con la empresa. Ver [Crear provisión antigua](PAY-create-old-provision.md).

---

# Campos que el motor guarda y no expone

| Campo              | Tipo         | Descripción                                                                                                   |
| ------------------ | ------------ | ------------------------------------------------------------------------------------------------------------- |
| paid_in_period_id  | int o `null` | ID del período de nómina cuya liquidación pagó la provisión. No se recibe en ningún body ni se devuelve en ninguna respuesta |

Cómo lo maneja el motor:

| Momento                                                                 | Efecto                                                                                     |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Una liquidación paga la provisión (retiro, prima o cesantías)            | `status` pasa a `"paid"` y `paid_in_period_id` queda con el período de esa nómina           |
| Se reliquida a la persona en ese mismo período                           | Las provisiones `"paid"` con ese `paid_in_period_id` vuelven a `"CALCULATED"` y el campo queda en `null`, antes de calcular de nuevo |
| Provisión pagada antes de que existiera el campo                         | Una migración de datos le pone el período cuando se puede deducir de las nóminas; si no, queda en `null` |

Una provisión `"paid"` con `paid_in_period_id` en `null` no se devuelve a pendiente al reliquidar.

---

# Posibles errores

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
