# Proceso de Obtención de Novedades de Nómina

# Objetivo

El presente documento describe el flujo funcional y técnico mediante el cual el proceso de nómina espera obtener de la NUEVA LUCIANA las novedades registradas para los empleados dentro de un período específico. 

Las novedades corresponden a conceptos variables que posteriormente serán utilizados durante el cálculo de la liquidación.

La intencion de esta ruta es poder verificar que todas las novedades dentro de un periodo estan completamente diligenciadas, y con fechas asignadas para completar el proceso de PILA.

---

# Endpoint de Consulta

## Request

```http id="ab2r4k"
GET /api/v1/payroll/novelties
```

---

# Descripción

Obtiene las novedades registradas para asociarlas a un período de nómina.

---

# Query Params

| Parámetro   | Tipo    | Obligatorio | Descripción                                |
| ----------- | ------- | ----------- | ------------------------------------------ |
| company_nit | varchar | Sí          | Identificador de la compañía               |
| start_date  | date    | Sí          | inicio del período de nómina               |
| end_date    | date    | Sí          | fin del período de nómina                  |
| with_disability | boolean | No      | El motor lo envía como `with_disability=true` cuando necesita, en las novedades que nacen de una incapacidad, el tipo de incapacidad, si es inicial o prórroga y cuándo empezó. Cuando no lo necesita, no envía el parámetro |

Espero recibir todas las novedades registradas entre las fechas dadas.

## Cuándo hace el motor esta consulta

| Momento                                   | `with_disability` | Para qué                                                                                         |
| ----------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------------ |
| Al empezar una liquidación                | No se envía       | Vacaciones en disfrute ya asignadas a una nómina, y novedades que empezaron antes del período y les quedan días por pagar |
| Al empezar una liquidación                | `true`            | Tipo de incapacidad, contingencia e inicio de la incapacidad de cada novedad del período          |
| Al generar el archivo PILA                | `true`            | Tipo de incapacidad de cada novedad, para reportar la licencia de maternidad o paternidad como tal y no como incapacidad general |

Si la consulta con `with_disability=true` falla, el motor sigue: en la liquidación toda incapacidad se trata como inicial, y en la PILA toda incapacidad se reporta como incapacidad general.

---

# Ejemplo de Consulta

```http id="r44vkl"
GET /api/v1/payroll/novelties?company_nit=1?start_date="2026-06-01"?end_date="2026-06-30"
```

---

# Ejemplo de Respuesta

```json id="o7tvb2"
 [
    {
      "id": 1001,
      "identification_number": 12345678,
      "concept_name": "INCAPACIDAD",
      "days": 3.5,
      "amount_calculated": 250000.00,
      "start_date": "2026-06-01",
      "end_date": "2026-06-03",
      "assigned_a_payroll": true
    },
    {
      "id": 1002,
      "identification_number": 87654321,
      "concept_name": "VACACIONES",
      "days": 15.0,
      "amount_calculated": 1500000.00,
      "start_date": "2026-07-10",
      "end_date": "2026-07-24",
      "assigned_a_payroll": true
    },
    {
      "id": 1003,
      "identification_number": 55555555,
      "concept_name": "LICENCIA NO REMUNERADA",
      "days": 5.0,
      "amount_calculated": 0.00,
      "start_date": "2026-08-01",
      "end_date": "2026-08-05",
      "assigned_a_payroll": true
    },
    {
      "id": 1004,
      "identification_number": 12345678,
      "concept_name": "INCAPACIDAD",
      "days": 2.0,
      "amount_calculated": 150000.00,
      "start_date": "2026-09-15",
      "end_date": "2026-09-16",
      "assigned_a_payroll": true
    }
  ]
```

---

# Campos de cada novedad que lee el motor

Estos campos deben venir siempre en cada elemento (las fechas pueden venir en `null`): `id`, `identification_number`, `concept_name`, `amount_calculated`, `estimated_amount`, `start_date` y `end_date`.

| Campo                 | Tipo             | Descripción                                                                                           |
| --------------------- | ---------------- | ----------------------------------------------------------------------------------------------------- |
| id                    | int              | Identificador de la novedad                                                                           |
| identification_number | int              | Identificación del empleado                                                                           |
| concept_name          | str              | Nombre del concepto de la novedad                                                                     |
| concept_used_id       | int o `null`     | ID del concepto en el catálogo de nómina                                                              |
| value                 | Decimal o `null` | Cantidad de la novedad (horas o días, según el concepto)                                              |
| days                  | Decimal o `null` | Días de la novedad                                                                                    |
| amount_calculated     | Decimal          | Valor que nómina asignó al liquidar la novedad                                                        |
| calculated_amount     | Decimal o `null` | Valor calculado con que se guardó la novedad                                                          |
| estimated_amount      | Decimal          | Valor estimado por Luciana                                                                            |
| start_date            | date o `null`    | Fecha de inicio de la novedad                                                                         |
| end_date              | date o `null`    | Fecha de fin de la novedad                                                                            |
| assigned_a_payroll    | bool             | `true` si la novedad ya fue asignada a una nómina                                                     |
| payroll_period_id     | int o `null`     | ID del período de nómina (del lado del motor) en que se liquidó la novedad. El motor lo envía a Luciana al liquidarla; `null` si no se ha liquidado |
| disability_type       | str o `null`     | Tipo de la incapacidad de la que nace la novedad (por ejemplo `Enfermedad General`, `Licencia Materna`, `Licencia Paterna`). `null` en las demás |
| contingency_type      | str o `null`     | `initial` (inicial) o `extension` (prórroga). `null` en las novedades que no nacen de una incapacidad  |
| disability_id         | int o `null`     | ID de la incapacidad de la que nace la novedad. Las dos novedades de una incapacidad inicial (sus dos primeros días y el resto) traen el mismo |
| disability_start_date | date o `null`    | Inicio de la incapacidad completa, no el de la novedad                                                |

El motor ignora los campos de la respuesta que no conoce: si Luciana agrega uno nuevo, la consulta no falla.

## Uso de `payroll_period_id`

Una novedad ya asignada (`assigned_a_payroll` en `true`) cuyo `payroll_period_id` es el período que se está liquidando se vuelve a tener en cuenta al reprocesar ese período, igual que una novedad sin asignar.

## Ejemplo de una novedad que nace de una incapacidad

```json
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
}
```

---

# Tipos de Novedades Permitidas

Únicamente se permiten los siguientes conceptos dentro de la respuesta del servicio.

---

# Devengos Salariales

| Campo        | Tipo    |
| ------------ | ------- |
| bonificacion | Decimal |
| comisiones   | Decimal |

---

# Auxilios Extralegales

| Campo                         | Tipo    |
| ----------------------------- | ------- |
| auxilio_transporte_extralegal | Decimal |

---

# Vacaciones

| Campo               | Tipo    |
| ------------------- | ------- |
| vacaciones_dinero   | Decimal |
| vacaciones_disfrute | Decimal |

---

# Horas Extras y Recargos

| Campo                           | Tipo    |
| ------------------------------- | ------- |
| rec_noct_don_215                | Decimal |
| hrs_fest_180                    | Decimal |
| hrs_extras_diu_125              | Decimal |
| hrs_extras_noc_175              | Decimal |
| hrs_extras_dom_fes_225          | Decimal |
| hrs_extras_noc_fes_275          | Decimal |
| hrs_extras_fes_diu_200          | Decimal |
| hrs_extras_fes_diu_205          | Decimal |
| hrs_extras_fes_diu_205_pagar_ma | Decimal |
| hrs_extras_fes_diu_115          | Decimal |
| hrs_extras_fes_diu_80           | Decimal |
| hrs_extras_fes_diu_255          | Decimal |
| hrs_rec_noc_35                  | Decimal |

---

# Ausencias e Incapacidades

| Campo                   | Tipo    |
| ----------------------- | ------- |
| ausencia_no_justificada | Decimal |
| licencia_remunerada     | Decimal |
| licencia_no_remunerada  | Decimal |
| incapacidad             | Decimal |
| incapacidad_arp         | Decimal |
| domingo_no_remunerado   | Decimal |

---

# Deducciones

| Campo     | Tipo    |
| --------- | ------- |
| descuento | Decimal |

---

# Validaciones del Servicio

* Solo se retornan novedades con nombres validos. -> [Revisar como obtener los nombres de novedades](payroll_concepts\get_payroll_concepts.md) 
* No se permiten conceptos no registrados.
* El período debe existir y encontrarse activo.
* El empleado debe tener contrato vigente.
* Los valores deben corresponder al tipo definido para cada concepto.

---

# Posibles Errores

## Período no encontrado

```json id="h9t2cs"
{
  "error": {
    "code": "PERIOD_NOT_FOUND",
    "message": "Payroll period not found"
  }
}
```

---

## Concepto inválido

```json id="d2v9lw"
{
  "error": {
    "code": "INVALID_NOVELTY_TYPE",
    "message": "Novelty type is not allowed"
  }
}
```

---

# Resultado Esperado

El servicio retorna todas las novedades válidas registradas para los empleados del período solicitado, listas para ser procesadas posteriormente por el motor de liquidación de nómina.

# FUNCIONALIDADES POTENCIALES: 

Al obtener las novedades y que el proceso de nomina registre el pago que espera realizar a estas se puede comparar con lo que digiten los encargados, para obtener la diferencia que puede ser un dato valioso para seguimiento y control de costos dentro de una compania. 