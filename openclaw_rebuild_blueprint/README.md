# OpenClaw Rebuild Blueprint

Blueprint limpio para reconstruir `Vulcano` desde cero con:

- `Vulcano` como CEO/orquestador principal
- subagentes especializados por función de negocio
- acceso a Google solo via `api-gateway`
- memoria operativa disciplinada
- cadencia de turnaround enfocada en caja, margen y ventas

## Objetivo

Evitar el patrón que rompió la instancia anterior:

- prompts mezclados con configuración técnica volátil
- modelo hardcodeado dentro de memoria/prompts
- sesiones viejas contaminando el runtime
- decisiones de negocio dispersas en chats

## Principios de reconstrucción

1. `AGENTS.md`, `SOUL.md` y `MEMORY.md` definen identidad y gobierno, no credenciales ni modelos exactos.
2. `api-gateway` es el único camino autorizado para Google.
3. autenticación, canales, rutas y modelo por defecto viven fuera del prompt, en config/env del runtime.
4. el CEO decide; los subagentes ejecutan y reportan.
5. toda acción relevante deja rastro en memoria estructurada.

## Estructura

```text
openclaw_rebuild_blueprint/
├── README.md
├── AGENTS.md
├── SOUL.md
├── MEMORY.md
├── IDENTITY.md
├── USER.md
├── TOOLS.md
├── HEARTBEAT.md
├── docs/
│   ├── OPERATING_MODEL.md
│   ├── TURNAROUND_90D_PLAN.md
│   └── REDEPLOY_CHECKLIST.md
├── memory/
│   └── templates/
│       ├── DAILY_LOG_TEMPLATE.md
│       ├── WEEKLY_BUSINESS_REVIEW_TEMPLATE.md
│       └── DECISION_LOG_TEMPLATE.md
└── skills/
    ├── google-business-ops/
    │   └── SKILL.md
    └── profit-war-room/
        └── SKILL.md
```

## Uso recomendado

1. Copiar este contenido al nuevo `/data/workspace`.
2. Rehacer auth/config/channels desde cero.
3. Instalar o restaurar las skills reales que conecten con `api-gateway`.
4. Poblar `TOOLS.md` con IDs/URLs no secretas del negocio.
5. Empezar con la cadencia del plan de 90 días.

## No reutilizar

- `data/.openclaw/agents/main/sessions/*`
- `.usage-cost-cache.json`
- `auth-state.json`
- índices de sesiones anteriores
- overrides de modelo embebidos en prompts

