# Natural Language Workflow Builder for n8n

> Create n8n workflows by describing what you want in plain English. Powered by Claude Code CLI.

## Overview

This project is a conversational interface that allows users to create n8n workflows using natural language. Simply describe your automation needs, and AI will generate, validate, and deploy working n8n workflows automatically.

**Example:**
```
You: "When someone submits my contact form, add their info to Google Sheets
     and notify me in Slack"

AI:  "I can create that! Just need a few details..."
     [Asks clarifying questions]
     [Generates workflow]
     [Deploys to your n8n instance]

Result: ✓ Workflow deployed and active!
```

## Why This Project?

Creating workflows in n8n requires understanding:
- n8n's node system and JSON structure
- How different services integrate
- Manual configuration of each node

**With this app:**
- Describe in plain English
- Answer a few questions
- Get a working workflow in minutes

## Features (MVP)

✅ Natural language workflow creation
✅ AI-powered clarifying questions
✅ Support for 5 core integrations:
  - Webhook triggers
  - Slack notifications
  - Google Sheets
  - HTTP requests
  - Email
✅ Workflow preview before deployment
✅ Direct deployment to your n8n instance
✅ Clear error handling

## Quick Start

### Prerequisites

- Node.js 18+
- An n8n instance (self-hosted or cloud)
- n8n API key
- Anthropic API key (for Claude)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/n8n-claude-code.git
cd n8n-claude-code

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your configuration

# Run development server
npm run dev
```

Visit `http://localhost:3000`

### Environment Variables

```bash
# n8n Configuration
N8N_INSTANCE_URL=https://your-n8n-instance.com
N8N_API_KEY=your_n8n_api_key

# Anthropic API (for Claude Code)
ANTHROPIC_API_KEY=your_anthropic_api_key
```

## How It Works

1. **User describes workflow**
   ```
   "Send me a Slack message when someone hits my webhook"
   ```

2. **AI asks clarifying questions**
   ```
   - What should the webhook path be?
   - Which Slack channel?
   ```

3. **AI generates n8n workflow JSON**
   ```json
   {
     "name": "Webhook to Slack",
     "nodes": [...],
     "connections": {...}
   }
   ```

4. **User previews workflow**
   - See what it will do
   - Review all nodes and connections

5. **Deploy to n8n**
   - One-click deployment
   - Workflow activated automatically

## Supported Workflows

### Simple Workflows

- Webhook → Slack notification
- Webhook → Email
- Webhook → Google Sheets

### Multi-Step Workflows

- Webhook → Google Sheets → Slack
- Webhook → HTTP Request → Email
- Webhook → Multiple parallel actions

## Tech Stack

**Frontend:**
- Next.js 14 (App Router)
- React + TypeScript
- Tailwind CSS
- Vercel AI SDK

**Backend:**
- Next.js API Routes
- n8n REST API
- Claude Code CLI / Anthropic API

**Deployment:**
- Vercel

## Project Structure

```
/app                    # Next.js pages and API routes
/components             # React components
/lib                    # Core logic (n8n client, AI integration)
/types                  # TypeScript type definitions
/docs                   # Comprehensive documentation
CLAUDE.md               # Guide for Claude Code
```

## Documentation

Comprehensive documentation is available in the `/docs` folder:

- **[PROJECT_OVERVIEW.md](docs/PROJECT_OVERVIEW.md)** - High-level vision and goals
- **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Technical architecture and design
- **[USER_FLOW.md](docs/USER_FLOW.md)** - Detailed user journey
- **[MVP_SCOPE.md](docs/MVP_SCOPE.md)** - What's included/excluded in MVP
- **[API_INTEGRATION.md](docs/API_INTEGRATION.md)** - n8n API and integration details
- **[DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md)** - 3-week development plan
- **[CLAUDE.md](CLAUDE.md)** - Guide for AI workflow generation

## Development Roadmap

### Week 1: Foundation
- ✅ Project setup
- ✅ n8n API client
- ✅ Claude Code integration
- ✅ First working workflow

### Week 2: Core Features
- ⏳ Chat interface
- ⏳ Conversation flow
- ⏳ Workflow preview
- ⏳ Error handling

### Week 3: Polish
- ⏳ UI improvements
- ⏳ Real-world testing
- ⏳ Bug fixes
- ⏳ Documentation

See [DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) for details.

## MVP Limitations

**Supported:**
- Single workflow creation
- 5 core integrations
- Linear workflows (A → B → C)
- Basic parameters

**Not Yet Supported:**
- Workflow editing
- Conditional logic (IF nodes)
- Loops/iterations
- Multiple triggers
- Advanced node parameters

For advanced features, create the basic workflow here, then edit in n8n.

## Getting Your n8n API Key

1. Open your n8n instance
2. Go to **Settings** → **API**
3. Click **Create API Key**
4. Copy the key
5. Add to `.env.local`

## Example Workflows

### 1. Contact Form to Slack
```
User: "When someone submits my contact form, notify me in Slack"

Result: Webhook → Slack notification with form details
```

### 2. Lead Capture to Google Sheets
```
User: "Save form submissions to Google Sheets"

Result: Webhook → Google Sheets (append row)
```

### 3. Multi-Channel Notification
```
User: "When I get a new order, add to Sheets and email me"

Result: Webhook → Google Sheets → Email
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

### Development Setup

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Build for production
npm run build
```

## Troubleshooting

### "Connection to n8n failed"
- Check your n8n instance is running
- Verify the URL in `.env.local`
- Ensure API key is valid

### "Credential not found"
- Set up required credentials in n8n
- Go to n8n → Credentials → Add credential
- Try deploying again

### "Invalid workflow JSON"
- Report the issue with the workflow description
- Try simplifying the workflow
- Use supported integrations only

See [docs/API_INTEGRATION.md](docs/API_INTEGRATION.md) for more troubleshooting.

## Security

- API keys are stored in environment variables
- Never commit `.env.local` to git
- Use HTTPS for n8n instance
- Encrypt API keys in production

## Resources

- [n8n Documentation](https://docs.n8n.io/)
- [n8n API Reference](https://docs.n8n.io/api/)
- [n8n-mcp](https://www.n8n-mcp.com/)
- [Anthropic API Docs](https://docs.anthropic.com/)
- [Next.js Documentation](https://nextjs.org/docs)

## License

MIT License - see [LICENSE](LICENSE) for details.

## Acknowledgments

- [n8n](https://n8n.io/) - Workflow automation platform
- [Anthropic](https://www.anthropic.com/) - Claude AI
- [Vercel](https://vercel.com/) - Deployment platform

## Contact

For questions or feedback:
- Open an issue
- Start a discussion
- Email: [your-email]

---

**Built with ❤️ using Claude Code**
