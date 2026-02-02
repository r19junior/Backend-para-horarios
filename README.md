# HorarioU Backend

Este repositorio contiene el **backend del proyecto HorarioU**,
encargado de generar archivos **iCalendar (.ics)** a partir de datos de
horarios académicos, permitiendo su importación directa en Google
Calendar y otros sistemas de calendario compatibles.

El backend está desarrollado en **Python** y no depende de APIs externas
ni autenticación de terceros.

------------------------------------------------------------------------

## Objetivo

Generar automáticamente un archivo `.ics` que represente el horario
universitario de un estudiante, incluyendo eventos recurrentes
semanales, a partir de una fuente de datos estructurada en formato JSON.

------------------------------------------------------------------------

## Justificación Técnica

El uso del estándar **iCalendar (RFC 5545)** permite:

-   Compatibilidad con múltiples plataformas de calendario
-   Eliminación de dependencias con Google Calendar API
-   Mayor seguridad (sin OAuth ni acceso a cuentas)
-   Fácil integración en sistemas institucionales
-   Simplicidad de mantenimiento

Este enfoque es ideal para entornos académicos y proyectos
universitarios.

------------------------------------------------------------------------

## Tecnologías Utilizadas

-   Python 3
-   Librerías estándar:
    -   json
    -   datetime
-   Formato de salida: iCalendar (.ics)

No se utilizan frameworks ni dependencias externas.

------------------------------------------------------------------------

## Estructura del Backend

    backend/
    │
    ├── generate_ics.py
    ├── horario.json
    └── horario.ics

------------------------------------------------------------------------

## Modelo de Datos

``` json
{
  "curso": "String",
  "dia": "MO | TU | WE | TH | FR",
  "inicio": "HH:MM",
  "fin": "HH:MM",
  "aula": "String"
}
```

------------------------------------------------------------------------

## Ejecución

``` bash
python generate_ics.py > horario.ics
```

------------------------------------------------------------------------

## Seguridad

-   No se utilizan tokens ni claves
-   No se accede a datos privados
-   El usuario mantiene control total del calendario

------------------------------------------------------------------------

## Licencia

Proyecto desarrollado con fines académicos y educativos.
