# Generar archivo TXT PILA

## Objetivo

Documentar la ruta que genera y devuelve el archivo TXT para el Registro Tipo 2 de PILA.

---

## Endpoint

```http
GET /pila/generate
```

---

## Descripción

Genera un archivo plano en formato TXT para PILA a partir de uno o varios períodos, usando los parámetros de empresa, operador, forma de presentación, sucursal y tipo de planilla.

Un mismo período puede producir dos archivos: la planilla de empleados (`E`) y la planilla de estudiantes (`K`). Cada persona va en una sola de las dos.

---

## Headers

| Parámetro    | Tipo   | Obligatorio | Descripción |
| ------------ | ------ | ----------- | ----------- |
| company_nit  | string | Sí          | NIT de la compañía. |

---

## Query Params

| Parámetro         | Tipo   | Obligatorio | Descripción |
| ----------------- | ------ | ----------- | ----------- |
| period_ids        | array  | Sí          | IDs de los períodos a consolidar. |
| operador          | string | SI          | Código del operador PILA. (OBTENER LAS POSIBLES OPCIONES EN SU RUTA) |
| presentation_form | string | SI          | Forma de presentación.(OBTENER LAS POSIBLES OPCIONES EN SU RUTA) |
| branch_code       | string | No          | Código de la sucursal. Por defecto vacío. Ver «Sucursal». |
| branch_name       | string | No          | Nombre de la sucursal. Por defecto vacío. Ver «Sucursal». |
| form_type         | string | No          | Tipo de planilla: `E` (por defecto) o `K`. Ver «Tipo de planilla». |

---

## Tipo de planilla (`form_type`)

| Valor | Planilla    | Personas que incluye |
| ----- | ----------- | -------------------- |
| E     | Empleados   | Todas las personas con nómina en los períodos, **menos** las de tipo de cotizante 23. Es el valor por defecto. |
| K     | Estudiantes | **Solo** las personas con tipo de cotizante 23 (estudiantes que solo aportan a riesgos laborales, Decreto 055 de 2015). |

- El tipo de cotizante es el campo `tipo_cotizante` que Luciana devuelve en la consulta del empleado.
- El valor se lee sin distinguir mayúsculas de minúsculas y sin espacios en los extremos (`k` equivale a `K`).
- Sin el parámetro se genera la planilla `E`.
- El parámetro se llamaba `tipo_planilla`. Ese nombre **ya no se lee**: quien lo envíe recibe la planilla `E`.
- Los valores admitidos son los que devuelve `GET /pila/tipos-planilla`.

### Registro del estudiante en la planilla K

El registro del cotizante 23 lleva solo riesgos laborales: sin fondo ni días de pensión, sin EPS ni días de salud, sin caja de compensación ni parafiscales, aunque su contrato tenga esas entidades. El IBC de riesgos es un salario mínimo proporcional a los días, con la tarifa de su clase de riesgo.

### Encabezado del archivo

| Dato del encabezado          | Planilla E                                   | Planilla K                                      |
| ---------------------------- | -------------------------------------------- | ----------------------------------------------- |
| Tipo de planilla             | `E`                                          | `K`                                             |
| Número total de cotizantes   | Personas incluidas en este archivo           | Personas incluidas en este archivo              |
| Valor total de la nómina     | Suma del IBC de caja de los registros        | Suma del IBC de riesgos de los registros        |

---

## Sucursal (`branch_code` y `branch_name`)

Los dos parámetros son opcionales. El motor los usa tal como llegan:

| Forma de presentación | Qué se escribe en el encabezado |
| --------------------- | ------------------------------- |
| `S` (sucursal)        | El `branch_code` y el `branch_name` enviados. Si no se envían, los dos campos van vacíos. |
| `U` o `C`             | Los dos campos van vacíos, aunque se envíen. |

El motor no busca la sucursal en otra fuente cuando no se envía.

---

## Ejemplo de Request

Planilla de empleados (valor por defecto):

```http
GET /pila/generate?period_ids=12&period_ids=13&operador=88&presentation_form=S&branch_code=2525&branch_name=SUCURSAL%20PRINCIPAL
```

Planilla de estudiantes:

```http
GET /pila/generate?period_ids=12&period_ids=13&operador=88&presentation_form=U&form_type=K
```

---

## Ejemplo de Respuesta Exitosa

Se devuelve un archivo adjunto con tipo:

```text
text/plain; charset=latin-1
```

Y los siguientes headers:

```http
Content-Disposition: attachment; filename="NOVIEMBRE_2026_EMPRESA_EJEMPLO_S.A.S._PILA.TXT"
alerts: ["El empleado NOMBRE APELLIDO con cédula 1000000001 fue contratado y no se encuentra en el arcchivo generado para los períodos [12, 13], verificar si debe estar incluido."]
Access-Control-Expose-Headers: Content-Disposition, information
```

### Nombre del archivo

Se arma con la descripción de los períodos, el nombre de la empresa y un sufijo; después se reemplazan los espacios y las comas por `_` y se pasa todo a mayúsculas.

| Planilla | Sufijo    | Nombre resultante                              |
| -------- | --------- | ---------------------------------------------- |
| E        | `_PILA`   | `<DESCRIPCIÓN>_<EMPRESA>_PILA.TXT`             |
| K        | `_PILA_K` | `<DESCRIPCIÓN>_<EMPRESA>_PILA_K.TXT`           |

Cuando se consolidan varios períodos, la descripción es la de todos ellos unida.

### Header `alerts`

Lista en formato JSON (texto) con los avisos de personas que ingresaron a la empresa y no tienen nómina en los períodos consultados.

| Caso                         | Valor del header |
| ---------------------------- | ---------------- |
| Sin avisos                   | `[]`             |
| Con avisos                   | Arreglo de textos, uno por persona |

Texto de cada aviso, tal como lo arma el motor:

```text
El empleado {nombre completo} con cédula {cédula} fue contratado y no se encuentra en el arcchivo generado para los períodos {period_ids}, verificar si debe estar incluido.
```

- Las personas se obtienen de Luciana (`/employees/hired`) con las fechas de inicio y fin de los períodos consolidados, y se comparan contra todas las nóminas de esos períodos.
- La comparación no depende de `form_type`: el header trae los mismos avisos en la planilla `E` y en la `K`.
- Los caracteres que no son ASCII viajan escapados (`é`), por ser un header.
- Los avisos no impiden generar el archivo.

---

## Posibles errores

Los errores sí se devuelven en formato JSON, con el envoltorio común:

```json
{
  "success": false,
  "data": null,
  "message": "<mensaje>",
  "error": "HTTPException"
}
```

| Código | Cuándo ocurre | Mensaje |
| ------ | ------------- | ------- |
| 422    | `form_type` con un valor que no está en el catálogo | `Tipo de planilla no admitido: {valor}. Válidos: E, K` |
| 422    | `operador` o `presentation_form` con un valor que no está en su catálogo, o falta un parámetro obligatorio | Detalle de la validación (`error`: `Validation error`) |
| 404    | No existe la empresa del NIT | `Company with NIT {company_nit} not found` |
| 404    | No hay nóminas en los períodos | `Not found payrolls for periods {period_ids} and company {company_nit}` |
| 404    | Ninguna persona de los períodos corresponde a la planilla pedida (por ejemplo, `K` sin cotizantes 23) | `Ninguna persona de los períodos {period_ids} va en la planilla {E o K}.` |
| 422    | Novedades del período sin fecha de inicio o de fin | `Imposible construir el archivo PILA: {n} novedades no tienen fecha de inicio o de fin.` seguido de una línea por novedad |
| 422    | Empleados con datos incompletos o que no se pudieron consultar en Luciana | `Imposible construir el archivo PILA: {n} de {total} empleados tienen datos incompletos.` seguido de una línea por empleado |

---

## Notas

- La respuesta no viene en formato JSON, sino como archivo descargable.
- El nombre del archivo se genera en el backend.
- El contenido va en `latin-1`: se quitan las tildes y se conserva la `Ñ`.
- Para presentar las dos planillas de un período hay que llamar la ruta dos veces: una con `form_type=E` (o sin el parámetro) y otra con `form_type=K`.
