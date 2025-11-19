# Natural Language Workflow Builder - Project Overview

## Vision

Build an application that allows users to create n8n workflows through natural language conversation, leveraging Claude Code CLI to generate workflow JSON and deploy via n8n API.

## Problem Statement

Creating automation workflows in n8n requires:
- Understanding n8n's node system and JSON structure
- Manual configuration of each node
- Knowledge of how different services integrate
- Time-consuming trial and error

## Solution

A conversational interface where users describe their automation needs in plain English, and AI generates, validates, and deploys working n8n workflows automatically.

## Key Benefits

1. **Accessibility**: No need to understand n8n's technical details
2. **Speed**: Create workflows in minutes instead of hours
3. **Intelligence**: AI asks clarifying questions to ensure correct implementation
4. **Validation**: Preview workflows before deployment
5. **Learning**: Users can see the generated JSON to learn n8n structure

## Target Users (MVP)

- **Primary**: Individual developers/makers who use n8n
- **Secondary**: Small teams automating business processes
- **Initial**: Single user (founder) for validation

## Success Metrics

For MVP validation:
- Can generate working workflows 80%+ of the time
- Faster than manual n8n creation for simple workflows (< 5 nodes)
- User satisfaction with conversational interface
- Identification of most-requested integrations

## Constraints

### In Scope (MVP)
- Single workflow creation per session
- 3-5 core integrations
- Basic n8n instance connection
- Workflow preview and deployment
- Simple error handling

### Out of Scope (MVP)
- Multi-user authentication
- Workflow editing/versioning
- Complex credential management
- Analytics/monitoring
- Template library
- Enterprise features

## Technology Stack

### Frontend
- **Framework**: Next.js 14+ (App Router)
- **UI**: React with Tailwind CSS
- **Chat Interface**: Vercel AI SDK for streaming
- **State Management**: React Context or Zustand

### Backend
- **API Routes**: Next.js API routes
- **Database**: PostgreSQL (or encrypted env vars for single-user MVP)
- **Authentication**: NextAuth.js (post-MVP)

### AI Integration
- **Primary**: Claude Code CLI (via child process)
- **Alternative**: Anthropic API with n8n-specific prompts
- **Context**: n8n API documentation and workflow schemas

### n8n Integration
- **API**: n8n REST API
- **MCP**: n8n-mcp for enhanced workflow generation
- **Deployment**: Direct API calls to user's n8n instance

## Development Phases

### Phase 1: Proof of Concept (Week 1)
- Basic chat interface
- Claude Code CLI integration
- Generate simple 2-node workflows
- Manual testing

### Phase 2: MVP Core (Week 2)
- Conversation flow with clarifying questions
- n8n API deployment
- Error handling
- 3-5 integration support

### Phase 3: Polish & Validation (Week 3)
- Workflow preview
- Real-world testing
- Bug fixes
- Self-dogfooding

### Phase 4: Post-MVP (Future)
- User feedback integration
- Additional integrations
- Workflow editing
- Multi-user support

## Risk Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Claude Code generates invalid JSON | High | Validation layer, schema checking |
| n8n API changes | Medium | Version pinning, update monitoring |
| Complex workflows fail | Medium | Start simple, gradually add complexity |
| User credentials security | High | Encryption, secure storage, clear docs |
| AI misunderstands user intent | Medium | Clarifying questions, preview step |

## Next Steps

1. Set up Next.js project structure
2. Integrate Claude Code CLI
3. Build first test workflow (webhook → Slack)
4. Iterate based on learnings
