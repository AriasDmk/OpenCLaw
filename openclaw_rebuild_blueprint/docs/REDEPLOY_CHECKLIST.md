# Redeploy Checklist

## 1. Workspace

- copiar este blueprint a `/data/workspace`
- validar que `AGENTS.md`, `SOUL.md` y `MEMORY.md` cargan correctamente
- poblar `TOOLS.md`

## 2. Secrets and Auth

- recrear auth del proveedor de modelos
- recrear auth del `api-gateway`
- no restaurar auth previa desde backup

## 3. Channels

- reconfigurar Telegram/webchat desde cero
- probar mensajes simples antes de habilitar automatismos

## 4. Google via API Gateway

- verificar app/connector
- verificar cuenta autorizada
- probar lectura sobre hoja de ventas
- probar una escritura controlada sobre hoja de prueba

## 5. Model Policy

- definir modelo por defecto en config/env
- evitar IDs hardcodeados en prompts o memoria
- documentar la política, no el ID exacto

## 6. Smoke Tests

1. `Vulcano` responde en canal principal
2. `MERCURIO` puede leer ventas por `api-gateway`
3. `ATLAS` puede producir forecast de caja desde fuente autorizada
4. `MINERVA` puede producir WBR base

## 7. Go-Live Criteria

- auth estable
- canal estable
- lectura Google estable
- memoria actualizable
- cadencia diaria y semanal definida

