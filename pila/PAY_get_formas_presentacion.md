# Obtener formas de presentación PILA

## Objetivo

Documentar la ruta que devuelve las formas de presentación permitidas para la generación del archivo PILA.

---

## Endpoint

```http
GET /pila/formas-presentacion
```

---

## Descripción

Consulta el catálogo de formas de presentación que pueden utilizarse al generar el TXT de PILA.

---

## Ejemplo de Request

```http
GET /pila/formas-presentacion
```

---

## Ejemplo de Respuesta Exitosa

```json
{
  "success": true,
  "data": [
    {
      "codigo": "U",
      "descripcion": "Único: Cuando el aportante no tiene más de veinte (20) sucursales, o no cuenta con sucursales en más de cinco (5) ciudades y decide presentar una sola planilla integrada."
    },
    {
      "codigo": "C",
      "descripcion": "Consolidado: Cuando el aportante tiene más de veinte (20) sucursales, o cuenta con sucursales en más de cinco (5) ciudades y presenta la información de manera consolidada."
    },
    {
      "codigo": "S",
      "descripcion": "Sucursal: Cuando se reporta información específica de una sucursal."
    }
  ],
  "message": "OK",
  "error": null
}
```

El `codigo` es el valor que se envía en el parámetro `presentation_form` de `GET /pila/generate`. Solo con `S` se escriben el código y el nombre de la sucursal en el encabezado del archivo.

---

## Campos esperados

| Campo       | Tipo   | Descripción |
| ----------- | ------ | ----------- |
| codigo      | string | Código de la forma de presentación. |
| descripcion | string | Descripción de la forma de presentación. |
