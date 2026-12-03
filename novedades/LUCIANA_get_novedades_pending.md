# Obtener Novedades Pendientes de Nómina

# Objetivo

Describe el servicio que deberia retornar únicamente las novedades de un empleado pendientes de ser procesado en la nómina, es decir, aquellas cuyo `amount_calculated` es 0 y `assigned_a_payroll` es false.

---

# Endpoint de Consulta

## Request a LUCIANA



```http "
GET /novelties/pending/{start_date}/{end_date}/{identification_number}
```
---

# Descripción

Obtiene únicamente las novedades que aún no han sido asignadas a una nómina. Las novedades pendientes cumplen estas condiciones:

- `amount_calculated` = 0
- `assigned_a_payroll` = false

El motor hace esta consulta una vez por cada fila de la liquidación, después de pedirle a Luciana que deshaga lo que una liquidación anterior del mismo período hizo con las novedades de la persona.

---

# Query Params

| Parámetro   | Tipo    | Obligatorio | Descripción                                |
| ----------- | ------- | ----------- | ------------------------------------------ |
| identification_number | varchar | Sí          | Identificador del empleado               |
| start_date  | date    | Sí          | Inicio del período de nómina               |
| end_date    | date    | Sí          | Fin del período de nómina                  |
| company_nit | varchar | No          | NIT de la empresa que se liquida. Va como parámetro de consulta (`?company_nit=`); el motor lo envía siempre que el período lo tiene |

Solo se retornan novedades pendientes dentro del rango de fechas indicado y del empleado indicado

Con `company_nit`, Luciana devuelve solo las novedades de la persona con esa empresa.

---

# Ejemplo de Consulta

```http id="pending2"
GET /novelties/pending/2026-06-01/2026-06-30/1000000001?company_nit=900123456
```

---

# Ejemplo de Respuesta

```json id="pending3"

 [
    {
      "id": 1005,
      "identification_number": 1000000001,
      "concept_name": "incapacidad_al_cien",
      "concept_used_id": 41,
      "value": 2,
      "days": 2,
      "amount_calculated": 0.00,
      "estimated_amount": 116727.00,
      "start_date": "2026-06-01",
      "end_date": "2026-06-02",
      "assigned_a_payroll": false,
      "payroll_period_id": null,
      "disability_type": "Enfermedad General",
      "contingency_type": "initial",
      "disability_id": 310,
      "disability_start_date": "2026-06-01"
    },
    {
      "id": 1006,
      "identification_number": 1000000001,
      "concept_name": "incapacidad",
      "concept_used_id": 12,
      "value": 3,
      "days": 3,
      "amount_calculated": 0.00,
      "estimated_amount": 116727.00,
      "start_date": "2026-06-03",
      "end_date": "2026-06-05",
      "assigned_a_payroll": false,
      "payroll_period_id": null,
      "disability_type": "Enfermedad General",
      "contingency_type": "initial",
      "disability_id": 310,
      "disability_start_date": "2026-06-01"
    },
    {
      "id": 1007,
      "identification_number": 1000000001,
      "concept_name": "licencia_no_remunerada",
      "concept_used_id": 15,
      "value": 5,
      "days": 5,
      "amount_calculated": 0.00,
      "estimated_amount": 0.00,
      "start_date": "2026-06-10",
      "end_date": "2026-06-14",
      "assigned_a_payroll": false,
      "payroll_period_id": null,
      "disability_type": null,
      "contingency_type": null,
      "disability_id": null,
      "disability_start_date": null
    }
  ]

```

---

# Contrato de Respuesta

La operación debe retornar una lista de novedades. Cada elemento de la lista debe incluir la siguiente información:

| Campo | Tipo |
|---------|---------|
| identification_number | int |
| concept_name | str |
| days | Decimal |
| amount_calculated | Decimal |
| estimated_amount | Decimal |
| start_date | date |
| end_date | date |
| id | int |
| assigned_a_payroll | bool |

Estos campos deben venir siempre en cada elemento (el valor puede ser `null` en las fechas): `identification_number`, `concept_name`, `amount_calculated`, `estimated_amount`, `start_date`, `end_date` e `id`. Si falta alguno, la fila de la liquidación falla.

## Otros campos que el motor lee de cada novedad

| Campo | Tipo | Descripción |
|---------|---------|---------|
| value | Decimal o `null` | Cantidad de la novedad (horas o días, según el concepto) |
| calculated_amount | Decimal o `null` | Valor calculado con que se guardó la novedad |
| concept_used_id | int o `null` | ID del concepto en el catálogo de nómina. Al conciliar lo liquidado con las novedades, el motor busca la novedad por este ID. El valor de la novedad se suma a la fila por `concept_name` |
| payroll_period_id | int o `null` | ID del período de nómina (del lado del motor) en que se liquidó la novedad; `null` si no se ha liquidado |
| disability_type | str o `null` | Tipo de la incapacidad de la que nace la novedad (por ejemplo `Enfermedad General`, `Licencia Materna`, `Licencia Paterna`). `null` en las novedades que no nacen de una incapacidad |
| contingency_type | str o `null` | `initial` (inicial) o `extension` (prórroga). `null` en las novedades que no nacen de una incapacidad |
| disability_id | int o `null` | ID de la incapacidad de la que nace la novedad. Las dos novedades de una incapacidad inicial traen el mismo |
| disability_start_date | date o `null` | Inicio de la incapacidad completa, no el de la novedad |

El motor ignora los campos de la respuesta que no conoce: si Luciana agrega uno nuevo, la consulta no falla.

## Para qué usa el motor los campos de incapacidad

| Campo | Uso |
|---------|---------|
| disability_type | Las licencias de maternidad y paternidad (`Licencia Materna`, `Licencia Paterna`, sin distinguir mayúsculas) se liquidan como licencia remunerada al 100 % y sus días provisionan vacaciones |
| contingency_type | Una prórroga (`extension`) no reparte días al 100 %; una inicial sí reparte los dos primeros |
| disability_start_date | Los dos días al 100 % de una incapacidad inicial se cuentan desde esta fecha, también cuando la incapacidad empezó en un período anterior |

El motor lee estos tres datos una vez al empezar la liquidación, con la consulta de todas las novedades del período (`with_disability=true`). Cuando una novedad no estaba en esa lectura (porque Luciana la creó al pedirle las pendientes), el motor toma el dato de esta respuesta. Lo leído al empezar no se reemplaza.


# Validaciones del Servicio

* Retorna solo novedades con `amount_calculated` igual a 0.
* Retorna solo novedades con `assigned_a_payroll` en false.
* El período de fechas debe existir y estar activo.
* El empleado debe tener contrato vigente.
* Solo se incluyen conceptos válidos y registrados.

Si Luciana responde con error o no responde, el motor no liquida la fila sin novedades: la fila queda con error.

---

## No hay novedades pendientes

```json id="pending5"
[]
```
