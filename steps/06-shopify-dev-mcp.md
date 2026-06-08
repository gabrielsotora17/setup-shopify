# Paso 6 — Instalar Node.js + Shopify Dev MCP

## Contexto importante

El **Shopify Dev MCP** (`@shopify/dev-mcp`) es un servidor MCP oficial de Shopify que le da a Claude Code:

- Búsqueda en docs de shopify.dev en contexto
- Schemas GraphQL Admin API validados
- Validación de bloques de código GraphQL/Liquid antes de ejecutarlos

**Importante:** el MCP NO da acceso a la tienda real (eso lo hace el token Admin API que ya configuramos). Es solo lookup de docs/schema. Son piezas complementarias.

Para instalarlo, necesitamos Node.js. Si el estudiante no tiene Node, lo instalamos sin sudo en `~/.local/node` usando el tarball oficial.

## Paso 6a — Verificar si tiene Node

Pregunta al estudiante:

> **Paso 6 de 8 — Instalar Shopify Dev MCP**
>
> Primero verifico si ya tienes Node.js. Voy a correr `node --version`.

Ejecuta `node --version`:

- **Si responde `v20.x` o superior** → Salta a 6c.
- **Si dice `command not found` o versión < 20** → Hacer 6b.

## Paso 6b — Instalar Node sin sudo (solo si no tiene)

Esto es para macOS/Linux ARM64 o x64. Para Windows asume WSL.

```bash
# Detectar arquitectura
ARCH=$(uname -m)
if [ "$ARCH" = "arm64" ] || [ "$ARCH" = "aarch64" ]; then
  NODE_ARCH="arm64"
else
  NODE_ARCH="x64"
fi

# Detectar OS
OS=$(uname -s | tr '[:upper:]' '[:lower:]')
if [ "$OS" = "darwin" ]; then
  NODE_OS="darwin"
else
  NODE_OS="linux"
fi

# Descargar e instalar (Node v22 LTS al momento de escribir esto)
NODE_VERSION="v22.11.0"
mkdir -p ~/.local
cd /tmp
curl -O "https://nodejs.org/dist/${NODE_VERSION}/node-${NODE_VERSION}-${NODE_OS}-${NODE_ARCH}.tar.xz"
tar -xf "node-${NODE_VERSION}-${NODE_OS}-${NODE_ARCH}.tar.xz"
rm -rf ~/.local/node
mv "node-${NODE_VERSION}-${NODE_OS}-${NODE_ARCH}" ~/.local/node
```

Después agregar al PATH en `~/.zshrc` o `~/.bashrc`:

```bash
echo 'export PATH="$HOME/.local/node/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verificar: `~/.local/node/bin/node --version` debe responder `v22.11.0`.

> **Nota:** si ya hay una versión LTS más reciente cuando el estudiante corra esto, actualiza `NODE_VERSION` a la actual de https://nodejs.org/

## Paso 6c — Crear el `.mcp.json` en el proyecto

El archivo `.mcp.json` va en la **raíz del proyecto** del estudiante (mismo nivel que el `.env`).

Lee `assets/mcp.template.json`, ajusta las rutas a la home real del estudiante (`~` puede no expandirse correctamente, mejor usar la ruta absoluta), y créalo con `Write`:

```json
{
  "mcpServers": {
    "shopify-dev-mcp": {
      "command": "/Users/[USER]/.local/node/bin/npx",
      "args": ["-y", "@shopify/dev-mcp@latest"],
      "env": {
        "PATH": "/Users/[USER]/.local/node/bin:/usr/local/bin:/usr/bin:/bin"
      }
    }
  }
}
```

**Si Node está instalado vía Homebrew o sistema** (no en `~/.local/node`):

Detectar la ruta real con `which npx`:

```bash
which npx
# ej: /opt/homebrew/bin/npx
```

Y usar esa ruta en el `command` del `.mcp.json`. Asegúrate también que el `PATH` del `env` incluya el directorio del binario.

> **Por qué rutas absolutas:** Claude Code no hereda el PATH del shell login (zsh/bash). Si usas `"command": "npx"` directo, falla con "command not found". Por eso siempre rutas absolutas.

## Paso 6d — Validar el MCP

Dile al estudiante:

> Listo, creé `.mcp.json` en tu proyecto.
>
> Cierra Claude Code y vuelve a abrirlo en esta misma carpeta. Cuando arranque, debería aparecer un mensaje preguntando si autorizas el MCP `shopify-dev-mcp`. Acepta.
>
> Después dime "MCP cargado" y validamos.

Cuando confirme, ejecuta una validación rápida pidiéndole al MCP info de docs:

```
mcp__shopify-dev-mcp__search_docs (query="themeFilesUpsert")
```

(Si la skill se ejecuta en una sesión sin el MCP cargado todavía, el estudiante tiene que reabrir Claude Code primero.)

## Cuando confirme

Léele el archivo `steps/07-gemini-api.md` y sigue.

## Si reporta problemas comunes

- **"`command not found: node`"** → PATH no se actualizó. Que cierre y abra terminal nuevo, o que corra `source ~/.zshrc`.
- **"El MCP no aparece al abrir Claude"** → Verificar que `.mcp.json` está en la **raíz del proyecto** (mismo nivel que `.env`), no en una subcarpeta.
- **"Sale error EACCES al instalar Node"** → Que verifique que `~/.local/` es escribible: `ls -la ~/.local/`. Si no existe, `mkdir -p ~/.local` y reintenta.
- **"Windows native (no WSL)"** → Recomendar instalar WSL2. Native Windows + Node + MCP es más frágil.
