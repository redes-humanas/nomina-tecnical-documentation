# Rechazos de la liquidación

## Objetivo

Documentar los errores por fila con los que el motor rechaza a una persona durante la liquidación de nómina, con el texto exacto del mensaje y la condición que lo produce.

Aplica a la liquidación desde Excel. La ruta `from-absences` usa el mismo procesador y devuelve los rechazos por las mismas vías.

```http
POST /payrolls/bulk/{period_id}
POST /payrolls/bulk/{period_id}/from-absences
```

---

# Cómo se devuelve un rechazo

La liquidación corre en segundo plano. La ruta que la lanza responde `201 Created` con el `job_id` aunque después se rechacen filas: **un rechazo de fila no tiene código HTTP propio**. Una fila rechazada no se liquida; las demás filas siguen su curso.

El rechazo se consulta por dos vías:

## 1. Eventos del trabajo (`GET /payrolls/bulk/{job_id}/events`)

Cada fila rechazada agrega un elemento a la lista `errors` de los eventos `progress` y `complete`:

```json
{
  "row": 3,
  "error": "[CC 1000000001] Empleado retirado el 2026-11-10: los días a pagar (30) superan los 10 días hasta la fecha de retiro"
}
```

| Campo | Tipo           | Descripción                                                                                              |
| ----- | -------------- | -------------------------------------------------------------------------------------------------------- |
| row   | int o `null`   | Posición de la fila entre las filas de datos enviadas, empezando en 1. `null` en los errores que no son de una fila |
| error | string         | `[CC {cédula}]` seguido del mensaje del rechazo                                                          |

## 2. Registro de no liquidados (`GET /period/{period_id}/not-liquidated`)

El motor guarda en la base quién no se liquidó y por qué. El registro se conserva hasta que la persona se liquide bien en ese período.

```json
{
  "success": true,
  "data": {
    "not_liquidated": [
      {
        "identification_number": 1000000001,
        "row_number": 3,
        "error": "Empleado retirado el 2026-11-10: los días a pagar (30) superan los 10 días hasta la fecha de retiro",
        "job_id": "0b0f6a0e-1111-2222-3333-444444444444",
        "created_at": "2026-12-02T10:15:00"
      }
    ],
    "total": 1
  },
  "message": "OK",
  "error": null
}
```

Aquí el campo `error` trae el mensaje sin el prefijo `[CC {cédula}]`.

---

# Rechazos por estado del contrato

Se revisan después de consultar al empleado en Luciana y antes de tocar la nómina que la persona ya tenga en el período.

| Mensaje | Cuándo ocurre |
| ------- | ------------- |
| `Contrato {contract_id} ya liquidado en la nómina que termina el {fecha}` | El contrato de la persona (`contract_id` de Luciana) ya tiene una nómina de liquidación de retiro en **otro** período |
| `Empleado ya liquidado: contrato {status} y liquidación en la nómina que termina el {fecha}` | El `status` del contrato es `terminated`, `expired` o `cancelled` y la persona tiene, desde su fecha de ingreso, una nómina de liquidación de retiro en otro período |
| `Empleado retirado el {fecha de retiro}: los días a pagar ({días}) superan los {n} días hasta la fecha de retiro` | El contrato termina (`finish_contract`) antes del último día del período y los días a pagar de la fila son más que los días entre el inicio del período y la fecha de retiro, los dos incluidos |

Reglas de estas validaciones:

- Reprocesar el mismo período en que se liquidó el retiro sí se permite: solo cuentan las liquidaciones de otros períodos.
- Una persona recontratada tiene otro `contract_id`, así que la liquidación del contrato anterior no la bloquea.
- Cuando Luciana informa el `contract_id`, la segunda validación solo mira las nóminas guardadas sin contrato (anteriores a que el motor lo registrara).
- Si el contrato termina el último día del período o después, no se validan los días.
- `{status}` aparece en minúsculas, como llega de Luciana.

---

# Rechazos por las columnas de la plantilla

Se revisan al leer la fila, antes de consultar a Luciana.

| Mensaje | Cuándo ocurre |
| ------- | ------------- |
| `El Excel trae dos columnas para el mismo concepto: '{nombre actual}' y su nombre anterior` | La fila trae a la vez el encabezado actual de un concepto y el encabezado que tenía antes del cambio de nombre |
| `Columnas no reconocidas en el Excel: {columnas}` | La fila trae columnas que no son un campo de la plantilla ni un concepto agrupado de la empresa |
| `La columna '{columna}' tiene un valor no numérico: {valor}` | Una columna de concepto agrupado trae un valor que no es un número |

Encabezados que cambiaron de nombre. Una plantilla con el encabezado anterior se sigue leyendo; solo se rechaza si trae los dos:

| Encabezado anterior      | Encabezado actual         |
| ------------------------ | ------------------------- |
| `rec_noct_don_215`       | `hrs_extras_fest_diu_215` |
| `hrs_extras_dom_fes_225` | `rec_noct_fes_225`        |

---

# Rechazos por datos del empleado o de Luciana

| Mensaje | Cuándo ocurre |
| ------- | ------------- |
| `Empleado no encontrado: {cédula}` | La consulta del empleado no devolvió datos |
| `Luciana {MÉTODO} {ruta}: respondió {código}: {cuerpo de la respuesta}` | Luciana respondió con error a una consulta de la fila (empleado, novedades pendientes, reversión de novedades). Incluye el `404` de una persona que no tiene contrato con la empresa |
| `Luciana {MÉTODO} {ruta}: no respondió a tiempo ({detalle})` | Luciana no respondió dentro del tiempo de espera |
| `Luciana {MÉTODO} {ruta}: no disponible ({detalle})` | No se pudo establecer conexión con Luciana |
| `El empleado {cédula} tiene un tipo de jornada desconocido en Luciana: '{valor}'. Valores válidos: FULL_TIME, PART_TIME, HOURLY, PRODUCTIVITY` | `type_of_working_day` trae un valor que el motor no conoce |
| `Salario no valido para empleado {cédula} en el periodo {inicio} - {fin}` | La persona no tiene un salario vigente en el motor para las fechas del período |
| `El concepto '{concepto}' requiere el salario del mes anterior, pero el empleado {cédula} no cuenta con un salario válido para ese periodo ({inicio} - {fin})` | La fila trae un concepto de mes anterior y la persona no tiene un salario vigente el día anterior al inicio del período |

Si Luciana falla al pedir las novedades pendientes, la fila se rechaza: el motor no liquida a la persona sin sus novedades.

---

# Rechazos por los valores de la fila

| Mensaje | Cuándo ocurre |
| ------- | ------------- |
| `Empleado {cédula}: las novedades que afectan días ({días de novedades}) superan los {días} días a pagar (sin contar vacaciones disfrutadas).` | La suma de las novedades que descuentan días (incapacidades, licencias, ausencias) es mayor que los días a pagar de la fila |
| `El empleado {cédula} es por productividad: el cierre del mes (periodo {inicio} - {fin}) requiere el valor de 'salario_productividad'` | Persona con jornada `PRODUCTIVITY`, período que cierra el mes y la fila no trae `salario_productividad` |
| `El empleado {cédula}: 'salario_productividad' solo se liquida en el cierre del mes, no en el periodo {inicio} - {fin}` | Persona con jornada `PRODUCTIVITY`, período que no cierra el mes y la fila trae `salario_productividad` |

---

# Errores del trabajo completo

No son de una fila: llegan en la lista `errors` con `row` en `null` y no quedan en el registro de no liquidados.

| Mensaje | Cuándo ocurre | Efecto |
| ------- | ------------- | ------ |
| `No se pudieron obtener las novedades del período: {detalle}` | Falló la consulta inicial de novedades del período a Luciana | No se procesa ninguna fila |
| `No se pudo guardar: {detalle}` | Falló la confirmación en la base al terminar el trabajo | Los cambios pendientes de confirmar del trabajo no quedan guardados |

---

# Origen de cada rechazo

| Rechazo | Origen |
| ------- | ------ |
| `El Excel trae dos columnas para el mismo concepto...` | Entrega 10 (conceptos 215 % y 225 %) |
| Los demás de este documento | Ya estaban en el motor antes de las entregas 01 a 19 |

---

# Rechazos agregados por las entregas en otras rutas

No son de la liquidación, pero también son respuestas de rechazo nuevas. Cada una está documentada en su ruta:

| Ruta | Código | Mensaje | Documento |
| ---- | ------ | ------- | --------- |
| `GET /payrolls/processed` | 400 | `end_date no puede ser anterior a start_date` | [PAY_get_processed.md](PAY_get_processed.md) |
| `GET /pila/generate` | 422 | `Tipo de planilla no admitido: {valor}. Válidos: E, K` | [PAY_generate_txt.md](../pila/PAY_generate_txt.md) |
| `GET /pila/generate` | 404 | `Ninguna persona de los períodos {period_ids} va en la planilla {E o K}.` | [PAY_generate_txt.md](../pila/PAY_generate_txt.md) |
| `POST /old-provisions/upload` | 400 | Errores del campo `contracts` y `la cédula {cédula} no trae contrato en contracts` | [PAY-upload-old-provisions.md](../old_provissions/PAY-upload-old-provisions.md) |
