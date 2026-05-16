---
name: google-business-ops
description: Use when the agent must read or update Google Sheets, Drive, or Gmail for business operations, but only through api-gateway or the approved Google connector. Never use local google-sheet-api, credentials.json, or direct local auth flows.
---

# Google Business Ops

## Purpose

Usar Google como sistema operativo de negocio sin romper gobernanza ni auth.

## Mandatory Rules

1. Toda operación Google pasa por `api-gateway` o el conector Google aprobado.
2. Nunca usar `google-sheet-api` local.
3. Nunca buscar `credentials.json`.
4. Leer antes de escribir.
5. Toda escritura en activos críticos debe dejar rastro en memoria o log diario.

## Default Workflow

1. identificar activo:
   - ventas
   - inventario
   - gastos
   - cartera
   - dashboard WBR
2. confirmar cuenta o alias aprobada
3. usar la ruta del `api-gateway`
4. traer solo el rango o entidad necesaria
5. validar columnas, tipos y periodo
6. ejecutar análisis o cambio
7. registrar resultado e impacto

## When To Stop

Detener y escalar al usuario si:

- no está clara la cuenta Google
- no está claro el activo destino
- la escritura puede corromper el source of truth
- el conector no devuelve estructura consistente

## Business Outputs

Cuando esta skill se use, el resultado debe terminar en una de estas formas:

- reporte ejecutivo
- actualización controlada de hoja
- alerta de datos
- tarea para otro subagente

