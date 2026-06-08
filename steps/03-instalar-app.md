# Paso 3 — Publicar versión + instalar app en la tienda

## Contexto importante

En el Dev Dashboard, la configuración de scopes vive en **versiones**. Para que los scopes "tomen efecto" en una tienda, hay que:

1. **Crear una versión** (si no se creó automáticamente al guardar scopes).
2. **Release / Publish** esa versión.
3. **Instalar (o re-instalar) la app** en la tienda — esto es lo que conecta los scopes con un access token usable.

Si en el futuro cambian los scopes (agregar/quitar), el flujo es: nueva versión → release → **re-instalar** (Shopify pide re-aprobación del merchant porque cambió el alcance).

## Lo que debes decirle al estudiante

> **Paso 3 de 8 — Publicar e instalar la app**
>
> Dentro de la app "Claude" en el Dev Dashboard:
>
> 1. Ve a la pestaña **Versions** (Versiones).
> 2. Si no hay una versión con tus scopes, click en **Create version** o **New version**. Ponle nombre: `claude-full-admin-v1`. Confirma que los scopes están dentro.
> 3. Click en **Release** (Publicar) la versión. Esto la marca como activa.
> 4. Ahora ve a la pestaña principal de la app y busca **Install** o **Test on a development store**.
> 5. Selecciona tu tienda de la lista, instala la app.
> 6. Shopify te muestra una pantalla de aprobación con todos los scopes. Click en **Install app** (Aprobar).
>
> Cuando la app aparezca instalada, dime "instalada" y avanzamos.

## Cuando confirme

Léele el archivo `steps/04-credenciales-env.md` y sigue.

## Si reporta problemas comunes

- **"No me deja instalar / pide tienda no listada"** → Su Dev Dashboard puede no estar conectado a la organización dueña de la tienda. Pídele que confirme que está logeado con la misma cuenta dueña de la tienda.
- **"Sale error 'application_cannot_be_found'"** → Suele aparecer al generar el token (paso 5), no al instalar. Si lo ve aquí, que pruebe re-cargar la página y volver a instalar.
- **"La instalación quedó en pending"** → Esperar 30-60 segundos. Si sigue pending, refrescar.
- **"Tengo varias tiendas, ¿cuál elijo?"** → La que va a usar para sus landings COD (puede ser dev store o producción).
