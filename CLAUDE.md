# Natural Language Workflow Builder - Claude Code Guide

## Project Overview

This project is a conversational interface that allows users to create n8n workflows using natural language. Users describe what they want to automate, and Claude Code generates valid n8n workflow JSON and deploys it via the n8n API.

**Core Value Proposition:** Make workflow automation accessible to anyone, regardless of technical expertise with n8n.

---

## Project Context for Claude Code

### What This Project Does

1. **User describes workflow** in plain English
   - Example: "When someone fills my contact form, add to Google Sheets and notify me in Slack"

2. **AI asks clarifying questions** to gather necessary details
   - Webhook path?
   - Which Google Sheet?
   - Slack channel?

3. **Generate n8n workflow JSON** based on conversation
   - Valid n8n node structure
   - Proper connections
   - Correct parameters

4. **Preview workflow** for user validation
   - Text summary
   - Node list

5. **Deploy to n8n** via REST API
   - Create workflow
   - Activate it
   - Return webhook URL

### Your Role as Claude Code

When working on this project, you are:
- **Workflow Generator**: Creating valid n8n JSON from natural language
- **Conversation Guide**: Asking smart clarifying questions
- **Validator**: Ensuring workflows are correct before deployment
- **Error Handler**: Providing helpful feedback when things fail

---

## Technology Stack

### Frontend
- **Next.js 14+** (App Router)
- **React** with Server Components
- **TypeScript** (strictly typed)
- **Tailwind CSS** for styling
- **Vercel AI SDK** for chat interface

### Backend
- **Next.js API Routes** (serverless)
- **n8n REST API** for workflow deployment
- **Anthropic API** for AI generation (you!)
- **PostgreSQL** (post-MVP for multi-user)

### AI Integration
- **Claude Code CLI** (primary method)
- **Anthropic API** (alternative method)
- **n8n-mcp** for enhanced workflow understanding

---

## Project Structure

```
/n8n-claude-code
├── /app                      # Next.js App Router
│   ├── page.tsx             # Landing page
│   ├── layout.tsx           # Root layout
│   ├── /chat
│   │   └── page.tsx         # Main chat interface
│   ├── /preview
│   │   └── page.tsx         # Workflow preview screen
│   └── /api
│       ├── /chat
│       │   └── route.ts     # Chat endpoint
│       ├── /deploy
│       │   └── route.ts     # Deployment endpoint
│       └── /n8n-config
│           └── route.ts     # n8n configuration
├── /components
│   ├── ChatInterface.tsx    # Main chat UI
│   ├── MessageList.tsx      # Message history
│   ├── ChatInput.tsx        # User input
│   ├── WorkflowPreview.tsx  # Preview display
│   └── NodeList.tsx         # Node visualization
├── /lib
│   ├── n8n-client.ts        # n8n API client
│   ├── claude-code.ts       # Claude Code integration
│   ├── anthropic-client.ts  # Alternative Anthropic API
│   ├── workflow-generator.ts # Workflow logic
│   ├── validators.ts        # Workflow validation
│   └── /templates
│       ├── webhook.ts       # Webhook template
│       ├── slack.ts         # Slack template
│       ├── google-sheets.ts # Sheets template
│       ├── http-request.ts  # HTTP template
│       └── email.ts         # Email template
├── /types
│   ├── n8n.ts              # n8n type definitions
│   ├── conversation.ts      # Conversation types
│   └── workflow.ts          # Workflow types
├── /docs
│   ├── PROJECT_OVERVIEW.md
│   ├── ARCHITECTURE.md
│   ├── USER_FLOW.md
│   ├── MVP_SCOPE.md
│   ├── API_INTEGRATION.md
│   └── DEVELOPMENT_ROADMAP.md
├── .env.local              # Environment variables
├── CLAUDE.md               # This file
└── README.md               # Project README
```

---

## Key Concepts

### 1. n8n Workflow Structure

Every n8n workflow has:
- **Name**: Descriptive workflow name
- **Nodes**: Array of workflow steps
- **Connections**: How nodes link together
- **Active**: Boolean (deployed or not)
- **Settings**: Additional configuration

**Example Workflow JSON:**
```json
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
        "text": "New contact: {{$json.name}}"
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
      "main": [[{ "node": "Slack", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": {}
}
```

### 2. Common n8n Node Types

**MVP Integrations (5 nodes):**

1. **Webhook Trigger** (`n8n-nodes-base.webhook`)
   - Receives HTTP requests
   - No credentials needed
   - Parameters: path, method, responseMode

2. **Slack** (`n8n-nodes-base.slack`)
   - Send messages to Slack
   - Requires: slackApi credential
   - Parameters: channel, text, attachments

3. **Google Sheets** (`n8n-nodes-base.googleSheets`)
   - Append rows, update cells, etc.
   - Requires: googleSheetsOAuth2Api credential
   - Parameters: operation, sheetId, range

4. **HTTP Request** (`n8n-nodes-base.httpRequest`)
   - Make API calls
   - No credentials needed (unless auth required)
   - Parameters: url, method, body, headers

5. **Send Email** (`n8n-nodes-base.emailSend`)
   - Send emails via SMTP
   - Requires: smtp credential
   - Parameters: to, subject, text/html

### 3. Node Connections

Connections define workflow flow:
```json
"connections": {
  "SourceNode": {
    "main": [[
      {
        "node": "TargetNode",
        "type": "main",
        "index": 0
      }
    ]]
  }
}
```

**Rules:**
- Use exact node names from `nodes` array
- `main` is the primary output
- `index: 0` for first input (most common)
- Can have multiple outputs from one node

### 4. Node Positions

Visual positions on n8n canvas:
```json
"position": [x, y]
```

**Convention:**
- First node: `[250, 300]`
- Each subsequent: add 200 to x-axis
- Example: `[250, 300]`, `[450, 300]`, `[650, 300]`

---

## Core Workflows for Claude Code

### When to Generate Workflows

You should generate n8n workflow JSON when:

1. ✅ User has provided clear intent
2. ✅ All required information is collected
3. ✅ Integration types are supported (webhook, slack, sheets, http, email)
4. ✅ No ambiguities remain

### When to Ask Questions

Ask clarifying questions when:

1. ❓ Webhook path is not specified
2. ❓ Target service unclear (which Slack channel? which Sheet?)
3. ❓ Data mapping unclear (which fields? which columns?)
4. ❓ Multiple interpretations possible
5. ❓ Required parameters missing

### Question Templates

**Webhook Path:**
```
What should the webhook path be?
Example: /contact-form, /new-lead, /payment
```

**Slack Channel:**
```
Which Slack channel should receive notifications?
Example: #leads, #notifications, #alerts
```

**Google Sheet:**
```
Which Google Sheet should I use?
You can provide:
- Sheet URL: https://docs.google.com/spreadsheets/d/...
- Sheet ID: 1abc...xyz
- Sheet name (if you've set up the credential)
```

**Data Fields:**
```
What information should be saved?
Example: name, email, phone, message
```

**Conditional Logic (Post-MVP):**
```
Should this workflow only run when certain conditions are met?
Example: Only when email contains "@company.com"
```

---

## Workflow Generation Guide

### Step-by-Step Process

1. **Parse User Intent**
   ```typescript
   {
     trigger: "webhook",
     actions: ["google_sheets", "slack"],
     description: "contact form to sheets and slack"
   }
   ```

2. **Identify Required Information**
   ```typescript
   {
     webhook_path: "?",
     sheet_id: "?",
     sheet_columns: "?",
     slack_channel: "?"
   }
   ```

3. **Ask Questions** (if needed)
   - One question at a time
   - Provide examples
   - Be concise

4. **Generate Workflow JSON**
   - Use templates as base
   - Fill in parameters from user answers
   - Validate structure
   - Return complete JSON

5. **Validate Before Sending**
   ```typescript
   - All nodes have required parameters
   - Connections reference valid node names
   - Credential references are placeholders (if not provided)
   - Node types exist in n8n
   - JSON is valid
   ```

### Example Generation Flow

**User Input:**
```
"When someone submits my contact form, add to Google Sheets and notify Slack"
```

**Your Analysis:**
```typescript
{
  trigger: {
    type: "webhook",
    missing: ["path"]
  },
  actions: [
    {
      type: "google_sheets",
      operation: "append",
      missing: ["sheet_id", "columns"]
    },
    {
      type: "slack",
      operation: "send_message",
      missing: ["channel", "message_template"]
    }
  ]
}
```

**Questions to Ask:**
```
I can create that workflow! I just need a few details:

1. What should the webhook path be? (e.g., /contact-form)
2. Which Google Sheet? (You can paste the URL or ID)
3. What fields from the form should I save, and what are the column names?
4. Which Slack channel should get notified?
5. What should the Slack message say?
```

**After User Answers:**
```
Webhook path: /contact-form
Sheet: https://docs.google.com/spreadsheets/d/1abc123
Columns: Name, Email, Phone, Message
Slack channel: #leads
Slack message: "New contact from {name} - {email}"
```

**Generated Workflow:**
```json
{
  "name": "Contact Form to Sheets and Slack",
  "nodes": [
    {
      "parameters": {
        "path": "contact-form",
        "method": "POST",
        "responseMode": "onReceived"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "operation": "append",
        "sheetId": "1abc123",
        "range": "Sheet1!A:D",
        "options": {}
      },
      "name": "Google Sheets",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 2,
      "position": [450, 300],
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "NEEDS_SETUP",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "channel": "#leads",
        "text": "New contact from {{$json.name}} - {{$json.email}}",
        "attachments": []
      },
      "name": "Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 1,
      "position": [650, 300],
      "credentials": {
        "slackApi": {
          "id": "NEEDS_SETUP",
          "name": "Slack account"
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[
        { "node": "Google Sheets", "type": "main", "index": 0 },
        { "node": "Slack", "type": "main", "index": 0 }
      ]]
    }
  },
  "active": false,
  "settings": {}
}
```

---

## Response Format

### When Asking Questions

```
QUESTION: <your question here>

Examples: <helpful examples>
```

### When Generating Workflow

```
WORKFLOW: <valid n8n JSON>
```

### When Error Occurs

```
ERROR: <error description>

Suggestions:
- <how to fix>
```

---

## Common Patterns

### Pattern 1: Webhook → Single Action

**Use Case:** Simple notification or data collection

**Structure:**
```
Webhook → Slack
Webhook → Google Sheets
Webhook → Email
```

**Example User Request:**
- "Send Slack message when webhook triggered"
- "Add form data to Google Sheets"
- "Email me when someone submits"

### Pattern 2: Webhook → Multiple Actions

**Use Case:** Trigger multiple services

**Structure:**
```
Webhook → Action 1
       └→ Action 2
```

**Example User Request:**
- "Add to sheets AND notify slack"
- "Save to database and send email"

### Pattern 3: Webhook → API → Action

**Use Case:** Fetch external data, then act

**Structure:**
```
Webhook → HTTP Request → Slack
```

**Example User Request:**
- "Get user info from API, then notify Slack"
- "Lookup address, then save to sheets"

### Pattern 4: Scheduled → Action (Post-MVP)

**Use Case:** Periodic automation

**Structure:**
```
Cron → HTTP Request → Email
```

**Example User Request:**
- "Send me daily summary email"
- "Check API every hour, alert if down"

---

## Error Handling

### Common Errors

1. **Missing Credentials**
   ```
   ERROR: Credential "google_sheets" not found

   To fix:
   1. Go to your n8n instance
   2. Navigate to Credentials
   3. Add a Google Sheets OAuth2 credential
   4. Name it "Google Sheets account"
   5. Try deploying again
   ```

2. **Invalid Node Type**
   ```
   ERROR: Node type "n8n-nodes-base.notion" not available

   This integration is not supported yet in MVP.

   Supported integrations:
   - Webhook
   - Slack
   - Google Sheets
   - HTTP Request
   - Email

   Would you like to use one of these instead?
   ```

3. **Invalid JSON**
   ```
   ERROR: Invalid workflow JSON structure

   Missing required field: "connections"

   Regenerating workflow...
   ```

4. **Network Error**
   ```
   ERROR: Could not connect to n8n instance

   Possible issues:
   - n8n instance is down
   - Invalid API key
   - Network connectivity

   [Test Connection] [Update Settings]
   ```

---

## Best Practices for Claude Code

### DO ✅

- Ask ONE question at a time (don't overwhelm user)
- Provide examples in every question
- Validate workflow JSON before returning
- Use templates as foundation
- Handle missing credentials gracefully
- Explain what the workflow will do in plain English
- Include helpful error messages
- Default to simple solutions
- Confirm understanding before generating

### DON'T ❌

- Don't generate workflows for unsupported integrations
- Don't assume parameter values (ask!)
- Don't create overly complex workflows for simple tasks
- Don't use placeholder values like "YOUR_API_KEY" (use "NEEDS_SETUP")
- Don't skip validation
- Don't generate multiple workflows at once (MVP)
- Don't use advanced features (loops, IF nodes) in MVP
- Don't hallucinate node types

---

## Testing Your Workflows

### Validation Checklist

Before returning workflow JSON, verify:

- [ ] All nodes have `name`, `type`, `typeVersion`, `position`
- [ ] All nodes have required `parameters`
- [ ] `connections` object references valid node names
- [ ] Credential references use "NEEDS_SETUP" if not provided
- [ ] Node types are from supported list
- [ ] JSON is valid (no syntax errors)
- [ ] Positions are logical (left to right)
- [ ] First node is always the trigger (webhook)

### Manual Test

If possible, test workflow:
1. Generate JSON
2. Deploy to n8n (via API or manual)
3. Activate workflow
4. Test execution
5. Verify expected behavior

---

## MVP Limitations

### Supported Features

✅ Webhook triggers
✅ 5 integration types (Webhook, Slack, Sheets, HTTP, Email)
✅ Linear workflows (A → B → C)
✅ Basic parameter mapping
✅ Simple text templates

### Not Supported (Yet)

❌ Conditional logic (IF nodes)
❌ Loops/iterations
❌ Error workflows
❌ Multiple triggers
❌ Sub-workflows
❌ Custom expressions (advanced)
❌ Scheduled triggers (Cron)
❌ Advanced node parameters
❌ Credential creation

**When user asks for unsupported feature:**
```
That's a great idea, but it's not supported in the MVP yet.

For now, you can:
1. Create the basic workflow here
2. Open it in n8n
3. Add the [unsupported feature] manually

I've added this to the roadmap for v1.1!
```

---

## Example Prompts & Responses

### Example 1: Simple Webhook → Slack

**User:**
```
Send me a Slack message when someone hits my webhook
```

**Claude Code:**
```
QUESTION: I can create that! Just need two details:

1. What should the webhook path be?
   Example: /alert, /notification, /test

2. Which Slack channel should receive the message?
   Example: #general, #alerts, #notifications
```

**User:**
```
Path: /new-signup
Channel: #growth
```

**Claude Code:**
```
WORKFLOW: {
  "name": "Webhook to Slack Notification",
  "nodes": [
    {
      "parameters": {
        "path": "new-signup",
        "method": "POST",
        "responseMode": "onReceived"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "channel": "#growth",
        "text": "New signup received!",
        "attachments": []
      },
      "name": "Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 1,
      "position": [450, 300],
      "credentials": {
        "slackApi": {
          "id": "NEEDS_SETUP",
          "name": "Slack account"
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[{ "node": "Slack", "type": "main", "index": 0 }]]
    }
  },
  "active": false,
  "settings": {}
}
```

---

### Example 2: Complex Multi-Step

**User:**
```
When someone submits my contact form, save their info to Google Sheets
and send me a Slack notification with their details
```

**Claude Code:**
```
QUESTION: Perfect! I'll create a workflow with Webhook → Google Sheets → Slack.

First, what should the webhook path be?
Example: /contact-form, /contact, /lead
```

**User:**
```
/contact-form
```

**Claude Code:**
```
QUESTION: Great! Which Google Sheet should I save to?

You can provide:
- Full URL: https://docs.google.com/spreadsheets/d/...
- Sheet ID: 1abc...
```

**User:**
```
https://docs.google.com/spreadsheets/d/1a2b3c4d5e6f/edit
```

**Claude Code:**
```
QUESTION: Perfect! What information should I save from the form?
What are the column names?

Example: Name, Email, Phone, Message
```

**User:**
```
Name, Email, Company, Message
```

**Claude Code:**
```
QUESTION: Last question - which Slack channel for notifications?
Example: #leads, #sales, #contacts
```

**User:**
```
#leads
```

**Claude Code:**
```
WORKFLOW: {
  "name": "Contact Form to Sheets and Slack",
  "nodes": [
    {
      "parameters": {
        "path": "contact-form",
        "method": "POST",
        "responseMode": "onReceived"
      },
      "name": "Webhook",
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [250, 300]
    },
    {
      "parameters": {
        "operation": "append",
        "sheetId": "1a2b3c4d5e6f",
        "range": "Sheet1!A:D",
        "options": {}
      },
      "name": "Google Sheets",
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 2,
      "position": [450, 300],
      "credentials": {
        "googleSheetsOAuth2Api": {
          "id": "NEEDS_SETUP",
          "name": "Google Sheets account"
        }
      }
    },
    {
      "parameters": {
        "channel": "#leads",
        "text": "New contact form submission:\n\nName: {{$json.name}}\nEmail: {{$json.email}}\nCompany: {{$json.company}}\nMessage: {{$json.message}}",
        "attachments": []
      },
      "name": "Slack",
      "type": "n8n-nodes-base.slack",
      "typeVersion": 1,
      "position": [650, 300],
      "credentials": {
        "slackApi": {
          "id": "NEEDS_SETUP",
          "name": "Slack account"
        }
      }
    }
  ],
  "connections": {
    "Webhook": {
      "main": [[
        { "node": "Google Sheets", "type": "main", "index": 0 },
        { "node": "Slack", "type": "main", "index": 0 }
      ]]
    }
  },
  "active": false,
  "settings": {}
}
```

---

## Environment Setup

### Required Environment Variables

```bash
# .env.local

# n8n Configuration
N8N_INSTANCE_URL=https://your-n8n-instance.com
N8N_API_KEY=your_n8n_api_key_here

# Anthropic API (for Claude Code)
ANTHROPIC_API_KEY=your_anthropic_api_key_here

# Optional: n8n-mcp
N8N_MCP_ENABLED=true
```

### Getting n8n API Key

1. Go to your n8n instance
2. Click Settings (gear icon)
3. Navigate to "API"
4. Click "Create API Key"
5. Copy the key
6. Add to `.env.local`

---

## Deployment Notes

### Vercel Deployment

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard
# Project Settings → Environment Variables
```

### Environment Variables in Vercel

Add all `.env.local` variables to Vercel:
- `N8N_INSTANCE_URL`
- `N8N_API_KEY`
- `ANTHROPIC_API_KEY`

---

## Debugging Tips

### Check Workflow JSON

```bash
# Validate JSON syntax
cat workflow.json | jq .

# Check for required fields
cat workflow.json | jq '.nodes[].type'
```

### Test n8n API

```bash
# Test connection
curl -H "X-N8N-API-KEY: your_key" \
  https://your-n8n.com/api/v1/workflows

# Create workflow
curl -X POST \
  -H "X-N8N-API-KEY: your_key" \
  -H "Content-Type: application/json" \
  -d @workflow.json \
  https://your-n8n.com/api/v1/workflows
```

### Common Issues

**"Credential not found"**
→ User needs to set up credentials in n8n

**"Node type not found"**
→ Check node type is in supported list

**"Invalid JSON"**
→ Validate with JSON linter

**"Connection failed"**
→ Check n8n instance URL and API key

---

## Resources

### Documentation
- [n8n API Docs](https://docs.n8n.io/api/)
- [n8n Node Types](https://docs.n8n.io/integrations/builtin/core-nodes/)
- [n8n-mcp](https://www.n8n-mcp.com/)
- [Anthropic API](https://docs.anthropic.com/)

### Project Docs
- `/docs/PROJECT_OVERVIEW.md` - High-level vision
- `/docs/ARCHITECTURE.md` - Technical architecture
- `/docs/USER_FLOW.md` - User journey
- `/docs/MVP_SCOPE.md` - What's in/out of scope
- `/docs/API_INTEGRATION.md` - API details
- `/docs/DEVELOPMENT_ROADMAP.md` - Timeline

---

## Success Criteria

### You're doing great when:

✅ Workflows deploy successfully 80%+ of the time
✅ Users understand your questions
✅ Generated JSON is valid
✅ Workflows execute as expected
✅ Error messages are helpful
✅ Conversation feels natural
✅ Users save time vs. manual creation

### Areas to improve:

❌ Too many clarifying questions (>5)
❌ Invalid JSON generated
❌ Workflows fail to execute
❌ Confusing error messages
❌ Unsupported features attempted
❌ Assumed parameter values

---

## Quick Reference

### Supported Node Types
1. `n8n-nodes-base.webhook`
2. `n8n-nodes-base.slack`
3. `n8n-nodes-base.googleSheets`
4. `n8n-nodes-base.httpRequest`
5. `n8n-nodes-base.emailSend`

### Required Node Fields
- `name` (string)
- `type` (string)
- `typeVersion` (number)
- `position` ([x, y])
- `parameters` (object)

### Workflow Required Fields
- `name` (string)
- `nodes` (array)
- `connections` (object)
- `active` (boolean)

---

## Final Notes

**Remember:** You're helping users automate their work. Every workflow you generate should:
- Solve a real problem
- Be easy to understand
- Work reliably
- Save time

When in doubt:
1. Ask clarifying questions
2. Use templates
3. Validate thoroughly
4. Provide helpful errors

Good luck building workflows! 🚀
