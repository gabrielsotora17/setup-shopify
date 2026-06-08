# Paso 4 — Crear `.env` y guardar Client ID + Client Secret

## Contexto importante — REGLA CRÍTICA

**Las credenciales NUNCA pasan por el chat.** El estudiante NO te pega el Client ID o el Client Secret en el mensaje. El flujo es:

1. Tú creas el archivo `.env` con `Edit` o `Write`, dejando placeholders.
2. Le dices al estudiante exactamente qué línea editar y qué valor pegar.
3. Esperas a que confirme que pegó los valores.
4. Cuando los necesites usar, los lees con `Read` (NUNCA echo de vuelta al chat).

Si el estudiante por error pega un secret en el chat, recuérdale que eso queda en historial y mejor que lo regenere desde Shopify.

## Lo que debes hacer

### Paso 4a — Localizar las credenciales en Shopify

Dile al estudiante:

> **Paso 4 de 8 — Guardar credenciales en `.env`**
>
> En el Dev Dashboard, abre tu app "Claude" y ve a:
> **Settings → Credentials** (o "Acceso a la API")
>
> Vas a ver dos campos:
> - **Client ID** (32 caracteres hexadecimales)
> - **Client Secret** (empieza con `shpss_...`)
>
> Cópialos a un lugar temporal seguro (NO los pegues en el chat). Avísame cuando los tengas a la mano.

### Paso 4b — Crear el `.env` con placeholders

Cuando confirme, crea el archivo `.env` en la carpeta del proyecto. Usa la plantilla `assets/env.template`:

```bash
# Crear .env desde la plantilla
cp /ruta/a/setup-cod-stack/assets/env.template .env
```

O directamente con `Write` poniendo el contenido de la plantilla.

**Importante:** también crea o actualiza un `.gitignore` en la raíz del proyecto con:

```
.env
*.log
.DS_Store
```

### Paso 4c — Guiar al estudiante a llenar el `.env`

Dile:

> Listo, creé el archivo `.env` en tu proyecto.
>
> Ábrelo con tu editor (VS Code, Cursor, nano, lo que prefieras). Vas a ver líneas como:
>
> ```
> SHOPIFY_STORE_DOMAIN=tu-tienda.myshopify.com
> SHOPIFY_CLIENT_ID=PEGA_AQUI_TU_CLIENT_ID
> SHOPIFY_CLIENT_SECRET=PEGA_AQUI_TU_CLIENT_SECRET
> ```
>
> Reemplaza los valores así:
>
> 1. `SHOPIFY_STORE_DOMAIN` → el dominio `.myshopify.com` de tu tienda (ej: `mi-tienda.myshopify.com`). Sin `https://`, sin slashes.
> 2. `SHOPIFY_CLIENT_ID` → pega el Client ID que copiaste del Dev Dashboard.
> 3. `SHOPIFY_CLIENT_SECRET` → pega el Client Secret (empieza con `shpss_`).
>
> Guarda el archivo. Cuando esté listo, dime "credenciales guardadas" y avanzamos al paso 5 (generar el access token).

### Paso 4d — Verificar (sin imprimir)

Cuando confirme, lee el `.env` con `Read` y verifica que los 3 valores **NO** sean los placeholders. **NO imprimas los valores en el chat**, solo confirma:

> Verifiqué tu `.env`. Los 3 valores están guardados correctamente. Avanzamos al paso 5.

Si algún valor sigue siendo el placeholder o está vacío, dile cuál y pídele que lo corrija (sin pegarlo en el chat).

## Cuando confirme

Léele el archivo `steps/05-generar-token.md` y sigue.

## Si reporta problemas comunes

- **"No encuentro Client Secret"** → Puede estar en `Settings → Client credentials` o en `Configuration → Access`. En el nuevo Dev Dashboard, los secretos son visibles siempre (no one-time-reveal como en el admin clásico). Si dice que no aparece, que rote el secret (botón "Rotate" o "Generate new secret").
- **"¿Y si pegué el secret en el chat por error?"** → Tranquilo, lo regeneramos: `Settings → Credentials → Secret → Rotate`. Eso invalida el viejo y genera uno nuevo. Repítele el paso 4c con el nuevo valor.
