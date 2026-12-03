# Obtener tipos de planilla PILA

## Objetivo

Documentar la ruta que devuelve los tipos de planilla soportados por el proceso PILA.

---

## Endpoint

```http
GET /pila/tipos-planilla
```

---

## Descripción

Consulta el catálogo de tipos de planilla que pueden usarse al generar el archivo TXT de PILA.

---

## Ejemplo de Request

```http
GET /pila/tipos-planilla
```

---

## Ejemplo de Respuesta Exitosa

```json
{
  "success": true,
  "data": [
    {
      "codigo": "E",
      "descripcion": "Empleadores/Empresas: Diseñada para que las empresas paguen los aportes de sus empleados vinculados mediante contrato laboral."
    },
    {
      "codigo": "K",
      "descripcion": "Estudiantes: Para los estudiantes en práctica que solo aportan a riesgos laborales (cotizante 23, Decreto 055 de 2015). Van aparte de la planilla de empleados."
    }
  ],
  "message": "OK",
  "error": null
}
```

El catálogo tiene hoy dos tipos: `E` y `K`. El `codigo` es el valor que se envía en el parámetro `form_type` de `GET /pila/generate`; cualquier otro valor se rechaza allá con `422`.

---

## Campos esperados

| Campo       | Tipo   | Descripción |
| ----------- | ------ | ----------- |
| codigo      | string | Código del tipo de planilla. |
| descripcion | string | Descripción del tipo de planilla. |
