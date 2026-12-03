# Obtener Novedades para la Planilla (PILA)

# Objetivo

Describe el servicio de Luciana que el motor consulta al generar el archivo PILA para obtener las novedades que se reportan en la planilla y decidir si la generación se bloquea por novedades sin fechas.

---

# Endpoint de Consulta

## Request a LUCIANA

```http
GET /novelties/pila
```

---

# Descripción

Recibe los mismos parámetros que la consulta de novedades del período ([Proceso de Obtención de Novedades de Nómina](LUCIANA_get_all_novedades.md)) y responde con la misma forma: una lista plana de novedades.

El motor la consulta una vez por cada generación del archivo (`GET /pila/generate`), con las fechas de inicio y fin de los períodos consolidados, y agrupa las novedades por número de identificación para armar los registros de cada persona.

---

# Query Params

| Parámetro   | Tipo    | Obligatorio | Descripción                                |
| ----------- | ------- | ----------- | ------------------------------------------ |
| company_nit | varchar | Sí          | NIT de la compañía                         |
| start_date  | date    | Sí          | Inicio del período (`AAAA-MM-DD`)          |
| end_date    | date    | Sí          | Fin del período (`AAAA-MM-DD`)             |

El motor se identifica con el header `x-payroll-api-key`.

---

# Ejemplo de Consulta

```http
GET /novelties/pila?company_nit=900123456&start_date=2026-06-01&end_date=2026-06-30
```

---

# Ejemplo de Respuesta

```json
[
  {
    "id": 1005,
    "identification_number": 1000000001,
    "concept_name": "incapacidad",
    "concept_used_id": 12,
    "value": 3,
    "days": 3,
    "amount_calculated": 250000.00,
    "estimated_amount": 250000.00,
    "start_date": "2026-06-03",
    "end_date": "2026-06-05",
    "assigned_a_payroll": true,
    "payroll_period_id": 35,
    "disability_type": "Enfermedad General",
    "contingency_type": "initial",
    "disability_id": 310,
    "disability_start_date": "2026-06-01"
  },
  {
    "id": 1010,
    "identification_number": 1000000002,
    "concept_name": "licencia_no_remunerada",
    "concept_used_id": 15,
    "value": 5,
    "days": 5,
    "amount_calculated": 0.00,
    "estimated_amount": 0.00,
    "start_date": null,
    "end_date": null,
    "assigned_a_payroll": true,
    "payroll_period_id": 35,
    "disability_type": null,
    "contingency_type": null,
    "disability_id": null,
    "disability_start_date": null
  }
]
```

---

# Contrato de Respuesta

Cada elemento tiene los mismos campos que la consulta de novedades del período. Ver la tabla «Campos de cada novedad que lee el motor» en [Proceso de Obtención de Novedades de Nómina](LUCIANA_get_all_novedades.md).

Estos campos deben venir siempre en cada elemento: `id`, `identification_number`, `concept_name`, `amount_calculated`, `estimated_amount`, `start_date` y `end_date`. Las fechas vienen en `null` cuando la novedad todavía no las tiene.

---

# Qué hace el motor con la respuesta

| Caso                                                        | Resultado                                                                                   |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Todas las novedades tienen fecha de inicio y de fin         | Se agrupan por persona y se usan para armar los registros de la planilla                    |
| Alguna novedad no tiene fecha de inicio o de fin            | No se genera el archivo: `GET /pila/generate` responde `422` con la lista de todas las novedades incompletas |
| Luciana responde con error o no responde                    | No se genera el archivo: `GET /pila/generate` responde con el código y el detalle del error de Luciana |
| Lista vacía                                                 | La planilla se genera sin novedades                                                         |

Mensaje del `422` por novedades sin fechas, tal como lo arma el motor:

```text
Imposible construir el archivo PILA: {n} novedades no tienen fecha de inicio o de fin.
- El empleado con cédula {cédula} tiene la novedad '{concept_name}' (id {id}) sin fecha de inicio ni fecha de fin
```

La última parte de cada línea dice qué falta: `sin fecha de inicio`, `sin fecha de fin` o `sin fecha de inicio ni fecha de fin`.

---

# Relación con las otras consultas de novedades

| Consulta                                   | Uso en el motor                                                                                       |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `GET /novelties/pila`                      | Novedades que se reportan en la planilla y bloqueo por fechas faltantes                               |
| `GET /novelties?with_disability=true`      | Al generar la planilla, solo para leer el tipo de incapacidad (`disability_type`) de cada novedad      |
| `GET /novelties/pending/...`               | Liquidación: novedades pendientes de cada persona. No se usa al generar la planilla                    |

---

## No hay novedades

```json
[]
```
