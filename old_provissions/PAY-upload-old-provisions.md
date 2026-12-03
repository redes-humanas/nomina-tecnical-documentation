# Cargar provisiones antiguas desde Excel

## Endpoint

```http
POST /old-provisions/upload
```

---

# Descripción

Crea varias provisiones antiguas (old provisions) de una compañía a partir de un archivo Excel. Cada fila del archivo es un saldo de una persona para un concepto.

La carga es de todo o nada: primero se validan todas las filas y, si alguna tiene error, no se guarda ninguna y se devuelven todos los errores juntos.

---

# Headers requeridos (AUTHENTICATION)

```http
company-nit: {company_nit}
```

Al NIT se le quita todo lo que no sea dígito (puntos, guiones, espacios) y debe quedar con entre 8 y 10 dígitos.

---

# Body (multipart/form-data)

| Campo     | Tipo   | Obligatorio | Descripción                                                                                   |
| --------- | ------ | ----------- | --------------------------------------------------------------------------------------------- |
| file      | file   | Sí          | Archivo Excel (`.xlsx` o `.xls`)                                                              |
| contracts | string | No          | Texto JSON con el contrato de cada cédula del archivo. Ver «Campo `contracts`»                |

---

# Estructura del Excel

La primera fila es el encabezado. Las columnas se leen **por posición**, no por el texto del encabezado; se toman las cuatro primeras y las filas completamente vacías se ignoran.

| Posición | Contenido             | Descripción                                                                                      |
| -------- | --------------------- | ------------------------------------------------------------------------------------------------ |
| 1        | Nombre                | Solo informativo: no se guarda ni se valida                                                      |
| 2        | Número de cédula      | Entero mayor que cero. Se acepta como lo entrega Excel (`1000000001.0`)                          |
| 3        | Nombre del concepto   | Se busca en el catálogo de conceptos por nombre, en minúsculas y con `_` en lugar de espacios    |
| 4        | Valor                 | Número. Se aceptan el signo `$` y espacios; se guarda con dos decimales                          |

Ejemplo:

| Nombre          | Cédula     | Concepto  | Valor   |
| --------------- | ---------- | --------- | ------- |
| NOMBRE APELLIDO | 1000000001 | cesantias | 1500000 |
| NOMBRE APELLIDO | 1000000001 | prima     | 750000  |
| OTRO NOMBRE     | 1000000002 | cesantias | 980000  |

---

# Campo `contracts`

Lo envía Luciana junto al archivo. Es un campo de texto del mismo formulario con una lista JSON: una entrada por cédula, con el contrato vigente de esa persona con la empresa.

```json
[
  { "identification_number": "1000000001", "contract_id": 68 },
  { "identification_number": "1000000002", "contract_id": 71 }
]
```

| Campo                 | Tipo             | Obligatorio | Descripción                                   |
| --------------------- | ---------------- | ----------- | --------------------------------------------- |
| identification_number | string o integer | Sí          | Cédula de la persona, como está en el archivo |
| contract_id           | integer          | Sí          | ID del contrato de esa persona en Luciana     |

Cada fila del Excel queda guardada con el `contract_id` de su cédula.

| Caso                                                        | Resultado                                                                 |
| ----------------------------------------------------------- | ------------------------------------------------------------------------- |
| El campo no se envía o llega vacío                          | Las provisiones se guardan sin contrato (`contract_id` en `null`)         |
| El campo se envía                                           | Toda cédula del archivo debe estar en la lista; la que falte es un error de fila y no se guarda nada |
| El campo se envía como lista vacía (`[]`)                   | Cuenta como enviado: todas las filas quedan con error por falta de contrato |
| Una cédula aparece varias veces con el mismo `contract_id`  | Se acepta                                                                 |
| Una cédula aparece con dos `contract_id` distintos          | Error 400                                                                 |
| El texto no es JSON válido, no es una lista o una entrada no trae los dos campos | Error 400                                            |

---

# Validaciones de negocio

| Regla               | Descripción                                                                                   |
| ------------------- | --------------------------------------------------------------------------------------------- |
| company_nit         | Se toma del header `company-nit`; todas las filas quedan asociadas a esa compañía             |
| archivo             | Debe ser `.xlsx` o `.xls`, tener al menos 4 columnas y al menos una fila de datos              |
| cédula              | Debe ser un entero mayor que cero                                                             |
| concepto            | Debe existir en el catálogo de conceptos de nómina                                            |
| valor               | Debe ser numérico                                                                             |
| contrato            | Si se envía `contracts`, cada cédula del archivo debe tener su entrada                        |
| todo o nada         | Si alguna fila tiene error no se guarda ninguna                                               |

Los campos que no vienen en el archivo se guardan con su valor por defecto: `status` en `"CALCULATED"`, `entered_value` y `end_date` en `null`, y `start_date` con la fecha del día de la carga.

---

# Respuesta exitosa

```json
{
  "success": true,
  "data": {
    "provisions": [
      {
        "id": 10,
        "identification_number": 1000000001,
        "company_nit": "900123456",
        "concept_used_id": 5,
        "amount": "1500000.00",
        "entered_value": null,
        "status": "CALCULATED",
        "start_date": "2026-12-02",
        "end_date": null,
        "contract_id": 68
      },
      {
        "id": 11,
        "identification_number": 1000000002,
        "company_nit": "900123456",
        "concept_used_id": 5,
        "amount": "980000.00",
        "entered_value": null,
        "status": "CALCULATED",
        "start_date": "2026-12-02",
        "end_date": null,
        "contract_id": 71
      }
    ],
    "total": 2
  },
  "message": "OK",
  "error": null
}
```

**Código de estado:** `201 Created`

---

# Posibles errores

Todos los errores de esta ruta usan el envoltorio común:

```json
{
  "success": false,
  "data": null,
  "message": "<mensaje>",
  "error": "HTTPException"
}
```

## Errores del campo `contracts`

| Mensaje                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------- |
| `El campo contracts no es un JSON válido`                                                                                       |
| `El campo contracts debe ser una lista`                                                                                         |
| `El campo contracts tiene una entrada inválida (posición {n}): cada una lleva identification_number y contract_id`              |
| `El campo contracts trae dos contratos para la cédula {cédula}`                                                                 |

**Código de estado:** `400 Bad Request`

## Errores del archivo

| Mensaje                                                                  | Cuándo ocurre                                   |
| ------------------------------------------------------------------------ | ----------------------------------------------- |
| `The file could be a Excel (.xlsx o .xls)`                               | El archivo no tiene extensión `.xlsx` ni `.xls` |
| `El archivo debe tener 4 columnas: nombre, cédula, concepto y valor`     | El archivo tiene menos de 4 columnas            |
| `El archivo no contiene filas para procesar`                             | El archivo no tiene filas de datos              |

**Código de estado:** `400 Bad Request`

## Errores de fila

Cuando una o más filas tienen error, el mensaje trae el total y el detalle de cada fila, separados por ` | `. El número de fila es el del Excel, contando el encabezado como fila 1.

```text
No se cargó ninguna provisión: 2 de 3 filas tienen errores. Fila 2: el concepto 'cesantia' no existe | Fila 4: la cédula 1000000002 no trae contrato en contracts
```

Errores posibles por fila (una fila puede traer varios, separados por `; `):

| Texto                                                      |
| ---------------------------------------------------------- |
| `falta el NIT de la empresa`                               |
| `cédula inválida '{valor}'`                                |
| `valor inválido '{valor}'`                                 |
| `falta el nombre del concepto`                             |
| `el concepto '{nombre}' no existe`                         |
| `la cédula {cédula} no trae contrato en contracts`         |

**Código de estado:** `400 Bad Request`

## Header `company-nit` inválido o ausente

```json
{
  "success": false,
  "data": null,
  "message": "<detalle de la validación>",
  "error": "Validation error"
}
```

**Código de estado:** `422 Unprocessable Entity`
