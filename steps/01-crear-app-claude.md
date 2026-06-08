# Paso 1 — Crear la app "Claude" en Shopify Dev Dashboard

## Contexto importante

Desde el **1 enero 2026**, Shopify ya **NO permite crear nuevas custom apps en el admin clásico** (`Configuración → Aplicaciones → Develop apps`). Toda app nueva debe crearse en el **Dev Dashboard** (`dev.shopify.com/dashboard`).

El Dev Dashboard usa **Client Credentials flow** (server-to-server) — el estudiante obtiene un Client ID + Client Secret, y con eso genera access tokens de ~24h de duración.

## Lo que debes decirle al estudiante (literal)

> **Paso 1 de 8 — Crear la app en Shopify Dev Dashboard**
>
> Necesito que abras: https://dev.shopify.com/dashboard
>
> 1. Inicia sesión con la misma cuenta de Shopify donde tienes tu tienda.
> 2. En el menú izquierdo busca **Apps** y haz click en **Create app** (Crear app).
> 3. Elige **"Create app manually"** (sin plantilla).
> 4. Ponle de nombre: **Claude**
> 5. En "App URL" puedes dejar el placeholder `https://shopify.dev/apps/default-app-home` (no la vamos a usar como app embebida).
> 6. NO marques "Embedded app".
> 7. Crea la app.
>
> Cuando la app aparezca creada en tu dashboard, dime "lista" y avanzamos al paso 2.

## Cuando confirme

Léele el archivo `steps/02-configurar-scopes.md` y sigue.

## Si reporta problemas comunes

- **"No me deja crear apps"** → Probablemente está en Partners Dashboard, no en Dev Dashboard. Confirma que la URL es exactamente `dev.shopify.com/dashboard`.
- **"No veo la opción Create app"** → Pídele que confirme el plan de su tienda. Las dev stores tienen acceso completo, pero algunos planes restringidos pueden requerir upgrade.
- **"Pide verificar identidad"** → Es flujo normal, Shopify pide validación de cuenta. Que complete el flujo y vuelva.

## No avances hasta tener confirmación

El estudiante debe poder decirte: "la app Claude ya está creada en mi Dev Dashboard". Si dice algo ambiguo, pregunta directamente: "¿la app aparece en la lista de apps con el nombre Claude? sí/no".
