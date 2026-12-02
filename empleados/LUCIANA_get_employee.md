# Obtener Información del Empleado

# Objetivo

Describe el servicio que retorna la información completa de un empleado específico. Este endpoint es utilizado por el proceso de nómina para obtener los datos del empleado necesarios durante el cálculo.

---

# Endpoint de Consulta

## Request

```http id="emp1"
GET /api/v1/payroll/employee/{employee_id}
```

---

# Descripción

Obtiene los datos completos de un empleado identificado por su ID único en el sistema.

---

# Path Params

| Parámetro   | Tipo | Obligatorio | Descripción                       |
| ----------- | ---- | ----------- | --------------------------------- |
| employee_id | int  | Sí          | Identificador único del empleado  |

---

# Cómo lo consulta hoy el motor

El motor arma la consulta sobre la URL base de Luciana que tiene configurada (`LUCIANA_API_URL`), con el **número de identificación** de la persona en la ruta:

```http id="emp7"
GET {LUCIANA_API_URL}/employees/{identification_number}?company_nit={company_nit}
```

| Elemento              | Dónde va | Obligatorio | Descripción                                                                                       |
| --------------------- | -------- | ----------- | ------------------------------------------------------------------------------------------------- |
| identification_number | Ruta     | Sí          | Número de identificación de la persona                                                            |
| company_nit           | Query    | No          | NIT de la empresa que se liquida. El motor lo envía cuando lo conoce (liquidación, PILA, comprobante) |
| x-payroll-api-key     | Header   | Sí          | Llave con la que el motor se identifica ante Luciana                                              |

Con `company_nit`, Luciana responde con el contrato de la persona con esa empresa: el vigente o, si ya no tiene, el último cerrado. Por eso la respuesta trae el estado y la fecha de fin del contrato.

---

# Ejemplo de Consulta

```http id="emp2"
GET /api/v1/payroll/employee/12345
```

---

# Ejemplo de Respuesta

```json id="emp3"
{
  "id": 12345,
  "employee_id": 12345,
  "identification_number": "1000000001",
  "identification_type": "CC",
  "first_name_1": "María",
  "first_name_2": "Alejandra",
  "last_name_1": "Gómez",
  "last_name_2": "Pérez",
  "full_name": "María Alejandra Gómez Pérez",
  "birth_date": "1990-04-12",
  "email": "persona@ejemplo.com",
  "phone_number": "3000000000",
  "contributes_to_pension": true,
  "has_dependents": true,
  "type_of_working_day": "FULL_TIME",
  "contract_type": "TERMINO_INDEFINIDO",
  "contract_id": 7890,
  "status": "active",
  "hire_date": "2025-02-03",
  "finish_contract": null,
  "risk_level": "1",
  "position": "Operario de producción",
  "cost_center_code": "CC01",
  "cost_center_name": "MATRIZ",
  "tipo_cotizante": "01",
  "is_transport_allowance_exempt": false
}
```

---

# Descripción de Campos

| Campo                    | Tipo    | Descripción                                                              |
| ------------------------ | ------- | ------------------------------------------------------------------------ |
| employee_id              | integer | Identificador único del empleado en el sistema de nómina                  |
| identification_number    | string  | Número de identificación del empleado (cédula, pasaporte, etc.)          |
| full_name                | string  | Nombre completo del empleado                                             |
| contributes_to_pension   | boolean | Indica si el empleado aporta a pensión                                   |
| has_dependents           | boolean | Indica si el empleado tiene dependientes (personas a cargo)              |
| type_of_working_day      | string  | Tipo de jornada de trabajo del empleado                                  |
| contract_type            | string  | Tipo de contrato del empleado                                            |
| contract_id              | integer | Identificador del contrato que Luciana resolvió para la consulta: el vigente o, con `company_nit` y sin vigente, el último cerrado con esa empresa |
| risk_level               | string  | Nivel de riesgo del empleado según clasificación de ARP (1-5). Llega como texto |

## Otros campos que el motor lee de la respuesta

| Campo                         | Tipo            | Descripción                                                                                           |
| ----------------------------- | --------------- | ----------------------------------------------------------------------------------------------------- |
| id                            | integer         | Identificador de la persona en Luciana                                                                |
| identification_type           | string          | Código del tipo de documento (por ejemplo `CC`)                                                       |
| first_name_1                  | string          | Primer nombre                                                                                         |
| first_name_2                  | string          | Segundo nombre                                                                                        |
| last_name_1                   | string          | Primer apellido                                                                                       |
| last_name_2                   | string          | Segundo apellido                                                                                      |
| birth_date                    | date            | Fecha de nacimiento                                                                                   |
| email                         | string          | Correo electrónico                                                                                    |
| phone_number                  | string          | Teléfono                                                                                              |
| status                        | string          | Estado del contrato. El motor lo guarda como `contract_status`. Ver «status»                          |
| hire_date                     | date            | Fecha de ingreso (inicio del contrato)                                                                |
| finish_contract               | date o `null`   | Fecha de fin del contrato; `null` si no tiene                                                         |
| position                      | string o `null` | Cargo de la persona. Se imprime en el comprobante de pago                                             |
| cost_center_code              | string o `null` | Código del centro de costo del contrato                                                               |
| cost_center_name              | string o `null` | Nombre del centro de costo del contrato                                                               |
| tipo_cotizante                | string o `null` | Código del tipo de cotizante de la PILA. Ver «tipo_cotizante»                                          |
| is_transport_allowance_exempt | boolean         | `true` si la persona está exceptuada del auxilio de transporte: no se le liquida aunque el salario le dé derecho. Si no llega, el motor asume `false` |

El motor ignora los campos de la respuesta que no conoce: si Luciana agrega uno nuevo, la consulta no falla.

## Campos de la misma respuesta que leen la PILA y los pagos masivos

| Campo                  | Tipo            | Usado en       | Descripción                                             |
| ---------------------- | --------------- | -------------- | ------------------------------------------------------- |
| subtipo_cotizante      | string o `null` | PILA           | Código del subtipo de cotizante                         |
| codigo_afp             | string o `null` | PILA           | Código del fondo de pensiones                           |
| codigo_eps             | string o `null` | PILA           | Código de la EPS                                        |
| codigo_ccf             | string o `null` | PILA           | Código de la caja de compensación                       |
| codigo_arl             | string o `null` | No se usa      | Código de la ARL. El motor lo recibe, pero la planilla toma la ARL de la empresa |
| cod_departamento       | string o `null` | PILA           | Código DANE del departamento                            |
| cod_municipio          | string o `null` | PILA           | Código DANE del municipio                               |
| economic_activity_code | string o `null` | PILA           | Código de la actividad económica                        |
| exempt_parafiscales    | boolean         | PILA           | Exoneración de parafiscales                             |
| bank_code              | string o `null` | Pagos masivos  | Código del banco                                        |
| account_type           | string o `null` | Pagos masivos  | Código del tipo de cuenta                               |
| account_number         | string o `null` | Pagos masivos  | Número de la cuenta                                     |

---

# Valores Permitidos

## type_of_working_day

Solo se permiten los siguientes valores:

- `FULL_TIME` - Jornada laboral completa
- `PART_TIME` - Jornada laboral parcial
- `HOURLY` - Empleado por horas
- `PRODUCTIVITY` - Empleado que se liquida por productividad

El motor rechaza un valor distinto con el mensaje `El empleado {identificación} tiene un tipo de jornada desconocido en Luciana: '{valor}'. Valores válidos: FULL_TIME, PART_TIME, HOURLY, PRODUCTIVITY`.

---

## risk_level

Clasificación de riesgo según normas ARP. Solo se permiten valores entre 1 y 5:

| Nivel | Descripción                               |
| ----- | ----------------------------------------- |
| 1     | Riesgo mínimo (oficinas, administrativo) |
| 2     | Riesgo bajo                               |
| 3     | Riesgo medio                              |
| 4     | Riesgo alto                               |
| 5     | Riesgo muy alto (actividades peligrosas) |

---

## status

Estado del contrato en Luciana. El motor lo compara en minúsculas.

| Valor       | Cómo lo trata el motor                                                            |
| ----------- | --------------------------------------------------------------------------------- |
| active      | Contrato vigente                                                                  |
| pending     | Sin tratamiento especial                                                          |
| nonexistent | Sin tratamiento especial                                                          |
| terminated  | Contrato terminado: se revisa si la persona ya fue liquidada antes de procesarla  |
| expired     | Contrato terminado: se revisa si la persona ya fue liquidada antes de procesarla  |
| cancelled   | Contrato terminado: se revisa si la persona ya fue liquidada antes de procesarla  |

Ver [Rechazos de la liquidación](../payrolls/PAY_rechazos_de_liquidacion.md).

---

## tipo_cotizante

Código del tipo de cotizante de la PILA, tal como lo guarda Luciana. Valores con tratamiento propio en el motor:

| Valor | Significado en Luciana                                   | Efecto en el motor                                                                 |
| ----- | -------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 12    | Aprendiz en etapa lectiva                                | En la planilla se reporta con el tipo de cotizante 19                               |
| 19    | Aprendiz en etapa productiva                             | En la planilla se reporta con el tipo de cotizante 01                               |
| 23    | Estudiante que solo aporta a riesgos laborales           | Va en la planilla `K` y queda fuera de la planilla `E`. Ver [Generar archivo TXT PILA](../pila/PAY_generate_txt.md) |

Los demás valores se escriben en la planilla tal como llegan.

---

# contract_type

Tipos de contrato que el motor reconoce:

- `TERMINO_INDEFINIDO` - Contrato por tiempo indefinido
- `TERMINO_FIJO` - Contrato a término fijo (el motor también lo acepta como `FIJO`)
- `OBRA_LABOR` - Contrato por obra o labor
- `APRENDIZAJE` - Contrato de aprendizaje
- `TEMPORAL` - Contrato temporal
- `PATROCINIO` - Contrato de patrocinio
- `PRACTICAS_UNIVERSITARIAS` - Convenio de prácticas universitarias

El valor se lee sin distinguir mayúsculas de minúsculas. `PRACTICAS_UNIVERSITARIAS` no cambia ningún cálculo por sí mismo: los aportes de la persona los decide su `tipo_cotizante`.

Al generar la PILA, un tipo de contrato vacío o que no esté en la lista hace fallar el archivo con el mensaje `tiene un tipo de contrato desconocido: '{valor}'` o `no tiene asignado: tipo de contrato`, seguido de los valores válidos.

---

# Validaciones del Servicio

* El empleado debe existir en la base de datos.
* El empleado debe tener al menos un contrato activo.
* El `type_of_working_day` debe ser uno de los valores permitidos.
* El `risk_level` debe estar entre 1 y 5.
* Todos los campos son obligatorios en la respuesta.

---

# Posibles Errores

## Empleado no encontrado

```json id="emp4"
{
  "error": {
    "code": "EMPLOYEE_NOT_FOUND",
    "message": "Employee not found"
  }
}
```

---

## Empleado sin contrato activo

```json id="emp5"
{
  "error": {
    "code": "NO_ACTIVE_CONTRACT",
    "message": "Employee has no active contract"
  }
}
```

---

## Datos inválidos

```json id="emp6"
{
  "error": {
    "code": "INVALID_DATA",
    "message": "Employee data contains invalid values"
  }
}
```
