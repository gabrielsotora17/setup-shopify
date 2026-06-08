# Paso 2 — Configurar los 70 scopes Admin API

## Contexto importante

Los **scopes** son los permisos que Claude tendrá sobre la tienda. Con los 70 scopes que vamos a configurar, Claude puede leer/escribir productos, órdenes, clientes, themes (incluyendo código Liquid/JS/CSS), inventory, marketing, descuentos, fulfillments, etc.

**Hallazgo crítico:** `write_theme_code` es un scope **separado** de `write_themes`. Sin `write_theme_code`, Claude solo puede listar/duplicar/cambiar el tema activo, **pero NO editar archivos Liquid/JS/CSS**. Por eso lo incluimos.

**Si la tienda NO tiene Shopify Payments activado**, hay que usar la versión de 67 scopes (`assets/scopes-sin-payments.txt`) en vez de los 70. Los 3 scopes que se quitan son:
- `read_shopify_payments_payouts`
- `read_shopify_payments_disputes`
- `write_shopify_payments_disputes`

## Antes de empezar — pregunta al estudiante

> ¿Tu tienda tiene **Shopify Payments** activado? (Si no estás seguro, dime "no estoy seguro" y vamos con la versión sin Payments — siempre puedes agregar esos scopes después).

Según la respuesta:
- **Sí tiene Shopify Payments** → usar `assets/scopes.txt` (70 scopes)
- **No / no estoy seguro** → usar `assets/scopes-sin-payments.txt` (67 scopes)

## Lo que debes decirle al estudiante

Lee el archivo correspondiente con `Read` y muéstrale el contenido en un bloque de código para que lo copie. Mensaje sugerido:

> **Paso 2 de 8 — Configurar los scopes**
>
> En el Dev Dashboard, abre tu app "Claude" y ve a **Configuration / Versiones** (puede aparecer como "App configuration" o "Versions").
>
> Busca la sección **"Access scopes"** (Acceso/Alcances). Vas a ver un campo donde puedes pegar scopes separados por coma.
>
> Copia y pega exactamente esto:
>
> ```
> [PEGA AQUÍ EL CONTENIDO DE assets/scopes.txt o assets/scopes-sin-payments.txt]
> ```
>
> Shopify validará cada scope. Si alguno aparece en rojo, dime cuál y lo revisamos.
>
> Cuando todos queden válidos (sin rojo), guarda los cambios. Dime "scopes configurados" y avanzamos.

## Cuando confirme

Léele el archivo `steps/03-instalar-app.md` y sigue.

## Si reporta problemas comunes

- **"Aparece [scope] en rojo"** → Pídele el nombre exacto del scope rojo. La lista que te pasamos está validada al 2026-05, pero Shopify a veces renombra scopes. Si es uno que ya no existe, le quitas ese y continúan.
- **"No encuentro la sección Access scopes"** → Puede estar en `Configuration → Distribution & permissions` o en `Versions → New version → Access`. Que mire en ambas pestañas.
- **"Pide crear una versión nueva primero"** → OK, que cree la versión "v1" y dentro de la versión configura los scopes. Eso es parte del paso 3 también.
