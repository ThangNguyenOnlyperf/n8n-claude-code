# MVP Scope Definition

## Philosophy

**Build the smallest thing that validates the core hypothesis:**
> Can AI (Claude Code) reliably generate working n8n workflows from natural language descriptions?

## MVP Timeline: 3 Weeks

### Week 1: Foundation
- [ ] Next.js app with chat UI
- [ ] Claude Code CLI integration
- [ ] Simple 2-node workflow generation
- [ ] Manual testing only

### Week 2: Core Features
- [ ] Conversation flow with clarifying questions
- [ ] n8n API deployment
- [ ] Basic error handling
- [ ] 3-5 integrations working

### Week 3: Polish & Validation
- [ ] Workflow preview screen
- [ ] Real-world testing (dogfooding)
- [ ] Bug fixes
- [ ] Documentation

---

## Feature Scope

### ✅ In Scope (MUST HAVE)

#### 1. Single Workflow Creation
- User describes ONE workflow per session
- AI asks clarifying questions
- Generate workflow JSON
- Deploy to n8n
- Show success/error status

**Why**: Focus on getting one workflow right

#### 2. Limited Integrations (3-5 nodes)

**Tier 1** (Must have):
1. **Webhook Trigger** - Easiest to test, no credentials needed
2. **HTTP Request** - Versatile, works with any API
3. **Slack** - Popular, easy to validate

**Tier 2** (Nice to have for MVP):
4. **Google Sheets** - Common data destination
5. **Email** (Send) - Basic notifications

**Out of MVP**: Airtable, Notion, Stripe, etc.

**Why**: Limits scope while covering common use cases

#### 3. Basic n8n Connection
- User provides:
  - n8n instance URL
  - API key
- App stores securely (encrypted env var or DB)
- Test connection on setup
- One user (single-tenant MVP)

**Why**: Simplest auth flow possible

#### 4. Workflow Preview
- Text summary: "Your workflow will..."
- Node list with parameters
- Deploy button
- Cancel/edit option

**Why**: User confidence before deployment

#### 5. Essential Error Handling
- n8n connection errors
- Invalid workflow JSON
- Deployment failures
- Clear error messages

**Why**: Basic UX requirement

#### 6. Conversation Interface
- Chat UI with message history
- Streaming AI responses
- User input field
- Basic styling (doesn't need to be fancy)

**Why**: Core interaction model

---

### ❌ Out of Scope (NOT NOW)

#### 1. Workflow Editing
- ❌ Edit existing workflows
- ❌ Update deployed workflows
- ❌ Delete workflows from UI
- ❌ Workflow versioning

**Why**: Use n8n UI for editing (for now)

**Post-MVP**: Add editing in Phase 2

#### 2. Multi-User Support
- ❌ User authentication
- ❌ User accounts
- ❌ Multiple n8n instances per app
- ❌ Sharing workflows

**Why**: Single user (founder) for MVP validation

**Post-MVP**: Add auth with NextAuth.js

#### 3. Complex Features
- ❌ Workflow templates/library
- ❌ Workflow analytics/monitoring
- ❌ Execution history
- ❌ Scheduling/cron
- ❌ Conditional logic (IF nodes)
- ❌ Loops/iterations
- ❌ Sub-workflows
- ❌ Error workflows

**Why**: Too complex for MVP, use n8n for advanced features

**Post-MVP**: Gradually add based on demand

#### 4. Credential Management
- ❌ OAuth flows in app
- ❌ Storing service credentials
- ❌ Credential validation
- ❌ Credential sharing

**Why**: Users set up credentials in n8n directly

**Post-MVP**: Maybe never - n8n handles this well

#### 5. Advanced UI
- ❌ Visual workflow editor
- ❌ Drag-and-drop nodes
- ❌ Real-time collaboration
- ❌ Dark mode (unless trivial)
- ❌ Workflow visualization graphs
- ❌ Custom themes

**Why**: Not essential for validation

**Post-MVP**: Add based on user feedback

#### 6. Testing & Debugging
- ❌ Test workflow execution in UI
- ❌ Debug mode
- ❌ Execution logs in app
- ❌ Step-by-step execution
- ❌ Data inspection

**Why**: Use n8n's built-in tools

**Post-MVP**: Consider light integration

#### 7. Advanced Integrations
- ❌ Custom node support
- ❌ Community nodes
- ❌ Node version selection
- ❌ Advanced parameters

**Why**: Start with n8n core nodes only

---

## User Journey Scope

### ✅ Supported Flow

```
1. User describes workflow in plain English
   ↓
2. AI asks 2-5 clarifying questions
   ↓
3. User answers questions
   ↓
4. AI generates workflow JSON
   ↓
5. User previews workflow
   ↓
6. User clicks "Deploy"
   ↓
7. Workflow deployed to n8n
   ↓
8. Success screen with webhook URL (if applicable)
```

### ❌ Not Supported

- Multiple workflow creation in one session
- Editing after deployment
- Importing existing workflows
- Comparing workflow versions
- Rolling back deployments

---

## Technical Scope

### ✅ Included

**Frontend:**
- Next.js 14 (App Router)
- Basic Tailwind CSS styling
- Vercel AI SDK for chat
- React Server Components

**Backend:**
- Next.js API routes
- Claude Code CLI via child process
- n8n API client
- Environment variable storage (encrypted)

**Deployment:**
- Vercel (frontend + serverless functions)
- No separate backend needed

**AI:**
- Claude Code CLI OR Anthropic API
- n8n documentation as context
- Workflow templates

### ❌ Not Included

**Infrastructure:**
- Dedicated backend server
- Database (maybe post-MVP)
- Redis/caching layer
- Message queue
- CDN for assets

**Advanced Features:**
- WebSockets (unless needed for streaming)
- Background jobs
- Scheduled tasks
- Monitoring/alerting
- Analytics platform

---

## Validation Criteria

### How We Know MVP is Successful

**Quantitative:**
1. ✅ Generate 3+ different workflow types successfully
2. ✅ 80%+ success rate (workflows deploy without errors)
3. ✅ < 5 minutes from description to deployed workflow
4. ✅ AI asks ≤ 5 clarifying questions on average

**Qualitative:**
1. ✅ Faster than creating manually in n8n (for simple workflows)
2. ✅ User understands generated workflow
3. ✅ Errors are clear and actionable
4. ✅ User would use it again

**Learnings:**
1. ✅ Which integrations are most requested?
2. ✅ Where does AI struggle? (edge cases)
3. ✅ What questions do users need help with?
4. ✅ What workflows are too complex for MVP?

---

## Test Workflows for MVP

### Workflow 1: Webhook → Slack (Simplest)
```
Description: "Send me a Slack message when someone hits my webhook"

Nodes:
- Webhook Trigger
- Slack: Send Message

Success Criteria:
- Generates valid JSON
- Deploys successfully
- Webhook URL returned
- Test execution works
```

### Workflow 2: Webhook → Google Sheets (Data Collection)
```
Description: "When someone submits my form, add their info to Google Sheets"

Nodes:
- Webhook Trigger
- Google Sheets: Append Row

Success Criteria:
- Correctly maps form fields to columns
- Creates new row on webhook
- Handles missing fields gracefully
```

### Workflow 3: Webhook → Multiple Actions (Multi-step)
```
Description: "When I get a new contact, add to Google Sheets and notify Slack"

Nodes:
- Webhook Trigger
- Google Sheets: Append Row
- Slack: Send Message

Success Criteria:
- Correct node connections
- Both actions execute
- Data flows between nodes
```

### Workflow 4: HTTP Request (API Integration)
```
Description: "Fetch data from API every time webhook is triggered"

Nodes:
- Webhook Trigger
- HTTP Request
- Slack: Send Message (with API data)

Success Criteria:
- Correct HTTP configuration
- Data extraction from response
- Data passed to next node
```

### Workflow 5: Email Notification
```
Description: "Send me an email when webhook receives data"

Nodes:
- Webhook Trigger
- Send Email

Success Criteria:
- Email configuration correct
- Subject and body populated
- Email sends successfully
```

---

## Decision Log

### Key Decisions

| Decision | Options Considered | Choice | Rationale |
|----------|-------------------|--------|-----------|
| AI Provider | OpenAI, Anthropic, open-source | Claude Code CLI | Best at structured output, n8n knowledge |
| Framework | Next.js, Remix, SvelteKit | Next.js 14 | Best ecosystem, Vercel integration |
| Auth | NextAuth, Clerk, Custom | None (MVP) | Single user, add later |
| Database | Postgres, MongoDB, None | None (MVP) | Env vars sufficient for 1 user |
| Styling | Tailwind, CSS Modules, styled-components | Tailwind | Fast development |
| Deployment | Vercel, Netlify, Railway | Vercel | Easy, good Next.js support |
| n8n Integration | API, n8n-mcp, Direct DB | API + n8n-mcp | Official, stable, documented |

### Constraints Accepted

1. **Single User**: No auth = can't scale initially, but validates concept
2. **Limited Integrations**: May frustrate some users, but keeps scope small
3. **No Editing**: Users must recreate workflows, but n8n UI exists
4. **No Visual Editor**: Less intuitive, but text preview is simpler to build

---

## Post-MVP Roadmap

### Phase 2 (After Validation)
- Multi-user support (NextAuth.js)
- Database (PostgreSQL)
- More integrations (5 → 15)
- Basic workflow editing

### Phase 3 (Growth)
- Workflow templates
- Visual preview
- Advanced node parameters
- Conditional logic support

### Phase 4 (Scale)
- Analytics
- Team features
- API access
- Workflow library/sharing

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Claude can't generate valid JSON | Medium | High | Validation layer, templates |
| n8n API changes | Low | Medium | Version pinning, tests |
| Complex workflows fail | High | Medium | Start simple, document limits |
| User credentials security | Medium | High | Encryption, clear security docs |
| AI hallucinations | Medium | Medium | Preview step, user validation |
| Cost of AI API calls | Low | Low | Monitor usage, optimize prompts |

---

## Success Metrics

### MVP Launch Criteria

- [ ] 5 test workflows deploy successfully
- [ ] 0 critical bugs in happy path
- [ ] < 3 seconds first AI response
- [ ] < 10 seconds workflow generation
- [ ] Documentation complete
- [ ] Founder can use without referring to docs

### Post-Launch (Week 1)

- [ ] Create 10+ real workflows
- [ ] Identify top 3 user pain points
- [ ] Measure avg time to deploy
- [ ] Collect feedback on UX

---

## What "Done" Looks Like

**MVP is complete when:**

1. ✅ User can describe a simple workflow
2. ✅ AI generates valid n8n JSON
3. ✅ Workflow deploys to n8n successfully
4. ✅ User sees clear success/error messages
5. ✅ Works for 3+ integration types
6. ✅ Founder uses it for real work
7. ✅ Code is documented and deployable
8. ✅ No critical bugs in core flow

**Not required:**
- Perfect UI
- Every edge case handled
- 100% uptime
- Production-grade monitoring
- Extensive documentation

---

## Questions to Answer Before Building

- [x] What's the minimum viable workflow?
- [x] Which integrations are essential?
- [x] How will we handle credentials?
- [x] What does the preview screen show?
- [x] How do we validate AI output?
- [ ] What's the fallback if Claude fails?
- [ ] How do we handle n8n API rate limits?
- [ ] What's the pricing model (if any)?

---

## Next Actions

1. [ ] Create Next.js project
2. [ ] Set up Claude Code CLI integration
3. [ ] Build basic chat UI
4. [ ] Test generating first workflow (Webhook → Slack)
5. [ ] Implement n8n API client
6. [ ] Deploy test workflow
7. [ ] Iterate based on learnings
