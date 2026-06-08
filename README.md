# Setup Shopify — Skill instalable para Claude Code

Sistema que guía paso a paso por la configuración completa de la integración **Shopify Admin API + Google Gemini + Shopify Dev MCP** en Claude Code, dejando todo listo para construir landings de alta conversión COD en LATAM.

## Qué obtienes al terminar

- ✅ Custom app "Claude" en Shopify Dev Dashboard con 70 scopes Admin API
- ✅ Access token Shopify (Client Credentials flow, TTL 24h, con script para regenerar)
- ✅ Shopify Dev MCP corriendo (búsqueda en docs y schemas GraphQL en contexto de Claude)
- ✅ Google Gemini API key validada (para generar imágenes de productos, hero, lifestyle, etc.)
- ✅ Archivo `.env` con todas las credenciales seguras en local (nunca pasan por el chat)

## Requisitos

- macOS, Linux o Windows con WSL
- Una cuenta de Shopify con tienda creada (cualquier plan o development store)
- Una cuenta de Google (para la API key de Gemini)
- Claude Code instalado (https://claude.com/claude-code)

## Instalación — modo automático (recomendado)

1. Descarga el zip `setup-shopify.zip` y déjalo en tu carpeta de **Descargas** (no lo descomprimas).
2. Abre **Claude Code** en cualquier carpeta de tu computador.
3. Abre el archivo `INSTALL.txt` que viene junto al zip, copia el bloque de texto, y pégalo en el chat de Claude.

Claude Code se encarga de:
- Crear `~/.claude/skills/` si no existe
- Descomprimir el zip ahí
- Iniciar el Setup Shopify y guiarte paso a paso

**Tiempo total estimado:** 25-40 min según ritmo.

## Instalación — modo manual (si prefieres hacerlo a mano)

1. Descomprime `setup-shopify.zip`.
2. Mueve la carpeta `setup-shopify/` a `~/.claude/skills/`:
   ```bash
   mkdir -p ~/.claude/skills
   mv setup-shopify ~/.claude/skills/
   ```
3. Abre Claude Code en cualquier carpeta y escribe: **`inicia el Setup Shopify`**

## Cómo se ve el flujo

El estudiante solo conversa. Claude:

1. Pregunta confirmación inicial (tienda creada, sistema operativo)
2. Lo lleva paso a paso por los 8 pasos del setup
3. Le pasa los 70 scopes ya formateados para copy-paste
4. Crea y maneja el `.env` por él (con placeholders, el estudiante solo pega valores)
5. Genera el access token con curl, valida con `GET /shop.json`
6. Instala Node + Shopify Dev MCP
7. Configura Gemini API
8. Corre tests finales y le dice qué falta (elegir theme base)

## Reglas de seguridad incluidas

- Las credenciales NUNCA pasan por el chat. Toda credencial vive en `.env` local.
- Claude pide confirmación verbal en cada paso, no screenshots.
- Si el estudiante reporta error, Claude pide el texto del mensaje, no la captura.
- Token TTL 24h se regenera con `scripts/generate-shopify-token.sh`.

## Contenido del paquete

```
setup-shopify/
├── SKILL.md                       # cerebro de la skill (Claude lo carga al activarse)
├── README.md                      # este archivo
├── steps/                         # 8 pasos detallados que Claude lee on-demand
├── assets/                        # plantillas (.env, .mcp.json) y los 70 scopes
└── scripts/                       # bash helpers (generar token, test conexión)
```

## Versión

`setup-shopify v1.0`
