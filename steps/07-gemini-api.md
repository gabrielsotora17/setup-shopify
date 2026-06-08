# Paso 7 — Obtener API key de Google Gemini

## Contexto importante

La API de Gemini sirve para generar imágenes de producto, hero shots, lifestyle, infografías de beneficios, antes/después, etc. Modelos relevantes (mayo 2026):

| Modelo | ID API | Precio | Uso |
|---|---|---|---|
| Nano Banana | `gemini-2.5-flash-image` | $0.039/img | Volumen, iteración rápida |
| Nano Banana 2 | `gemini-3.1-flash-image-preview` | $0.045/img | Mejor coherencia |
| Nano Banana Pro | `gemini-3-pro-image-preview` | $0.134/img, hasta 4K | Hero / campaign assets |
| Imagen 4 Fast | (vía Gemini API) | $0.02/img | Mockups masivos, fondo transparente nativo |

El acceso es gratis hasta cierto límite y después por pago.

**Importante:** todas las imágenes Gemini llevan watermark invisible **SynthID** + **C2PA Content Credentials**. Google y Meta los detectan. Para anuncios pasarlas por edición humana ligera ayuda.

## Lo que debes decirle al estudiante

> **Paso 7 de 8 — Obtener API key de Google Gemini**
>
> Necesitas una API key de Google AI Studio (es gratis empezar):
>
> 1. Abre: https://aistudio.google.com/app/apikey
> 2. Inicia sesión con tu cuenta de Google.
> 3. Click en **Create API key**.
> 4. Selecciona un proyecto Google Cloud (o crea uno nuevo si no tienes — el botón dice "Create API key in new project").
> 5. Copia la API key (empieza con `AIza...`).
>
> NO la pegues en el chat. Cuando la tengas a la mano, dime "API key lista" y la guardo en tu `.env`.

## Cuando confirme — guardar en `.env`

Edita el `.env` con `Edit` y reemplaza el placeholder de `GEMINI_API_KEY`:

```bash
# Antes (placeholder)
GEMINI_API_KEY=PEGA_AQUI_TU_API_KEY_DE_GEMINI

# Después de que el estudiante edite
GEMINI_API_KEY=AIza...
```

Igual que con Shopify: tú creas el placeholder, el estudiante edita el `.env` desde su editor con el valor real, tú confirmas con `Read` que ya no es el placeholder (sin imprimir).

## Test de la API key

Ejecuta este test para validar que la key funciona:

```bash
set -a; source .env; set +a
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=${GEMINI_API_KEY}" | head -c 500
```

Debe retornar un JSON con la lista de modelos disponibles. Si retorna error 403 o 400, la key está mal o no se activó la API. Indícale al estudiante que vuelva a AI Studio y verifique.

Reporta al estudiante:

> ✅ Gemini API key validada. Tu key tiene acceso a los modelos de generación de imágenes.
>
> Avanzamos al paso final.

## Cuando confirme

Léele el archivo `steps/08-tests-finales.md` y sigue.

## Si reporta problemas comunes

- **"No me deja crear API key — pide habilitar facturación"** → Para empezar puede usar el tier gratis de Google AI Studio. Si pide billing, que cree un proyecto "personal" sin asociar tarjeta primero.
- **"La API responde 403 PERMISSION_DENIED"** → La Generative Language API no está habilitada en el proyecto. Que vaya a https://console.cloud.google.com/apis/library/generativelanguage.googleapis.com y la habilite.
- **"Error 400 API_KEY_INVALID"** → Espacios extras al copiar la key, o key revocada. Que la regenere desde AI Studio.
