# Obtener operadores PILA

## Objetivo

Documentar la ruta que devuelve los códigos y nombres de los operadores de información habilitados para el proceso PILA.

---

## Endpoint

```http
GET /pila/operadores
```

---

## Descripción

Consulta el catálogo de operadores disponibles para identificar el remitente o responsable asociado al archivo PILA.

---

## Ejemplo de Request

```http
GET /pila/operadores
```

---

## Ejemplo de Respuesta Exitosa

```json
{
  "success": true,
  "data": [
    { "codigo": "84", "nombre": "APORTES_EN_LINEA" },
    { "codigo": "89", "nombre": "ARUS" },
    { "codigo": "78", "nombre": "MI_PLANILLA" },
    { "codigo": "83", "nombre": "SOI" },
    { "codigo": "88", "nombre": "SIMPLE" },
    { "codigo": "90", "nombre": "A_TU_PAGO" }
  ],
  "message": "OK",
  "error": null
}
```

El `codigo` es el valor que se envía en el parámetro `operador` de `GET /pila/generate`. El `nombre` es el identificador interno del operador, en mayúsculas y con `_`.

---

## Campos esperados

| Campo   | Tipo   | Descripción |
| ------- | ------ | ----------- |
| codigo  | string | Código del operador. |
| nombre  | string | Nombre del operador. |
