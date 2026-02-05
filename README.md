# Pam - Friendly AI Language Teacher 🎓

<div align="center">
  <img src="https://raw.githubusercontent.com/lucasmfaria/content/main/static/pam_logo.png" alt="Pam Logo" width="200"/>
  
  **An AI-powered conversational language teacher that helps students practice and improve their language skills through natural conversations**
  
  [![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
  [![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-green.svg)](https://fastapi.tiangolo.com)
  [![LangGraph](https://img.shields.io/badge/LangGraph-0.2+-orange.svg)](https://github.com/langchain-ai/langgraph)
  [![Docker](https://img.shields.io/badge/Docker-Enabled-blue.svg)](https://docker.com)
  
  🌐 **Product Website**: [teacherpamai.lmfhubtech.com](https://teacherpamai.lmfhubtech.com/)
  
  💬 **Try the Demo**: [Chat with Pam on WhatsApp](https://wa.me/5511995652594?text=Hi)
</div>

---

## 📖 Overview

Pam is an intelligent chatbot designed to help language learners practice conversational skills. It creates a safe, empathetic, and engaging learning environment by simulating real conversations while providing gentle corrections and feedback. The bot supports multiple languages including English, Italian, Spanish, and French.

### ✨ Key Features

- **Multi-language Support**: Practice English, Italian, Spanish, or French
- **Natural Conversations**: Engages users in authentic dialogue about everyday topics
- **Intelligent Error Correction**: Provides empathetic grammar and vocabulary corrections
- **Voice Message Support**: Transcribes and responds to audio messages
- **Text-to-Speech**: Can generate audio responses for pronunciation practice
- **Translation Assistance**: On-demand translation of messages to Portuguese
- **Multi-Platform**: Works on both Telegram and WhatsApp
- **Smart Follow-ups**: Automated engagement reminders to keep learning consistent

---

## 🏗️ Architecture Overview

Pam follows a modern event-driven microservices architecture with stateful conversation management:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        MESSAGING PLATFORMS                               │
│                  (Telegram / WhatsApp Business API)                      │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Webhooks
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                         FASTAPI SERVER                                   │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐   │
│   │  Webhook    │  │  Message    │  │ Auth &      │  │  Payment     │   │
│   │  Handler    │  │  Platform   │  │ Rate Limit  │  │  Handler     │   │
│   └─────────────┘  └─────────────┘  └─────────────┘  └──────────────┘   │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      LANGGRAPH STATE MACHINE                             │
│   ┌──────────────────────────────────────────────────────────────────┐  │
│   │                     Teacher Agent Workflow                        │  │
│   │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────────────┐ │  │
│   │  │ Router   │→ │Correction│→ │Conversa- │→ │ Final Answer      │ │  │
│   │  │ Node     │  │ Node     │  │tion Node │  │ Generator         │ │  │
│   │  └──────────┘  └──────────┘  └──────────┘  └───────────────────┘ │  │
│   └──────────────────────────────────────────────────────────────────┘  │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │
                ┌───────────────┼───────────────┐
                ▼               ▼               ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│   LLM PROVIDERS  │ │   DATA STORES    │ │  AUDIO SERVICES  │
│  ┌────────────┐  │ │  ┌────────────┐  │ │  ┌────────────┐  │
│  │  OpenAI    │  │ │  │  MongoDB   │  │ │  │  Deepgram  │  │
│  │  (GPT-4o)  │  │ │  │            │  │ │  │  (STT)     │  │
│  └────────────┘  │ │  └────────────┘  │ │  └────────────┘  │
│  ┌────────────┐  │ │                  │ │  ┌────────────┐  │
│  │   Groq     │  │ │                  │ │  │  OpenAI    │  │
│  │ (Optional) │  │ │                  │ │  │  (TTS)     │  │
│  └────────────┘  │ │                  │ │  └────────────┘  │
└──────────────────┘ └──────────────────┘ └──────────────────┘
```

See the [full architecture diagram](./architecture.md) for the detailed Mermaid.js visualization.

---

## 🛠️ Technical Stack

### Core Framework
| Technology | Purpose |
|------------|---------|
| **Python 3.11+** | Primary language |
| **FastAPI** | Async web framework for webhook handling |
| **LangGraph** | Stateful conversation workflow orchestration |
| **LangChain** | LLM integration and prompt management |

### AI/ML Services
| Service | Purpose |
|---------|---------|
| **OpenAI GPT-4o-mini** | Primary conversation and correction model |
| **Deepgram** | Speech-to-text transcription |
| **OpenAI TTS** | Text-to-speech for audio responses |
| **Groq** | Optional alternative LLM provider |

### Data & Infrastructure
| Technology | Purpose |
|------------|---------|
| **MongoDB** | User data, conversation history, state checkpoints |
| **Docker** | Containerized deployment |
| **Uvicorn** | ASGI server |

### Integrations
| Platform | Purpose |
|----------|---------|
| **Telegram Bot API** | Messaging platform |
| **WhatsApp Business API** | Messaging platform |
| **EfiPay (PIX)** | Payment processing (Brazil) |
| **Hotmart** | Subscription management |

---


## 🔄 Conversation Flow

The Teacher agent uses a sophisticated workflow to process each message:

```mermaid
graph TD
    A[User Message] --> B{Interaction Type?}
    B -->|Translate| C[Translation Node]
    B -->|Conversation| D[Correction Node]
    B -->|Follow-up| E[Follow-up Prompts]
    
    D --> F{Mistake Detected?}
    F -->|Yes| G[Generate Correction]
    F -->|No| H[Continue Flow]
    
    G --> I[Conversation Node]
    H --> I
    
    I --> J{Check Token Limit}
    J -->|Over Limit| K[Summarization Node]
    J -->|Under Limit| L[Generate Response]
    
    K --> L
    L --> M{Audio Response?}
    M -->|Yes| N[Text-to-Speech]
    M -->|No| O[Send Text]
    
    N --> O
    C --> O
    E --> O
```

### Key Processing Steps:

1. **Message Reception**: Webhook receives messages from Telegram/WhatsApp
2. **Authorization**: Checks daily message limits and subscription status
3. **Audio Transcription**: Converts voice messages to text (if applicable)
4. **Error Correction**: Analyzes user text for grammar/vocabulary mistakes
5. **Conversation Generation**: Creates contextual, engaging responses
6. **Memory Management**: Summarizes conversations when token limits are reached
7. **Response Delivery**: Sends text and/or audio responses

---

## 🤖 Agent Architecture (LangGraph)

The core intelligence is implemented as a **LangGraph StateGraph** with the following state:

```python
class State(TypedDict):
    # Conversation memories per language
    user_conversation_memory_messages: Annotated[list[AnyMessage], add_messages]
    user_conversation_memory_messages_italian: Annotated[list[AnyMessage], add_messages]
    user_conversation_memory_messages_spanish: Annotated[list[AnyMessage], add_messages]
    user_conversation_memory_messages_french: Annotated[list[AnyMessage], add_messages]
    
    # Interaction metadata
    interaction_type: Literal["translate", "short_term_followup", "long_term_followup"]
    language: str
    
    # Response components
    correction_information: dict
    conversation_information: str
    workflow: str  # "text" or "audio"
```

### Workflow Nodes:

| Node | Purpose |
|------|---------|
| `interaction_type_router` | Routes to appropriate processing path |
| `correction_prompt` | Analyzes messages for language errors |
| `conversation_prompt` | Generates conversational responses |
| `summarization_prompt` | Condenses long conversations |
| `translation_prompt` | Handles translation requests |
| `generate_final_answer` | Combines correction + conversation output |

---

## ⏰ Scheduler System

A separate scheduler service manages proactive user engagement:

| Scheduler | Purpose | Interval |
|-----------|---------|----------|
| **Long-term Follow-up** | Re-engages inactive users | 30 min check |
| **Short-term Follow-up** | Provides reply suggestions | 60 sec check |
| **Conversation Window** | Closes inactive chats | 20 min check |

---

## 🔐 Access Control

The system implements role-based access:

| Role | Permissions |
|------|-------------|
| `admin` | Unlimited access, all features |
| `friend` | Unlimited messages, no admin |
| `beta_tester` | Extended features for testing |
| `regular_user` | Standard subscription access |
| `trial_user` | Limited daily messages |

---

## 💳 Payment Integration

Pam integrates with Brazilian payment systems:

- **PIX (EfiPay)**: Instant bank transfers with QR code generation
- **Hotmart**: Subscription and recurring payment management

---

## 🚀 Deployment

The application is containerized with Docker:

```yaml
services:
  bot-pam-friendly-ai-teacher:
    build:
      context: "."
      dockerfile: "./bot-pam-friendly-ai-teacher/Dockerfile"
    ports:
      - "${BOT_PORT}:${BOT_PORT}"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:${BOT_PORT}/healthcheck"]
      interval: 30s
      
  scheduler-bot-pam-friendly-ai-teacher:
    build:
      context: "."
      dockerfile: "./bot-pam-friendly-ai-teacher/Dockerfile"
    command: "python3 scheduler_main.py"
    depends_on:
      - bot-pam-friendly-ai-teacher
```

---

## 📊 Key Configuration

Runtime behavior is controlled via `config.yml`:

| Category | Examples |
|----------|----------|
| **Thresholds** | Daily message limits, token limits |
| **Models** | Temperature settings, default values |
| **Payments** | Subscription plans, PIX settings |
| **Schedulers** | Timing intervals for follow-ups |
| **Chatbot** | Name, URLs, default language |

---

## 📚 Technologies & Learning

This project demonstrates expertise in:

- ⚡ **Async Python** with FastAPI and asyncio
- 🧠 **LLM Orchestration** with LangChain/LangGraph
- 🔄 **Stateful Workflows** with checkpointing
- 💬 **Multi-platform Messaging** integration
- 🎯 **Prompt Engineering** for educational AI
- 🗄️ **NoSQL Database** design with MongoDB
- 🐳 **Containerized Microservices** with Docker
- 💳 **Payment System Integration**

---

## 📝 License

This project is proprietary software. All rights reserved.

---

<div align="center">
  <b>Built with ❤️ for language learners worldwide</b>
</div>
