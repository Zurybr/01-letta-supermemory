# Guía Completa de Letta - Conceptos Clave

> **Última actualización:** Febrero 2026
> **Basado en:** Repositorios oficiales de GitHub y documentación

---

## ¿Qué es Letta?

**Letta** es una plataforma de código abierto para construir **agentes AI con estado (stateful agents)** que tienen memoria persistente y pueden aprender y auto-mejorarse con el tiempo.

Anteriormente conocido como **MemGPT**, el proyecto tiene +21K estrellas en GitHub y permite crear asistentes AI que "recuerdan" entre conversaciones.

---

## Productos y Repositorios

| Repositorio | Descripción |
|-------------|-------------|
| [letta](https://github.com/letta-ai/letta) | Plataforma principal (API + servidor) |
| [letta-code](https://github.com/letta-ai/letta-code) | CLI para terminal con memoria persistente |
| [letta-code-sdk](https://github.com/letta-ai/letta-code-sdk) | SDK para integrar Letta Code en apps |
| [letta-node](https://github.com/letta-ai/letta-node) | SDK TypeScript para la API |
| [letta-python](https://github.com/letta-ai/letta-python) | SDK Python para la API |
| [lettabot](https://github.com/letta-ai/lettabot) | Bot multi-canal (Telegram, Slack, WhatsApp) |
| [letta-cowork](https://github.com/letta-ai/letta-cowork) | GUI de escritorio para Letta Code |
| [agent-file](https://github.com/letta-ai/agent-file) | Formato estándar .af para exportar agentes |
| [skills](https://github.com/letta-ai/skills) | Repositorio de skills (módulos reutilizables) |

---

## Conceptos Fundamentales

### 1. Agentes Stateful (Con Estado)

A diferencia de los agentes **stateless** (como Claude Code o Gemini CLI) donde cada conversación es independiente, Letta mantiene el **mismo agente entre sesiones**.

- **Session-based** (tradicional): "Conoces a un nuevo contratista cada vez"
- **Stateful** (Letta): "Tienes un compañero que aprende y recuerda"

### 2. Memory Blocks (Bloques de Memoria)

Bloques de memoria estructurados que definen la personalidad y contexto del agente:

| Bloque | Descripción |
|--------|-------------|
| `human` | Información sobre el usuario (nombre, preferencias, contexto) |
| `persona` | Personalidad y descripción del agente |
| `custom` | Bloques definidos por el usuario |

```python
memory_blocks=[
    {"label": "human", "value": "El usuario se llama Juan, le gusta Python"},
    {"label": "persona", "value": "Soy un asistente de coding útil"}
]
```

### 3. In-Context vs Out-of-Context Memory

- **In-context**: Memoria visible en la ventana de contexto actual
- **Out-of-context**: Memoria almacenada pero no visible (se carga cuando se necesita)

### 4. Skills (Habilidades)

Módulos reutilizables que los agentes pueden cargar dinámicamente para tareas especializadas.

**Categorías de skills:**
- **Letta Ecosystem**: agent-development, letta-api-client, benchmarks
- **Tool Integrations**: PDF, Google Workspace, iMessage, Linear, Slack, Playwright
- **Meta**: Guías para crear nuevos skills

```bash
# Instalar skills
git clone https://github.com/letta-ai/skills.git .skills
```

### 5. Subagents (Subagentes)

Agentes especializados que el agente principal puede invocar para tareas específicas:

| Subagente | Propósito | Modelo por defecto |
|-----------|-----------|-------------------|
| explore | Búsqueda rápida de código | Haiku |
| general-purpose | Implementación completa | Sonnet |
| memory | Limpieza de memoria | Opus |
| plan | Descomponer tareas complejas | Opus |
| recall | Buscar historial | Opus |
| reflection | Consolidación de memoria | Sonnet 4.5 |

### 6. MemFS (Memory Filesystem)

Sistema de archivos con respaldo Git para persistir memoria:

```
~/.letta/agents/<agent-id>/memory/
├── system/        # Información crítica (siempre en contexto)
├── projects/      # Memoria de proyectos
└── general/       # Memoria general
```

### 7. Agent File (.af)

Formato estándar para serializar y compartir agentes:

```python
# Exportar
client.agents.export_file(agent_id, "mi-agente.af")

# Importar
agent_state = client.agents.import_file(file=open("mi-agente.af", "rb"))
```

**Incluye:**
- Configuración del modelo
- Historial de mensajes
- System prompt
- Memory blocks
- Definiciones de herramientas

---

## Installation y Uso

### Letta Code (CLI)

```bash
# Instalar
npm install -g @letta-ai/letta-code

# Usar
letta
```

**Comandos principales:**

| Comando | Descripción |
|---------|-------------|
| `/init` | Inicializar memoria del agente |
| `/remember` | Enseñar algo al agente |
| `/model` | Cambiar modelo |
| `/skills` | Gestionar skills |
| `/memory` | Ver bloques de memoria |
| `/clear` | Nueva conversación (preserva memoria) |

### SDKs

**TypeScript:**
```bash
npm install @letta-ai/letta-client
```

**Python:**
```bash
pip install letta-client
```

**Ejemplo Python:**
```python
from letta_client import Letta

client = Letta(api_key="LETTA_API_KEY")

# Crear agente
agent = client.agents.create(
    model="openai/gpt-4o",
    memory_blocks=[
        {"label": "human", "value": "Usuario: Juan"},
        {"label": "persona", "value": "Asistente útil"}
    ]
)

# Enviar mensaje
response = client.agents.messages.create(
    agent_id=agent.id,
    messages=[{"role": "user", "content": "Hola!"}]
)
```

---

## LettaBot - Asistente Multi-Canal

**LettaBot** conecta un agente Letta a múltiples plataformas:

- Telegram
- Slack
- Discord
- WhatsApp
- Signal

**Características:**
- Memoria unificada entre todos los canales
- Ejecución local de herramientas (leer archivos, buscar código)
- Mensajes de voz (transcripción con Whisper)
- Recordatorios programados
- Respuestas en streaming

```bash
git clone https://github.com/letta-ai/lettabot.git
cd lettabot
npm install && npm run build && npm link
lettabot onboard
lettabot server
```

---

## Letta Cowork - GUI de Escritorio

Aplicación de escritorio que proporciona una interfaz visual para Letta Code:

- GUI nativa para interactuar con agentes
- Memoria persistente entre sesiones
- Soporte para múltiples conversaciones concurrentes
- Cross-platform (macOS, Linux)

---

## Modelos Soportados

Letta es **model-agnostic**:

| Provider | Modelos Recomendados |
|----------|---------------------|
| Anthropic | Opus 4.6, Sonnet 4.5 |
| OpenAI | GPT-5.2 Codex, GPT-4.1 |
| Google | Gemini 3 Pro |
| Open weights | GLM-4.7, MiniMax M2.1 |

### Toolsets

Cada familia de modelos tiene herramientas optimizadas:

| Toolset | Provider | Herramientas |
|---------|----------|---------------|
| Default | Claude | Edit, Write, Read, Glob, Bash, Grep |
| Codex | OpenAI | ApplyPatch, ReadFile, ListDir, ShellCommand |
| Gemini | Google | Replace, WriteFileGemini, RunShellCommand |

---

## Precios

| Plan | Costo | Límites |
|------|-------|---------|
| Free | $0 | 3 agentes, trae tus propias API keys |
| Pro | $20/mes | Agentes ilimitados, $20 créditos API |
| Enterprise | Contacto | RBAC, SSO, soporte dedicado |

**Nota:** Puedes ejecutar todo en Docker sin pagar nada a Letta (solo tus API keys de modelos).

---

## Arquitectura General

```
┌─────────────────────────────────────────────────────────┐
│                     Aplicaciones                        │
├─────────────┬──────────────┬─────────────┬───────────────┤
│  Letta Code │  LettaBot   │ Letta Cowork│  SDKs        │
│  (CLI)      │  (Telegram, │  (Desktop)  │(Node/Python) │
│             │   Slack...) │             │              │
└──────┬──────┴──────┬──────┴──────┬──────┴──────┬───────┘
       │             │             │             │
       └─────────────┴──────┬──────┴─────────────┘
                            │
                    ┌───────▼───────┐
                    │  Letta API    │
                    │ (REST/GraphQL)│
                    └───────┬───────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
       ┌──────▼──────┐ ┌────▼────┐ ┌─────▼─────┐
       │   PostgreSQL │ │  MemFS  │ │  Tools    │
       │  (memoria)   │ │ (Git)   │ │(web, code)│
       └──────────────┘ └─────────┘ └───────────┘
```

---

## Casos de Uso

1. **Asistente personal de coding** que aprende tu estilo
2. **Bot de soporte** con memoria de interacciones pasadas
3. **Agente de investigación** que recuerda contexto entre sesiones
4. **Team assistant** con memoria compartida entre múltiples agentes
5. **Automación** con agentes de fondo (sleep-time agents)

---

## Recursos

- **Docs:** https://docs.letta.com
- **Discord:** https://discord.gg/letta
- **GitHub:** https://github.com/letta-ai
- **Licencia:** Apache-2.0
