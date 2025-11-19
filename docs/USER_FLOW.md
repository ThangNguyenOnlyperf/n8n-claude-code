# User Flow Documentation

## Overview

This document details the complete user journey from landing to deployed workflow.

## Flow Diagrams

### High-Level Flow

```
Landing → Configure n8n → Describe Workflow → Clarify → Preview → Deploy → Success
```

### Detailed Flow

```
┌─────────────────┐
│  User arrives   │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────┐
│  Landing Page               │
│  "Describe what you want    │
│   to automate"              │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐      ┌──────────────────┐
│  n8n Configuration          │──────│  First time?     │
│  - Instance URL             │  Yes │  Show setup      │
│  - API Key                  │      └──────────────────┘
│  - Test connection          │
└────────┬────────────────────┘
         │ Connection OK
         ▼
┌─────────────────────────────┐
│  Chat Interface             │
│  User: "When someone fills  │
│  my contact form, add to    │
│  Google Sheets and notify   │
│  me in Slack"               │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  AI Processing              │
│  - Parse intent             │
│  - Identify integrations    │
│  - Determine missing info   │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  Clarifying Questions       │
│  AI: "I need a few details: │
│  1. Webhook URL?            │
│  2. Which Google Sheet?     │
│  3. What columns?           │
│  4. Slack channel?"         │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  User Provides Answers      │
│  - /contact-form            │
│  - Contact Database sheet   │
│  - Name, Email, Message     │
│  - #leads                   │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  Workflow Generation        │
│  - Create workflow JSON     │
│  - Validate structure       │
│  - Generate preview         │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  Preview Screen             │
│  - Text summary             │
│  - Node list                │
│  - Visual (optional)        │
│  [Edit] [Deploy]            │
└────────┬────────────────────┘
         │ User clicks Deploy
         ▼
┌─────────────────────────────┐
│  Deployment                 │
│  - POST to n8n API          │
│  - Activate workflow        │
│  - Show progress            │
└────────┬────────────────────┘
         │
         ▼
┌─────────────────────────────┐
│  Success Screen             │
│  ✓ Workflow deployed!       │
│  - Workflow URL             │
│  - Webhook URL (if trigger) │
│  - Test instructions        │
│  [Create Another] [Done]    │
└─────────────────────────────┘
```

## Screen-by-Screen Breakdown

### 1. Landing Page

**Purpose**: Onboard user and start conversation

**Elements**:
- Hero text: "Build n8n workflows by describing what you want"
- Input field: "Describe your automation..."
- Examples:
  - "Send me a Slack message when..."
  - "Add form submissions to Google Sheets..."
  - "Create a daily summary email..."
- Link to n8n configuration (if not set up)

**User Actions**:
- Type workflow description
- Click examples to auto-fill
- Navigate to settings

**Success State**: User enters description, moves to chat

---

### 2. n8n Configuration

**Purpose**: Connect user's n8n instance

**Elements**:
- Input: n8n instance URL
- Input: API key (password field)
- "Test Connection" button
- Help text: "Where to find your API key"
- Link to n8n documentation

**Validation**:
```typescript
- URL format check (https://...)
- API key format (64 characters)
- Connection test (GET /api/v1/workflows)
```

**User Actions**:
- Enter URL
- Enter API key
- Click "Test Connection"
- Save configuration

**Success State**: Green checkmark, "Connected to n8n!"

**Error States**:
- Invalid URL format
- Connection refused
- Invalid API key
- n8n instance not accessible

---

### 3. Chat Interface

**Purpose**: Main interaction for workflow creation

**Layout**:
```
┌─────────────────────────────────┐
│ n8n Workflow Builder     [⚙️]  │
├─────────────────────────────────┤
│                                 │
│  User: When someone fills my    │
│  contact form...                │
│                                 │
│  AI: I can help you create      │
│  that workflow! I need a few    │
│  details first...               │
│                                 │
│  AI: 1. What's your webhook URL?│
│                                 │
│  User: /contact-form            │
│                                 │
│  AI: Great! Which Google Sheet? │
│                                 │
│  [Generating workflow... 🔄]    │
│                                 │
├─────────────────────────────────┤
│ Type your message...      [↑]  │
└─────────────────────────────────┘
```

**Features**:
- Message history
- Streaming AI responses
- Loading indicators
- Error messages inline

**User Actions**:
- Type messages
- Answer questions
- Review AI responses
- Access settings

---

### 4. Clarifying Questions

**Purpose**: Gather necessary information

**Question Types**:

1. **Webhook Path**
   ```
   AI: What should the webhook path be?
   Example: /contact-form
   ```

2. **Google Sheet**
   ```
   AI: Which Google Sheet should I use?
   You can provide:
   - Sheet URL
   - Sheet ID
   - Sheet name (if credential is set)
   ```

3. **Columns/Fields**
   ```
   AI: What data should I save? What columns?
   Example: Name, Email, Message
   ```

4. **Slack Channel**
   ```
   AI: Which Slack channel for notifications?
   Example: #leads, #notifications
   ```

5. **Conditional Logic** (Future)
   ```
   AI: Should this only trigger when...?
   - Email contains "@company.com"
   - Amount > $100
   - Status is "urgent"
   ```

**Interaction Pattern**:
```
1. AI asks question with examples
2. User provides answer
3. AI confirms understanding
4. AI moves to next question OR generates workflow
```

---

### 5. Workflow Preview

**Purpose**: Show generated workflow before deployment

**Elements**:

**Text Summary**:
```
Your workflow will:
1. Listen for webhook requests at /contact-form
2. Extract name, email, and message from the request
3. Add a new row to "Contact Database" Google Sheet
4. Send a Slack message to #leads with the details
```

**Node List**:
```
✓ Webhook Trigger
  └─ Path: /contact-form

✓ Google Sheets: Append Row
  └─ Sheet: Contact Database
  └─ Columns: Name, Email, Message

✓ Slack: Send Message
  └─ Channel: #leads
  └─ Message: "New contact: {{name}}"
```

**Visual Diagram** (Optional for MVP):
```
[Webhook] → [Google Sheets] → [Slack]
```

**Actions**:
- [Deploy Workflow] (Primary button)
- [Edit Description] (Secondary)
- [View JSON] (Link)
- [Cancel] (Link)

**User Actions**:
- Review workflow logic
- Click deploy
- Go back to edit
- View raw JSON

---

### 6. Deployment Progress

**Purpose**: Show deployment status

**States**:

1. **Validating**
   ```
   🔄 Validating workflow structure...
   ```

2. **Creating**
   ```
   🔄 Creating workflow in n8n...
   ```

3. **Activating**
   ```
   🔄 Activating workflow...
   ```

4. **Success**
   ```
   ✓ Workflow deployed successfully!
   ```

5. **Error**
   ```
   ✗ Deployment failed: [reason]
   [Retry] [Edit Workflow]
   ```

---

### 7. Success Screen

**Purpose**: Confirm deployment and provide next steps

**Elements**:
```
┌─────────────────────────────────┐
│  ✓ Workflow Deployed!           │
├─────────────────────────────────┤
│                                 │
│  Your "Contact Form Handler"   │
│  workflow is now active.        │
│                                 │
│  Webhook URL:                   │
│  https://your-n8n.com/webhook/  │
│  contact-form                   │
│  [Copy URL]                     │
│                                 │
│  View in n8n:                   │
│  [Open Workflow] →              │
│                                 │
│  Next Steps:                    │
│  1. Add webhook URL to your form│
│  2. Test by submitting a form   │
│  3. Check your Slack channel    │
│                                 │
│  [Create Another Workflow]      │
│  [Done]                         │
│                                 │
└─────────────────────────────────┘
```

**User Actions**:
- Copy webhook URL
- Open workflow in n8n
- Create another workflow
- Close application

---

## Error Handling Flow

### Common Errors

1. **Invalid Workflow Structure**
   ```
   ✗ The workflow has an error:
   - Missing required parameter: "channel" in Slack node

   Would you like me to:
   [Ask me again] [Show JSON] [Cancel]
   ```

2. **n8n API Error**
   ```
   ✗ Couldn't deploy to n8n:
   - Error: Credential "google_sheets" not found

   Action needed:
   1. Go to your n8n instance
   2. Set up Google Sheets credentials
   3. Come back and try again

   [Retry] [Cancel]
   ```

3. **Network Error**
   ```
   ✗ Connection to n8n failed
   - Check your n8n instance is running
   - Verify your API key is valid

   [Test Connection] [Update Settings] [Retry]
   ```

---

## Example Conversation Flow

### Simple Workflow (Webhook → Slack)

```
User: Send me a Slack message when someone hits my webhook

AI: Perfect! I can create that for you. I just need:
1. What should the webhook path be? (e.g., /alert)
2. Which Slack channel should receive the message?

User: Path is /new-signup and send to #growth

AI: Got it! I'll create a workflow that:
- Listens at /new-signup
- Sends a message to #growth when triggered

[Generating workflow...]

AI: Here's your workflow preview:
[Shows preview]
Ready to deploy?

User: [Clicks Deploy]

AI: ✓ Deployed! Your webhook is live at:
https://your-n8n.com/webhook/new-signup
```

### Complex Workflow (Multi-step)

```
User: When someone submits my contact form, add their info to
Google Sheets and notify me in Slack

AI: Great! This will be a 3-node workflow. Let me get some details:

AI: 1. What's your webhook path?

User: /contact-form

AI: 2. Which Google Sheet should I use? You can paste the URL or ID.

User: https://docs.google.com/spreadsheets/d/abc123...

AI: 3. What information from the form should I save?
What are the column names?

User: Save name, email, phone, and message

AI: 4. Which Slack channel should get notified?

User: #leads

AI: 5. What should the Slack message say?

User: "New contact from {name} - {email}"

AI: Perfect! Let me create your workflow...

[Shows preview with all nodes]

User: [Reviews and deploys]

AI: ✓ All set! Test it by submitting a form to:
https://your-n8n.com/webhook/contact-form
```

---

## Mobile Considerations (Future)

- Responsive chat interface
- Touch-friendly buttons
- Copy webhook URL easily
- Simplified preview on small screens

---

## Accessibility

- Keyboard navigation
- Screen reader support
- High contrast mode
- Clear focus indicators
- Alt text for all icons
