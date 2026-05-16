# Deploy To Railway

## Recommended Path

Usa el template oficial de OpenClaw en Railway y luego carga este workspace limpio.

## Step 1: Create the Railway project

1. Abre el template oficial de OpenClaw en Railway.
2. Crea un proyecto nuevo.
3. Espera a que Railway cree el servicio.

## Step 2: Configure required Railway settings

### Public Networking

- habilita `HTTP Proxy`
- puerto: `8080`

### Volume

- agrega un volumen
- mount path: `/data`

### Service Variables

Configura como mínimo:

```env
OPENCLAW_GATEWAY_PORT=8080
OPENCLAW_GATEWAY_TOKEN=<secret-largo-y-unico>
OPENCLAW_STATE_DIR=/data/.openclaw
OPENCLAW_WORKSPACE_DIR=/data/workspace
```

Luego agrega tus secretos reales, por ejemplo:

```env
OPENROUTER_API_KEY=<tu_api_key>
```

Si usarás Telegram:

```env
TELEGRAM_BOT_TOKEN=<tu_bot_token>
```

## Step 3: First boot

1. despliega
2. abre el dominio público de Railway
3. entra a:

```text
https://<tu-dominio-railway>/openclaw
```

4. autentícate con `OPENCLAW_GATEWAY_TOKEN`

## Step 4: Load the new workspace

Tu objetivo es dejar estos archivos dentro de:

```text
/data/workspace
```

### Preferred method

Sube este blueprint a un repo GitHub privado y luego, desde Railway Shell:

```bash
cd /data
mv workspace workspace.bak.$(date +%F-%H%M%S) || true
git clone <tu-repo-privado-o-publico> workspace
```

Si el repo contiene una carpeta raíz distinta, copia solo el blueprint:

```bash
mkdir -p /data/workspace
cp -R <origen>/* /data/workspace/
```

## Step 5: Fill business-specific files

Antes de operar:

1. completa `USER.md`
2. completa `TOOLS.md`
3. valida `MEMORY.md`
4. instala o restaura tus skills reales

## Step 6: Configure Google through API Gateway

No montes Google localmente.

Haz esto:

1. configura tu conector/app de Google en el `api-gateway`
2. prueba lectura sobre una hoja no crítica
3. valida permisos de escritura solo donde aplique
4. deja los aliases/rutas en `TOOLS.md`

## Step 7: Create the operating cadence

Después del arranque:

1. prueba a `Vulcano`
2. prueba a `MERCURIO` leyendo ventas
3. prueba a `ATLAS` produciendo forecast de caja
4. crea tu primer `Daily Log`
5. agenda tu primer `WBR`

## Step 8: Do not restore old broken state

No copies:

- sesiones viejas
- `auth-state.json`
- `.usage-cost-cache.json`
- archivos de override viejos

Sí puedes reconstruir manualmente:

- prompts
- memoria de largo plazo
- skills
- assets del workspace

