# Pam Architecture Diagrams

This document contains detailed Mermaid.js architecture diagrams for the Pam AI Language Teacher system.

---

## 🏗️ High-Level System Architecture

```mermaid
flowchart TB
    subgraph Users["👥 Users"]
        TG[("📱 Telegram")]
        WA[("📱 WhatsApp")]
    end

    subgraph Gateway["🌐 API Gateway Layer"]
        WH["FastAPI Webhook Server<br/>Port: ${BOT_PORT}"]
    end

    subgraph Core["🧠 Core Processing"]
        MP["Message Platform<br/><i>Unified messaging abstraction</i>"]
        AUTH["Authorization<br/><i>Rate limiting & access control</i>"]
        
        subgraph Agent["LangGraph Agent"]
            direction TB
            RT["Router Node"]
            CR["Correction Node"]
            CV["Conversation Node"]
            TR["Translation Node"]
            SM["Summarization Node"]
            FA["Final Answer Generator"]
        end
    end

    subgraph Scheduler["⏰ Background Scheduler"]
        LTF["Long-term Follow-up<br/><i>Re-engagement</i>"]
        STF["Short-term Follow-up<br/><i>Reply suggestions</i>"]
        CWF["Conversation Window<br/><i>Session management</i>"]
    end

    subgraph AI["🤖 AI Services"]
        OAI["OpenAI<br/>GPT-4o-mini"]
        DG["Deepgram<br/>Speech-to-Text"]
        TTS["OpenAI TTS<br/>Text-to-Speech"]
    end

    subgraph Data["💾 Data Layer"]
        MDB[("MongoDB<br/>Users, Dialogs, Checkpoints")]
    end

    subgraph Payments["💳 Payment Integration"]
        EFI["EfiPay<br/>PIX Payments"]
        HM["Hotmart<br/>Subscriptions"]
    end

    TG & WA --> WH
    WH --> MP
    MP --> AUTH
    AUTH --> Agent
    
    RT --> CR & TR
    CR --> CV
    CV --> SM
    SM --> FA
    TR --> FA
    
    Agent <--> OAI
    MP <-- "Audio" --> DG
    FA <-- "Audio Response" --> TTS
    
    Agent <--> MDB
    Scheduler <--> MDB
    Scheduler --> MP
    
    AUTH <--> EFI & HM
    
    MP --> TG & WA

    style Users fill:#e1f5fe
    style Gateway fill:#fff3e0
    style Core fill:#f3e5f5
    style Scheduler fill:#e8f5e9
    style AI fill:#fce4ec
    style Data fill:#e0f2f1
    style Payments fill:#fff8e1
```

---

## 🔄 Message Processing Flow

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant WH as Webhook Handler
    participant MP as Message Platform
    participant AUTH as Authorization
    participant AG as Teacher Agent
    participant LLM as OpenAI GPT-4o
    participant DB as MongoDB
    participant STT as Deepgram
    participant TTS as OpenAI TTS

    U->>WH: Send Message (text/audio)
    WH->>MP: Parse incoming request
    
    alt Audio Message
        MP->>STT: Transcribe audio
        STT-->>MP: Return transcription
    end
    
    MP->>AUTH: Check user permissions
    AUTH->>DB: Get user data & limits
    DB-->>AUTH: User info
    
    alt Daily limit exceeded
        AUTH-->>MP: Limit reached
        MP->>U: Show upgrade options
    else Has access
        AUTH-->>MP: Authorized
        MP->>AG: Process message
        
        AG->>DB: Load conversation state
        DB-->>AG: State checkpoint
        
        AG->>LLM: Correction analysis
        LLM-->>AG: Correction result
        
        AG->>LLM: Generate response
        LLM-->>AG: Conversation response
        
        opt Token limit reached
            AG->>LLM: Summarize conversation
            LLM-->>AG: Summary
        end
        
        AG->>DB: Save state checkpoint
        
        alt Audio response requested
            AG->>TTS: Convert to speech
            TTS-->>AG: Audio file
            AG-->>MP: Audio + Text response
        else Text only
            AG-->>MP: Text response
        end
        
        MP->>U: Deliver response
        MP->>U: Show interaction buttons
    end
```

---

## 🧠 LangGraph Agent Workflow

```mermaid
stateDiagram-v2
    [*] --> Router: New Message
    
    Router --> Translation: translate
    Router --> Correction: conversation
    Router --> LongTermFollowup: long_term_followup
    Router --> ShortTermFollowup: short_term_followup
    
    state Correction {
        [*] --> AnalyzeMistakes
        AnalyzeMistakes --> GenerateCorrection: mistake found
        AnalyzeMistakes --> SkipCorrection: no mistake
        GenerateCorrection --> [*]
        SkipCorrection --> [*]
    }
    
    Correction --> CheckLanguageChange
    
    CheckLanguageChange --> TranslateMemory: language changed
    CheckLanguageChange --> CheckTokens: same language
    
    TranslateMemory --> CheckTokens
    
    CheckTokens --> Summarization: over limit
    CheckTokens --> Conversation: under limit
    
    Summarization --> Conversation
    
    state Conversation {
        [*] --> GenerateResponse
        GenerateResponse --> [*]
    }
    
    Conversation --> Workflow
    
    Workflow --> AudioGeneration: audio
    Workflow --> FinalAnswer: text
    
    AudioGeneration --> FinalAnswer
    
    Translation --> FinalAnswer
    LongTermFollowup --> FinalAnswer
    ShortTermFollowup --> FinalAnswer
    
    FinalAnswer --> [*]: Send Response
```

---

## ⚙️ Component Interaction

```mermaid
graph LR
    subgraph Entrypoints["📥 Entry Points"]
        W["/webhook POST"]
        H["/healthcheck GET"]
        V["/webhook GET<br/>(WhatsApp verify)"]
    end

    subgraph Handlers["🔧 Handlers"]
        PM["process_message()"]
        PIX["pix_request_handler()"]
        OPT["main_options_list_handler()"]
    end

    subgraph Agents["🤖 Agents"]
        T["Teacher"]
        TA["TeacherAdmin"]
        TB["TeacherBetaTester"]
    end

    subgraph Prompts["📝 Prompts"]
        CP["CONVERSATION_PROMPT"]
        CRP["CORRECTION_PROMPT"]
        TP["TRANSLATION_PROMPT"]
        SP["SUMMARIZATION_PROMPT"]
        WP["WORKFLOW_PROMPT"]
    end

    subgraph Services["🔌 External Services"]
        TG["Telegram API"]
        WA["WhatsApp API"]
        OAI["OpenAI API"]
        MDB["MongoDB"]
        EFI["EfiPay API"]
    end

    W --> PM
    PM --> T & TA & TB
    PM --> PIX
    PM --> OPT
    
    T & TA & TB --> CP & CRP & TP & SP & WP
    
    PM <--> TG & WA
    T & TA & TB <--> OAI & MDB
    PIX <--> EFI

    style Entrypoints fill:#bbdefb
    style Handlers fill:#c8e6c9
    style Agents fill:#e1bee7
    style Prompts fill:#ffe0b2
    style Services fill:#f8bbd0
```

---

## 🔐 Authorization Flow

```mermaid
flowchart TD
    START([New Message]) --> CHECK{User Exists?}
    
    CHECK -->|No| REG[Register New User<br/>Role: trial_user]
    CHECK -->|Yes| LOAD[Load User Data]
    REG --> LOAD
    
    LOAD --> ROLE{Check Role}
    
    ROLE -->|admin/friend| ALLOW([✅ Unlimited Access])
    ROLE -->|beta_tester| ALLOW
    
    ROLE -->|regular_user| SUB{Active Subscription?}
    SUB -->|Yes| ALLOW
    SUB -->|No| LIMIT
    
    ROLE -->|trial_user| LIMIT{Check Limits}
    
    LIMIT --> DAYS{Days Since<br/>First Use}
    DAYS -->|> max_free_days| BLOCK
    DAYS -->|≤ max_free_days| MSGS
    
    MSGS{Daily Messages}
    MSGS -->|> daily_limit| BLOCK([❌ Show Upgrade])
    MSGS -->|≤ daily_limit| ALLOW

    style ALLOW fill:#c8e6c9
    style BLOCK fill:#ffcdd2
```

---

## 📱 Platform Abstraction

```mermaid
classDiagram
    class MessagePlatform {
        +config
        +telegram_token
        +whatsapp_credentials
        +message_request
        +message_platform
        
        +set_message_request(request)
        +infer_message_request_platform()
        +has_message_from_user() bool
        +has_message_text() bool
        +has_message_audio() bool
        +get_user_id() string
        +get_message_text() string
        +download_audio_file() string
        +send_message_text(text)
        +send_message_audio(filename)
        +send_typing_indicator()
        +send_translation_button()
        +send_main_options_list()
    }
    
    class TelegramAPI {
        +bot_token
        +send_message()
        +send_audio()
        +send_document()
        +get_file()
    }
    
    class WhatsAppAPI {
        +access_token
        +phone_number_id
        +send_text()
        +send_audio()
        +send_interactive_buttons()
        +send_template()
    }
    
    MessagePlatform --> TelegramAPI : uses
    MessagePlatform --> WhatsAppAPI : uses
```

---

## 🚀 Deployment Architecture

```mermaid
graph TB
    subgraph Cloud["☁️ VPS / Cloud Server"]
        subgraph Docker["🐳 Docker Compose"]
            BOT["bot-pam-friendly-ai-teacher<br/>FastAPI Server"]
            SCH["scheduler-bot-pam-friendly-ai-teacher<br/>Background Jobs"]
        end
        
        subgraph Volumes["📁 Volumes"]
            CERTS["/certs<br/>SSL Certificates"]
        end
    end
    
    subgraph External["🌐 External Services"]
        TGAPI["Telegram Bot API"]
        WAAPI["WhatsApp Business API"]
        MONGO["MongoDB Atlas"]
        OPENAI["OpenAI API"]
        DEEPGRAM["Deepgram API"]
        EFIPAY["EfiPay API"]
    end
    
    subgraph DNS["🔗 DNS/Reverse Proxy"]
        NGINX["NGINX / Cloudflare"]
    end
    
    TGAPI & WAAPI <--> NGINX
    NGINX <--> BOT
    BOT <--> SCH
    BOT & SCH <--> MONGO
    BOT <--> OPENAI & DEEPGRAM
    BOT <--> EFIPAY
    CERTS -.-> BOT & SCH

    style Cloud fill:#e3f2fd
    style External fill:#fce4ec
    style DNS fill:#f1f8e9
```

---

<div align="center">
  <i>Diagrams generated with Mermaid.js</i>
</div>
