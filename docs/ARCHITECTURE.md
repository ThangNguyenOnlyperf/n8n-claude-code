# System Architecture

## High-Level Overview

```
┌─────────────────┐
│   User Browser  │
│   (Next.js UI)  │
└────────┬────────┘
         │ HTTP/WebSocket
         ▼
┌─────────────────────────────┐
│    Next.js Application      │
│  ┌─────────────────────┐   │
│  │   API Routes        │   │
│  │  - /api/chat        │   │
│  │  - /api/deploy      │   │
│  │  - /api/n8n-config  │   │
│  └──────────┬──────────┘   │
│             │               │
│  ┌──────────▼──────────┐   │
│  │  Claude Code CLI    │   │
│  │  Integration Layer  │   │
│  └──────────┬──────────┘   │
│             │               │
│  ┌──────────▼──────────┐   │
│  │  Workflow Generator │   │
│  │  (AI + Templates)   │   │
│  └──────────┬──────────┘   │
└─────────────┼──────────────┘
              │
              ▼
┌──────────────────────────┐
│   n8n Instance (User's)  │
│   - REST API             │
│   - Workflows            │
│   - Credentials          │
└──────────────────────────┘
```

## Component Details

### 1. Frontend Layer

**Tech Stack:**
- Next.js 14+ (App Router)
- React Server Components
- Tailwind CSS
- Vercel AI SDK

**Key Components:**
```
/app
  /page.tsx                 # Landing page
  /chat/page.tsx           # Main chat interface
  /preview/page.tsx        # Workflow preview
  /components
    /ChatInterface.tsx     # Chat UI
    /MessageList.tsx       # Message history
    /WorkflowPreview.tsx   # Workflow visualization
    /DeployButton.tsx      # Deployment controls
```

**Responsibilities:**
- Render chat interface
- Stream AI responses
- Display workflow previews
- Handle user interactions
- Manage UI state

### 2. API Layer

**Routes:**

```typescript
// /app/api/chat/route.ts
POST /api/chat
- Receives user messages
- Streams responses from Claude Code CLI
- Maintains conversation context
- Returns JSON or streaming response

// /app/api/deploy/route.ts
POST /api/deploy
- Validates workflow JSON
- Deploys to n8n instance
- Returns deployment status

// /app/api/n8n-config/route.ts
POST /api/n8n-config
- Stores n8n instance URL + API key
- Tests connection
- Validates credentials

// /app/api/workflow/validate/route.ts
POST /api/workflow/validate
- Validates workflow JSON structure
- Checks for required fields
- Returns validation errors
```

**Responsibilities:**
- Handle HTTP requests
- Authentication (post-MVP)
- Rate limiting
- Error handling
- Logging

### 3. Claude Code Integration Layer

**Implementation:**

```typescript
// /lib/claude-code.ts

import { spawn } from 'child_process';

class ClaudeCodeClient {
  async generateWorkflow(
    userMessage: string,
    context: ConversationContext
  ): Promise<WorkflowResponse> {
    // Execute Claude Code CLI
    // Pass n8n context and documentation
    // Stream responses back
  }

  async askClarifyingQuestion(
    workflow: PartialWorkflow
  ): Promise<string> {
    // Identify missing information
    // Generate relevant questions
  }
}
```

**Responsibilities:**
- Spawn Claude Code CLI process
- Manage conversation context
- Pass n8n API documentation
- Handle streaming responses
- Parse AI output

### 4. Workflow Generator

**Core Logic:**

```typescript
// /lib/workflow-generator.ts

interface WorkflowGenerator {
  // Parse user intent
  parseIntent(message: string): Intent;

  // Identify required integrations
  identifyIntegrations(intent: Intent): Integration[];

  // Generate n8n workflow JSON
  generateWorkflowJSON(
    intent: Intent,
    integrations: Integration[],
    userAnswers: Map<string, string>
  ): WorkflowJSON;

  // Validate workflow
  validateWorkflow(workflow: WorkflowJSON): ValidationResult;
}
```

**Templates:**

```typescript
// /lib/templates/

const WEBHOOK_TRIGGER = {
  type: 'n8n-nodes-base.webhook',
  parameters: { /* ... */ }
};

const SLACK_NODE = {
  type: 'n8n-nodes-base.slack',
  parameters: { /* ... */ }
};

// Template combinations for common workflows
```

**Responsibilities:**
- Intent parsing
- Integration mapping
- JSON generation
- Schema validation
- Template management

### 5. n8n API Client

**Implementation:**

```typescript
// /lib/n8n-client.ts

class N8nClient {
  constructor(
    private baseUrl: string,
    private apiKey: string
  ) {}

  async createWorkflow(
    workflow: WorkflowJSON
  ): Promise<{ id: string; url: string }> {
    // POST to /api/v1/workflows
  }

  async activateWorkflow(id: string): Promise<void> {
    // PATCH /api/v1/workflows/:id
  }

  async testConnection(): Promise<boolean> {
    // GET /api/v1/workflows
  }

  async getCredentials(): Promise<Credential[]> {
    // GET /api/v1/credentials
  }
}
```

**Responsibilities:**
- n8n API communication
- Error handling
- Response parsing
- Connection validation

## Data Flow

### Workflow Creation Flow

1. **User Input**
   ```
   User: "When someone submits my contact form,
          add to Google Sheets and notify Slack"
   ```

2. **Intent Analysis** (Claude Code)
   ```javascript
   {
     trigger: "webhook",
     actions: [
       { type: "google_sheets", action: "append" },
       { type: "slack", action: "send_message" }
     ]
   }
   ```

3. **Clarification** (If needed)
   ```
   AI: "I need a few details:
        1. What's your webhook URL?
        2. Which Google Sheet? (ID or URL)
        3. What columns should I use?
        4. Which Slack channel?"
   ```

4. **Workflow Generation**
   ```json
   {
     "nodes": [
       {
         "type": "n8n-nodes-base.webhook",
         "parameters": { "path": "contact-form" }
       },
       {
         "type": "n8n-nodes-base.googleSheets",
         "parameters": { "operation": "append" }
       },
       {
         "type": "n8n-nodes-base.slack",
         "parameters": { "channel": "#notifications" }
       }
     ],
     "connections": { /* ... */ }
   }
   ```

5. **Preview & Deploy**
   ```
   User reviews → Clicks deploy → API call to n8n
   ```

## Security Architecture

### API Key Storage (MVP)

```typescript
// Environment variables (encrypted)
N8N_INSTANCE_URL=https://user-n8n.example.com
N8N_API_KEY=encrypted_key_here

// Post-MVP: Database with encryption
CREATE TABLE user_n8n_configs (
  user_id UUID PRIMARY KEY,
  n8n_url TEXT NOT NULL,
  api_key_encrypted TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW()
);
```

### Request Flow

```
1. User Request → SSL/TLS
2. API Authentication (post-MVP)
3. Decrypt n8n credentials
4. Make n8n API call
5. Clear credentials from memory
```

## Error Handling

### Error Types

1. **User Input Errors**
   - Validation errors
   - Missing required information
   - Invalid configuration

2. **AI Generation Errors**
   - Invalid JSON
   - Unsupported integrations
   - Logic errors

3. **n8n API Errors**
   - Authentication failures
   - Invalid workflow structure
   - Network errors

4. **System Errors**
   - Claude Code CLI crashes
   - Timeout errors
   - Resource exhaustion

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: any;
    recoverable: boolean;
    suggestedAction?: string;
  }
}
```

## Scalability Considerations (Post-MVP)

1. **Caching Layer**: Redis for conversation context
2. **Queue System**: Bull/BullMQ for async workflow generation
3. **Rate Limiting**: Per-user API rate limits
4. **Monitoring**: Sentry for error tracking, Vercel Analytics
5. **Database**: PostgreSQL with connection pooling

## Performance Targets

- **Chat Response Time**: < 2 seconds (first token)
- **Workflow Generation**: < 10 seconds
- **Deployment**: < 5 seconds
- **Preview Load**: < 1 second

## Technology Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | Next.js 14 | Full-stack, great DX, Vercel deployment |
| AI Integration | Claude Code CLI | Best n8n workflow generation capability |
| Database | PostgreSQL | Reliable, good JSON support |
| Hosting | Vercel | Easy deployment, edge functions |
| Chat Interface | Vercel AI SDK | Streaming, excellent UX |
| Styling | Tailwind CSS | Fast development, customizable |
