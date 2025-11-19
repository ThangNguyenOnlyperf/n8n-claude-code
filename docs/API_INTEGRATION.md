# API Integration Documentation

## Overview

This document details how to integrate with n8n API and n8n-mcp, plus Claude Code CLI integration.

---

## n8n API Integration

### Authentication

**API Key Method** (Recommended for MVP)

```bash
# Get API key from n8n instance
# Settings → API → Create API Key
```

**Headers Required:**
```typescript
{
  'X-N8N-API-KEY': 'your-api-key-here',
  'Content-Type': 'application/json'
}
```

---

### API Endpoints Used

#### 1. Test Connection

```typescript
GET /api/v1/workflows

Response:
{
  "data": [
    {
      "id": "1",
      "name": "My Workflow",
      "active": true,
      "nodes": [...],
      "connections": {...}
    }
  ]
}

// Use this to verify API key is valid
```

#### 2. Create Workflow

```typescript
POST /api/v1/workflows

Request Body:
{
  "name": "Contact Form Handler",
  "nodes": [
    {
      "parameters": {
        "path": "contact-form",
        "method": "POST"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "channel": "#leads",
        "text": "New contact received!"
      },
      "name": "Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 1,
      "position": [450, 300],
      "credentials": {
        "slackApi": {
          "id": "1",
          "name": "Slack account"
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [
        [
          {
            "node": "Slack",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {}
}

Response:
{
  "data": {
    "id": "5",
    "name": "Contact Form Handler",
    "active": false,
    "nodes": [...],
    "connections": {...},
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

#### 3. Activate Workflow

```typescript
PATCH /api/v1/workflows/5

Request Body:
{
  "active": true
}

Response:
{
  "data": {
    "id": "5",
    "active": true,
    ...
  }
}
```

#### 4. Get Workflow

```typescript
GET /api/v1/workflows/5

Response:
{
  "data": {
    "id": "5",
    "name": "Contact Form Handler",
    "active": true,
    "nodes": [...],
    "connections": {...}
  }
}
```

#### 5. Update Workflow

```typescript
PATCH /api/v1/workflows/5

Request Body:
{
  "name": "Updated Name",
  "nodes": [...],
  "connections": {...}
}
```

#### 6. Delete Workflow

```typescript
DELETE /api/v1/workflows/5

Response: 204 No Content
```

#### 7. Get Credentials

```typescript
GET /api/v1/credentials

Response:
{
  "data": [
    {
      "id": "1",
      "name": "Slack account",
      "type": "slackApi",
      "createdAt": "2024-01-10T08:00:00.000Z"
    },
    {
      "id": "2",
      "name": "Google Sheets",
      "type": "googleSheetsOAuth2Api",
      "createdAt": "2024-01-12T09:30:00.000Z"
    }
  ]
}

// Used to check if required credentials exist
```

---

### n8n API Client Implementation

```typescript
// lib/n8n-client.ts

interface N8nConfig {
  baseUrl: string;
  apiKey: string;
}

interface WorkflowNode {
  parameters: Record<string, any>;
  name: string;
  type: string;
  typeVersion: number;
  position: [number, number];
  credentials?: Record<string, { id: string; name: string }>;
}

interface WorkflowConnection {
  [nodeName: string]: {
    main: Array<Array<{ node: string; type: string; index: number }>>;
  };
}

interface Workflow {
  id?: string;
  name: string;
  nodes: WorkflowNode[];
  connections: WorkflowConnection;
  active: boolean;
  settings?: Record<string, any>;
}

class N8nClient {
  private baseUrl: string;
  private apiKey: string;

  constructor(config: N8nConfig) {
    this.baseUrl = config.baseUrl.replace(/\/$/, ''); // Remove trailing slash
    this.apiKey = config.apiKey;
  }

  private async request<T>(
    endpoint: string,
    options: RequestInit = {}
  ): Promise<T> {
    const url = `${this.baseUrl}${endpoint}`;

    const response = await fetch(url, {
      ...options,
      headers: {
        'X-N8N-API-KEY': this.apiKey,
        'Content-Type': 'application/json',
        ...options.headers,
      },
    });

    if (!response.ok) {
      const error = await response.text();
      throw new Error(`n8n API Error (${response.status}): ${error}`);
    }

    if (response.status === 204) {
      return {} as T;
    }

    return response.json();
  }

  async testConnection(): Promise<boolean> {
    try {
      await this.request('/api/v1/workflows');
      return true;
    } catch (error) {
      console.error('n8n connection test failed:', error);
      return false;
    }
  }

  async createWorkflow(workflow: Omit<Workflow, 'id'>): Promise<Workflow> {
    const response = await this.request<{ data: Workflow }>(
      '/api/v1/workflows',
      {
        method: 'POST',
        body: JSON.stringify(workflow),
      }
    );
    return response.data;
  }

  async activateWorkflow(id: string): Promise<Workflow> {
    const response = await this.request<{ data: Workflow }>(
      `/api/v1/workflows/${id}`,
      {
        method: 'PATCH',
        body: JSON.stringify({ active: true }),
      }
    );
    return response.data;
  }

  async getWorkflow(id: string): Promise<Workflow> {
    const response = await this.request<{ data: Workflow }>(
      `/api/v1/workflows/${id}`
    );
    return response.data;
  }

  async listWorkflows(): Promise<Workflow[]> {
    const response = await this.request<{ data: Workflow[] }>(
      '/api/v1/workflows'
    );
    return response.data;
  }

  async updateWorkflow(
    id: string,
    updates: Partial<Workflow>
  ): Promise<Workflow> {
    const response = await this.request<{ data: Workflow }>(
      `/api/v1/workflows/${id}`,
      {
        method: 'PATCH',
        body: JSON.stringify(updates),
      }
    );
    return response.data;
  }

  async deleteWorkflow(id: string): Promise<void> {
    await this.request(`/api/v1/workflows/${id}`, {
      method: 'DELETE',
    });
  }

  async listCredentials(): Promise<Array<{ id: string; name: string; type: string }>> {
    const response = await this.request<{
      data: Array<{ id: string; name: string; type: string }>;
    }>('/api/v1/credentials');
    return response.data;
  }

  async getWebhookUrl(workflowId: string, path: string): Promise<string> {
    // Webhook URL format: {n8n-url}/webhook/{path}
    return `${this.baseUrl}/webhook/${path}`;
  }
}

export default N8nClient;
```

---

## n8n-mcp Integration

**n8n-mcp** is a Model Context Protocol server for n8n workflows.

### Installation

```bash
npm install @n8n-mcp/server
```

### Usage

```typescript
// lib/n8n-mcp-client.ts

import { N8nMcpServer } from '@n8n-mcp/server';

interface McpConfig {
  n8nUrl: string;
  apiKey: string;
}

class N8nMcpClient {
  private server: N8nMcpServer;

  constructor(config: McpConfig) {
    this.server = new N8nMcpServer({
      n8nUrl: config.n8nUrl,
      apiKey: config.apiKey,
    });
  }

  async generateWorkflow(description: string): Promise<any> {
    // Use MCP to help generate workflow structure
    return this.server.generateWorkflow({
      description,
      integrations: ['webhook', 'slack'],
    });
  }

  async validateWorkflow(workflow: any): Promise<{ valid: boolean; errors?: string[] }> {
    return this.server.validateWorkflow(workflow);
  }
}

export default N8nMcpClient;
```

### n8n-mcp Resources

- Documentation: https://www.n8n-mcp.com/
- GitHub: https://github.com/n8n-io/n8n-mcp
- Examples: https://www.n8n-mcp.com/examples

---

## Claude Code CLI Integration

### Setup

```bash
# Install Claude Code CLI globally
npm install -g @anthropic-ai/claude-code-cli

# Or use it via npx
npx @anthropic-ai/claude-code-cli
```

### Integration Approach

```typescript
// lib/claude-code.ts

import { spawn } from 'child_process';

interface ClaudeCodeConfig {
  apiKey: string;
  workingDirectory: string;
}

interface ConversationContext {
  messages: Array<{
    role: 'user' | 'assistant';
    content: string;
  }>;
  n8nDocumentation?: string;
  availableIntegrations?: string[];
}

class ClaudeCodeClient {
  private apiKey: string;
  private workingDir: string;

  constructor(config: ClaudeCodeConfig) {
    this.apiKey = config.apiKey;
    this.workingDir = config.workingDirectory;
  }

  async generateWorkflow(
    userMessage: string,
    context: ConversationContext
  ): Promise<{ workflow?: any; question?: string; error?: string }> {
    return new Promise((resolve, reject) => {
      const prompt = this.buildPrompt(userMessage, context);

      const claudeProcess = spawn('claude-code', ['--api-key', this.apiKey], {
        cwd: this.workingDir,
      });

      let output = '';
      let errorOutput = '';

      claudeProcess.stdout.on('data', (data) => {
        output += data.toString();
      });

      claudeProcess.stderr.on('data', (data) => {
        errorOutput += data.toString();
      });

      claudeProcess.on('close', (code) => {
        if (code !== 0) {
          reject(new Error(`Claude Code failed: ${errorOutput}`));
          return;
        }

        try {
          const response = this.parseResponse(output);
          resolve(response);
        } catch (error) {
          reject(error);
        }
      });

      // Send prompt to Claude Code
      claudeProcess.stdin.write(prompt);
      claudeProcess.stdin.end();
    });
  }

  private buildPrompt(userMessage: string, context: ConversationContext): string {
    return `
You are an expert n8n workflow builder. Generate valid n8n workflow JSON based on user descriptions.

Available integrations: ${context.availableIntegrations?.join(', ')}

Previous conversation:
${context.messages.map(m => `${m.role}: ${m.content}`).join('\n')}

User request: ${userMessage}

Instructions:
1. If you need more information, respond with: QUESTION: <your question>
2. If you have enough information, respond with: WORKFLOW: <valid n8n JSON>
3. Ensure all node types exist in n8n
4. Include proper connections between nodes
5. Set reasonable default positions

n8n Documentation:
${context.n8nDocumentation || 'Standard n8n node types'}
`;
  }

  private parseResponse(output: string): {
    workflow?: any;
    question?: string;
    error?: string;
  } {
    if (output.includes('QUESTION:')) {
      const question = output.split('QUESTION:')[1].trim();
      return { question };
    }

    if (output.includes('WORKFLOW:')) {
      const jsonStr = output.split('WORKFLOW:')[1].trim();
      try {
        const workflow = JSON.parse(jsonStr);
        return { workflow };
      } catch (error) {
        return { error: 'Invalid JSON generated' };
      }
    }

    return { error: 'Unexpected response format' };
  }
}

export default ClaudeCodeClient;
```

### Alternative: Direct Anthropic API

```typescript
// lib/anthropic-client.ts

import Anthropic from '@anthropic-ai/sdk';

interface AnthropicConfig {
  apiKey: string;
}

class AnthropicClient {
  private client: Anthropic;

  constructor(config: AnthropicConfig) {
    this.client = new Anthropic({
      apiKey: config.apiKey,
    });
  }

  async generateWorkflow(
    userMessage: string,
    context: ConversationContext
  ): Promise<{ workflow?: any; question?: string }> {
    const response = await this.client.messages.create({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 4096,
      system: `You are an expert n8n workflow generator.
      Output valid n8n workflow JSON or ask clarifying questions.
      Always respond with either QUESTION: or WORKFLOW:`,
      messages: [
        ...context.messages,
        {
          role: 'user',
          content: userMessage,
        },
      ],
    });

    const content = response.content[0].text;

    if (content.includes('QUESTION:')) {
      return { question: content.split('QUESTION:')[1].trim() };
    }

    if (content.includes('WORKFLOW:')) {
      const jsonStr = content.split('WORKFLOW:')[1].trim();
      return { workflow: JSON.parse(jsonStr) };
    }

    throw new Error('Unexpected response format');
  }

  async *streamWorkflow(
    userMessage: string,
    context: ConversationContext
  ): AsyncGenerator<string> {
    const stream = await this.client.messages.create({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 4096,
      stream: true,
      messages: [
        ...context.messages,
        { role: 'user', content: userMessage },
      ],
    });

    for await (const event of stream) {
      if (event.type === 'content_block_delta') {
        yield event.delta.text;
      }
    }
  }
}

export default AnthropicClient;
```

---

## Workflow Templates

### Template: Webhook → Slack

```typescript
export const WEBHOOK_SLACK_TEMPLATE = {
  name: 'Webhook to Slack',
  nodes: [
    {
      parameters: {
        path: '{{webhook_path}}',
        method: 'POST',
        responseMode: 'onReceived',
      },
      name: 'Webhook',
      type: 'n8n-nodes-base.webhook',
      typeVersion: 1,
      position: [250, 300],
    },
    {
      parameters: {
        channel: '{{slack_channel}}',
        text: '{{slack_message}}',
        attachments: [],
      },
      name: 'Slack',
      type: 'n8n-nodes-base.slack',
      typeVersion: 1,
      position: [450, 300],
      credentials: {
        slackApi: {
          id: '{{slack_credential_id}}',
          name: 'Slack account',
        },
      },
    },
  ],
  connections: {
    Webhook: {
      main: [[{ node: 'Slack', type: 'main', index: 0 }]],
    },
  },
  active: false,
  settings: {},
};
```

### Template: Webhook → Google Sheets

```typescript
export const WEBHOOK_SHEETS_TEMPLATE = {
  name: 'Webhook to Google Sheets',
  nodes: [
    {
      parameters: {
        path: '{{webhook_path}}',
        method: 'POST',
      },
      name: 'Webhook',
      type: 'n8n-nodes-base.webhook',
      typeVersion: 1,
      position: [250, 300],
    },
    {
      parameters: {
        operation: 'append',
        sheetId: '{{sheet_id}}',
        range: '{{sheet_range}}',
        options: {},
      },
      name: 'Google Sheets',
      type: 'n8n-nodes-base.googleSheets',
      typeVersion: 2,
      position: [450, 300],
      credentials: {
        googleSheetsOAuth2Api: {
          id: '{{sheets_credential_id}}',
          name: 'Google Sheets account',
        },
      },
    },
  ],
  connections: {
    Webhook: {
      main: [[{ node: 'Google Sheets', type: 'main', index: 0 }]],
    },
  },
  active: false,
  settings: {},
};
```

---

## Error Handling

### Common Errors

```typescript
enum N8nErrorCode {
  INVALID_API_KEY = 'INVALID_API_KEY',
  WORKFLOW_NOT_FOUND = 'WORKFLOW_NOT_FOUND',
  INVALID_WORKFLOW_JSON = 'INVALID_WORKFLOW_JSON',
  CREDENTIAL_NOT_FOUND = 'CREDENTIAL_NOT_FOUND',
  NODE_TYPE_NOT_FOUND = 'NODE_TYPE_NOT_FOUND',
  CONNECTION_ERROR = 'CONNECTION_ERROR',
}

class N8nError extends Error {
  constructor(
    public code: N8nErrorCode,
    message: string,
    public statusCode?: number
  ) {
    super(message);
    this.name = 'N8nError';
  }
}

// Usage
try {
  await n8nClient.createWorkflow(workflow);
} catch (error) {
  if (error instanceof N8nError) {
    switch (error.code) {
      case N8nErrorCode.INVALID_API_KEY:
        // Handle invalid API key
        break;
      case N8nErrorCode.CREDENTIAL_NOT_FOUND:
        // Prompt user to set up credentials
        break;
      // ... other cases
    }
  }
}
```

---

## Rate Limiting

```typescript
// Simple rate limiter
class RateLimiter {
  private requests: number[] = [];
  private maxRequests: number;
  private windowMs: number;

  constructor(maxRequests: number, windowMs: number) {
    this.maxRequests = maxRequests;
    this.windowMs = windowMs;
  }

  async checkLimit(): Promise<boolean> {
    const now = Date.now();
    this.requests = this.requests.filter(time => now - time < this.windowMs);

    if (this.requests.length >= this.maxRequests) {
      return false;
    }

    this.requests.push(now);
    return true;
  }
}

// Usage
const limiter = new RateLimiter(10, 60000); // 10 requests per minute

if (!(await limiter.checkLimit())) {
  throw new Error('Rate limit exceeded');
}
```

---

## Testing

```typescript
// __tests__/n8n-client.test.ts

import N8nClient from '../lib/n8n-client';

describe('N8nClient', () => {
  let client: N8nClient;

  beforeEach(() => {
    client = new N8nClient({
      baseUrl: 'https://test-n8n.com',
      apiKey: 'test-key',
    });
  });

  test('should create workflow', async () => {
    const workflow = {
      name: 'Test Workflow',
      nodes: [],
      connections: {},
      active: false,
    };

    const result = await client.createWorkflow(workflow);
    expect(result.id).toBeDefined();
  });

  test('should handle invalid API key', async () => {
    const badClient = new N8nClient({
      baseUrl: 'https://test-n8n.com',
      apiKey: 'invalid',
    });

    await expect(badClient.testConnection()).resolves.toBe(false);
  });
});
```

---

## Environment Variables

```bash
# .env.local

# n8n Configuration
N8N_INSTANCE_URL=https://your-n8n-instance.com
N8N_API_KEY=your_api_key_here

# Claude/Anthropic API
ANTHROPIC_API_KEY=your_anthropic_key_here

# Optional: n8n-mcp
N8N_MCP_ENABLED=true
```

---

## Next Steps

1. Implement n8n API client
2. Test connection to n8n instance
3. Integrate Claude Code CLI
4. Build workflow templates
5. Add validation layer
6. Implement error handling
