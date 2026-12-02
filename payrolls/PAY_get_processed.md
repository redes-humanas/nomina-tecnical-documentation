# Consultar si a una persona ya se le liquidó nómina en un tramo de fechas

## Endpoint

```http
GET /payrolls/processed
```

---

# Descripción

Indica si una persona de una empresa ya tiene nómina liquidada en algún período de nómina cuyas fechas se crucen con el tramo consultado, y devuelve los IDs de esos períodos.

Se compara contra las fechas del **período** (su inicio y su fin), no contra las fechas de la nómina de la persona. Los dos extremos del tramo cuentan: un tramo que toca el período por un solo día ya se considera cruzado.

---

# Headers requeridos (AUTHENTICATION)

Este endpoint no requiere el header `company-nit`: el NIT viaja como parámetro de consulta.

---

# Query Params

| Parámetro             | Tipo    | Obligatorio | Descripción                                                                 |
| --------------------- | ------- | ----------- | --------------------------------------------------------------------------- |
| identification_number | integer | Sí          | Número de identificación de la persona                                      |
| company_nit           | string  | Sí          | NIT de la empresa, escrito igual que en los períodos de nómina              |
| start_date            | date    | Sí          | Inicio del tramo (`AAAA-MM-DD`)                                             |
| end_date              | date    | Sí          | Fin del tramo (`AAAA-MM-DD`), incluido                                      |

El `company_nit` se compara tal cual contra el NIT guardado en el período (solo se le quitan los espacios de los extremos). No se limpian puntos, guiones ni dígito de verificación.

---

# Ejemplo de Request

```http
GET /payrolls/processed?identification_number=1000000001&company_nit=900123456&start_date=2026-11-10&end_date=2026-11-14
```

---

# Ejemplo de Respuesta (200 OK)

La persona ya tiene nómina en un período que se cruza con el tramo:

```json
{
  "success": true,
  "data": {
    "processed": true,
    "period_ids": [35]
  },
  "message": "OK",
  "error": null
}
```

No tiene nómina en ningún período que se cruce con el tramo:

```json
{
  "success": true,
  "data": {
    "processed": false,
    "period_ids": []
  },
  "message": "OK",
  "error": null
}
```

---

# Descripción de Campos

| Campo      | Tipo           | Descripción                                                                                                   |
| ---------- | -------------- | ------------------------------------------------------------------------------------------------------------- |
| processed  | boolean        | `true` si la persona tiene nómina en al menos un período de esa empresa que se cruce con el tramo              |
| period_ids | array[integer] | IDs de esos períodos, sin repetir y ordenados de menor a mayor. Lista vacía cuando `processed` es `false`      |

---

# Reglas de la consulta

| Regla             | Descripción                                                                                                      |
| ----------------- | ---------------------------------------------------------------------------------------------------------------- |
| Cruce de fechas   | Un período cuenta si `start_date` del período <= `end_date` del tramo y `end_date` del período >= `start_date` del tramo |
| Empresa           | Solo cuentan los períodos cuyo `company_nit` es el enviado. La misma persona con otro NIT responde `processed: false`   |
| Persona           | Solo cuentan las nóminas guardadas con ese `identification_number`                                                 |
| Estado del período | No se mira si el período está abierto o cerrado: basta con que exista una nómina de la persona en él               |

---

# Para qué lo usa Luciana

Luciana lo consulta cuando nacen las novedades de una incapacidad, para saber si las fechas de la incapacidad caen en un período que nómina ya le liquidó a la persona (incapacidad registrada tarde). Con los `period_ids` de la respuesta revisa si esos períodos ya están cerrados; la parte de la incapacidad que cae en un período liquidado y cerrado se registra con el concepto de mes anterior (`incapacidad_al_cien_pagar_ma` o `incapacidad_pagar_ma`) en lugar del concepto normal.

Si esta consulta falla, Luciana registra la incapacidad con el concepto normal.

---

# Posibles errores

## `end_date` anterior a `start_date`

```json
{
  "success": false,
  "data": null,
  "message": "end_date no puede ser anterior a start_date",
  "error": "HTTPException"
}
```

**Código de estado:** `400 Bad Request`

## Falta un parámetro o no tiene el tipo esperado

```json
{
  "success": false,
  "data": null,
  "message": "<detalle de la validación>",
  "error": "Validation error"
}
```

**Código de estado:** `422 Unprocessable Entity`

---

# Notas

- La ruta está declarada antes de `GET /payrolls/{payroll_id}`. Si se declarara después, `processed` se leería como el ID de una nómina y la respuesta sería `422`.
- La consulta es de solo lectura: no modifica nóminas, períodos ni novedades.
- `identification_number` se recibe como entero.
