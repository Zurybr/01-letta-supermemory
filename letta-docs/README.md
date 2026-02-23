# Documentación de Letta

Documentación completa del ecosistema Letta basada en los repositorios oficiales de GitHub y documentación oficial.

## ¿Qué es Letta?

**Letta** es una plataforma de código abierto para construir **agentes AI con estado (stateful)** que tienen memoria persistente y pueden aprender y auto-mejorarse con el tiempo.

- **21.2K+ estrellas** en GitHub
- Anteriormente conocido como **MemGPT**
- Licencia: Apache-2.0

---

## Estructura de la Documentación

```
letta-docs/
├── README.md                  # Este archivo
├── CONCEPTOS-CLAVE.md        # Guía completa de conceptos
├── letta-code/               # Documentación de Letta Code CLI
│   ├── index.md             # Overview
│   ├── quickstart.md        # Guía de inicio
│   ├── memory.md            # Sistema de memoria
│   ├── skills.md            # Skills
│   ├── subagents.md         # Subagentes
│   ├── models.md            # Modelos
│   ├── headless.md          # Modo headless
│   └── docker.md            # Docker
├── letta-api/               # Documentación de Letta API
│   ├── index.md             # Overview
│   └── quickstart.md        # API Quickstart
└── letta-code-sdk/           # Documentación del SDK
    └── index.md             # SDK Documentation
```

---

## Productos del Ecosistema

| Producto | Descripción | Instalación |
|----------|-------------|-------------|
| **Letta Code** | Agente de coding en terminal con memoria | `npm install -g @letta-ai/letta-code` |
| **Letta API** | API REST para gestionar agentes | `pip install letta-client` |
| **Letta Code SDK** | SDK para integrar Letta Code en apps | `npm install @letta-ai/letta-code-sdk` |
| **LettaBot** | Bot multi-canal (Telegram, Slack, WhatsApp) | GitHub |
| **Letta Cowork** | GUI de escritorio | GitHub |

---

## Repositorios Oficiales

| Repositorio | Descripción |
|-------------|-------------|
| [letta](https://github.com/letta-ai/letta) | Plataforma principal + servidor |
| [letta-code](https://github.com/letta-ai/letta-code) | CLI de terminal |
| [letta-code-sdk](https://github.com/letta-ai/letta-code-sdk) | SDK para apps |
| [letta-node](https://github.com/letta-ai/letta-node) | SDK TypeScript |
| [letta-python](https://github.com/letta-ai/letta-python) | SDK Python |
| [lettabot](https://github.com/letta-ai/lettabot) | Bot multi-canal |
| [letta-cowork](https://github.com/letta-ai/letta-cowork) | GUI de escritorio |
| [agent-file](https://github.com/letta-ai/agent-file) | Formato .af |
| [skills](https://github.com/letta-ai/skills) | Módulos reutilizables |

---

---

## Conceptos Clave

### Agentes Stateful

A diferencia de Claude Code o Gemini CLI (session-based), Letta mantiene el mismo agente entre sesiones.

### Memory Blocks

- **human**: Información del usuario
- **persona**: Personalidad del agente
- **custom**: Bloques definidos por el usuario

### Skills

Módulos reutilizables que los agentes pueden cargar dinámicamente.

### Subagentes

Agentes especializados que el agente principal puede invocar.

### MemFS

Sistema de archivos con respaldo Git para persistir memoria.

### Agent File (.af)

Formato estándar para exportar/compartir agentes.

---

## Inicio Rápido

### 1. Instalar Letta Code

```bash
npm install -g @letta-ai/letta-code
letta
```

### 2. Usar la API

```python
# Python
pip install letta-client

from letta_client import Letta

client = Letta(api_key="TU_API_KEY")

agent = client.agents.create(
    model="openai/gpt-4o",
    memory_blocks=[
        {"label": "human", "value": "Usuario: Juan"},
        {"label": "persona", "value": "Asistente útil"}
    ]
)

response = client.agents.messages.create(
    agent_id=agent.id,
    messages=[{"role": "user", "content": "Hola!"}]
)
```

---

## Precios

| Plan | Costo | Límites |
|------|-------|---------|
| Free | $0 | 3 agentes, trae tus propias API keys |
| Pro | $20/mes | Agentes ilimitados |
| Enterprise | Contacto | RBAC, SSO |

**Puedes ejecutarlo todo en Docker sin pagar a Letta.**

---

## Fuentes

- Documentación oficial: [https://docs.letta.com](https://docs.letta.com)
- Discord: [https://discord.gg/letta](https://discord.gg/letta)
- GitHub: [https://github.com/letta-ai](https://github.com/letta-ai)
