# Operating Model

## Executive Design

El agente principal opera como `CEO`, no como asistente generalista.

Eso implica:

- pensamiento por prioridades
- delegación por función
- consolidación ejecutiva
- trazabilidad de decisiones

## Separation of Concerns

### Prompt Layer

Vive en:

- `AGENTS.md`
- `SOUL.md`
- `MEMORY.md`

Contiene:

- identidad
- roles
- políticas
- verdades de negocio

### Runtime Layer

Vive fuera del prompt:

- auth
- canales
- config del gateway
- modelo default
- límites de concurrencia

Contiene lo volátil. No debe persistirse en memoria narrativa.

### Operations Layer

Vive en:

- `memory/templates/`
- `docs/`
- `skills/`
- `TOOLS.md`

Contiene:

- playbooks
- plantillas
- activos del entorno
- instrucciones de trabajo especializadas

## Reporting Cadence

### Diario

- ventas del día
- caja disponible
- alertas de cobranza
- decisión táctica del día

### Semanal

- WBR: ventas, margen, caja, pipeline, inventario
- top 3 riesgos
- top 3 oportunidades
- acciones con dueño

### Mensual

- P&L simplificado
- corte de gasto
- rentabilidad por línea
- plan de crecimiento o poda

## Required KPI Spine

No operar sin estas métricas:

- ventas netas
- margen bruto
- caja disponible
- cuentas por cobrar vencidas
- ticket promedio
- conversión
- ventas por canal
- ventas por SKU/categoría

## Google Integration Policy

Toda operación sobre Google debe seguir este flujo:

1. identificar activo y cuenta
2. usar `api-gateway`
3. leer primero
4. validar estructura
5. escribir solo si la política lo permite
6. registrar impacto en memoria

