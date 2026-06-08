# Paso 5 — Generar access token (Client Credentials flow)

## Contexto importante

Con Client ID + Client Secret, hacemos un POST al endpoint de OAuth de Shopify y obtenemos un **access token** (`shpat_...`) que tiene **TTL ~24 horas** (86399 segundos). No hay refresh token: cuando expire, se vuelve a llamar el mismo endpoint.

El script `scripts/generate-shopify-token.sh` automatiza esto: lee `.env`, llama al endpoint, parsea la respuesta y guarda el token de vuelta en `.env`.

## Lo que debes hacer

### Paso 5a — Verificar el script

Asegúrate de que el script `scripts/generate-shopify-token.sh` está en la carpeta del proyecto del estudiante o accesible vía la skill. Confirma que tiene permisos de ejecución:

```bash
chmod +x setup-cod-stack/scripts/generate-shopify-token.sh
```

### Paso 5b — Ejecutar el script

Dile al estudiante:

> **Paso 5 de 8 — Generar el access token de Shopify**
>
> Voy a correr el script que genera tu access token usando las credenciales que ya guardaste en `.env`. El token expira cada ~24 horas, así que cuando se venza solo vuelves a correr este mismo script.

Ejecuta:

```bash
bash /ruta/a/setup-cod-stack/scripts/generate-shopify-token.sh
```

El script debe:
1. Cargar `.env`
2. Hacer `POST` al endpoint `https://${SHOPIFY_STORE_DOMAIN}/admin/oauth/access_token`
3. Extraer `access_token`, `expires_in` de la respuesta
4. Actualizar `.env` con `SHOPIFY_ACCESS_TOKEN`, `SHOPIFY_TOKEN_GENERATED_AT`, `SHOPIFY_TOKEN_EXPIRES_IN`, `SHOPIFY_API_VERSION`

### Paso 5c — Verificar (sin imprimir el token)

Lee `.env` con `Read` y confirma:
- `SHOPIFY_ACCESS_TOKEN` empieza con `shpat_`
- `SHOPIFY_TOKEN_GENERATED_AT` tiene fecha de hoy
- `SHOPIFY_API_VERSION` está poblado (default: `2026-04`)

**NO imprimas el token en el chat.** Solo dile:

> Token generado correctamente. Empieza con `shpat_` y expira en 24 horas. Cuando se venza, corre el mismo script de nuevo.

### Paso 5d — Test rápido

Ejecuta el script `scripts/test-shopify.sh` para validar que el token funciona:

```bash
bash /ruta/a/setup-cod-stack/scripts/test-shopify.sh
```

Debe responder con la info de la tienda (nombre, dominio, plan, moneda, etc.). Si responde 401 Unauthorized, hay algo mal con scopes o instalación.

Reporta al estudiante:

> ✅ Conexión Admin API verificada. Tu tienda responde correctamente:
> - Nombre: [shop name]
> - Plan: [plan]
> - Moneda: [currency]
>
> Avanzamos al paso 6.

## Cuando confirme

Léele el archivo `steps/06-shopify-dev-mcp.md` y sigue.

## Si reporta problemas comunes

- **HTTP 400 con `"error": "invalid_client"`** → Client ID o Secret mal copiado. Pídele revisar `.env` (sin pegar valores en chat). Probable causa: espacio extra al inicio/final del valor.
- **HTTP 400 con `"error": "application_cannot_be_found"`** → La app no está instalada en la tienda. Volver al paso 3 y re-instalar.
- **HTTP 401 al hacer `GET /shop.json`** → Token sí se generó pero no tiene los scopes que esperamos. Verificar que la versión activa de la app es la que tiene los 70 scopes (paso 3) y re-instalar.
- **`curl: command not found`** → Raro en Mac/Linux. En Windows asegúrate de estar en WSL, no PowerShell.
- **"El script da error de syntax"** → Verifica que `chmod +x` se aplicó. En zsh viejo puede dar problemas con `set -a; source`. Si pasa, llamar explícitamente con `bash` (no `sh`).
