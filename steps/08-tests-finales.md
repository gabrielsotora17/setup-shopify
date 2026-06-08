# Paso 8 — Tests finales y cierre

## Contexto

Aquí validamos que todo el stack está funcional antes de cerrar.

## Test 1 — Shopify Admin API

```bash
bash /ruta/a/setup-cod-stack/scripts/test-shopify.sh
```

Debe retornar info de la tienda (200 OK). Si retorna 401, regenerar token (paso 5b).

## Test 2 — Conteo productos / órdenes

Para confirmar scopes amplios:

```bash
set -a; source .env; set +a
curl -s "https://${SHOPIFY_STORE_DOMAIN}/admin/api/${SHOPIFY_API_VERSION}/products/count.json" \
  -H "X-Shopify-Access-Token: ${SHOPIFY_ACCESS_TOKEN}"

curl -s "https://${SHOPIFY_STORE_DOMAIN}/admin/api/${SHOPIFY_API_VERSION}/orders/count.json?status=any" \
  -H "X-Shopify-Access-Token: ${SHOPIFY_ACCESS_TOKEN}"
```

Ambas deben retornar `{"count": N}` (puede ser 0 en tienda nueva).

## Test 3 — Themes API

Para confirmar que `read_themes` y `write_themes` funcionan:

```bash
curl -s "https://${SHOPIFY_STORE_DOMAIN}/admin/api/${SHOPIFY_API_VERSION}/themes.json" \
  -H "X-Shopify-Access-Token: ${SHOPIFY_ACCESS_TOKEN}" | head -c 500
```

Debe listar los themes instalados (al menos el theme "Dawn" por defecto).

## Test 4 — Shopify Dev MCP

Si el MCP cargó al abrir Claude Code, debes poder llamar (esto solo funciona dentro de Claude Code, no por bash):

```
mcp__shopify-dev-mcp__search_docs (query="themeFilesUpsert")
```

Debe retornar documentación. Si no, el MCP no cargó — pídele al estudiante reabrir Claude Code.

## Test 5 — Gemini API

```bash
set -a; source .env; set +a
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=${GEMINI_API_KEY}" | head -c 200
```

Debe responder con JSON listando modelos.

## Mensaje de cierre

Cuando los 5 tests pasen, dale al estudiante este mensaje literal:

> ✅ **Setup COD Stack completo.**
>
> Tienes funcionando:
>
> - **Shopify Admin API** — token activo (expira en 24h, regenera con `bash scripts/generate-shopify-token.sh`).
> - **70 scopes** (o 67 sin Shopify Payments) cubriendo productos, órdenes, themes (incluye `write_theme_code` para editar Liquid/JS/CSS), inventory, marketing, fulfillments, etc.
> - **Shopify Dev MCP** — docs y schemas GraphQL en contexto al abrir Claude Code aquí.
> - **Google Gemini API** — lista para generar imágenes de producto, hero, lifestyle, infografías.
>
> ## Lo único que queda pendiente: elegir el theme base
>
> Para construir tus páginas de venta, necesitas un theme base. Las 3 opciones más recomendadas para dropshipping COD LATAM:
>
> 1. **Dawn (oficial Shopify, MIT)** — base estándar, OS 2.0 nativo, mantenido por Shopify. Recomendado si es tu primer theme.
>    https://github.com/Shopify/dawn
>
> 2. **archetype-themes/reference-theme** — arquitectura component-first, mejor para gestionar múltiples tiendas con código compartido.
>    https://github.com/archetype-themes/reference-theme
>
> 3. **TrellisCommerce/shopify-tailwind-starter-base** — Dawn + Tailwind + Prettier. Mejor experiencia para que Claude Code escriba el código (el LLM se entiende mejor con Tailwind).
>    https://github.com/TrellisCommerce/shopify-tailwind-starter-base
>
> Cuando elijas, dime: **"vamos a empezar el theme con [nombre]"** y arrancamos a clonar el repo, configurar la estructura `cod-landings-lib`, y construir las primeras secciones (hero, beneficios, comparativa, urgencia, form COD).
>
> ---
>
> **Recordatorios importantes:**
>
> - El access token de Shopify dura 24h. Cuando se venza, corre `bash scripts/generate-shopify-token.sh`.
> - Tu `.env` tiene tus credenciales — está en `.gitignore`, NO lo subas a git ni lo compartas.
> - Si rotas el Client Secret en Shopify, vacía `SHOPIFY_ACCESS_TOKEN=` en `.env` y regenera.

## Después del cierre

Si el estudiante hace una pregunta de seguimiento que NO sea sobre elegir theme, contesta normalmente. La skill termina su rol cuando el setup está completo. La construcción del theme es otra fase (no parte de esta skill).
