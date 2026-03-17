# bl-email-automation: Technical Architecture

**Status:** In Development
**Last Updated:** 2026-03-17

---

## 1. System Architecture

### Components Overview

```
n8n Container (localhost:32771)
├── Email Ingestion Workflow
├── Response Drafting Workflow
└── Learning & Feedback Workflow
       ↓
Gmail API ←→ OAuth2 Credentials
       ↓
Claude API ← voice.md, email-filters.md
       ↓
Git Repository (config versioning)
```

### Data Flow

1. **n8n polls Gmail API** for new emails
2. **Filter engine evaluates** each email against rules
3. **Matching emails are actioned** (archive/delete)
4. **Non-matching emails route to drafting** (if needed)
5. **Claude API drafts response** using voice context
6. **Draft created in Gmail Drafts** folder
7. **Learning loop monitors feedback** (Gmail labels)

---

## 2. n8n Workflow Details

### Workflow 1: Email Ingestion & Filtering

**Name:** `Email Ingestion & Filtering`
**Trigger:** Schedule (every 5 minutes)
**Nodes:**

1. **Schedule Trigger**
   - Interval: 5 minutes
   - Timezone: CTO's timezone

2. **Gmail API: Get Messages**
   - Query: `is:unread newer_than:30m`
   - Fields: id, threadId, headers, snippet, payload
   - Limit: 100 per run

3. **Load Filter Rules**
   - Read `config/email-filters.md` from git
   - Parse markdown into structured rules
   - Sort by priority

4. **Evaluate Rules** (Loop)
   - For each email:
     - Extract: sender, subject, content
     - Match against rules
     - Determine action: archive, delete, draft, review

5. **Gmail API: Modify Messages**
   - Apply labels based on matched rules
   - Move to appropriate folder (Archive, Trash, Draft, Inbox)
   - Mark as read

6. **Store for Drafting**
   - Create JSON of "needs_draft" emails
   - Pass to Response Drafting Workflow

---

### Workflow 2: Response Drafting

**Name:** `AI Response Drafting`
**Trigger:** Completion of Email Ingestion Workflow (or scheduled)
**Nodes:**

1. **Get Draft-Required Emails**
   - From previous workflow output
   - Filter: emails marked for drafting

2. **Load Voice Guidelines**
   - Read `config/voice.md` from git
   - Extract tone, style, examples

3. **For Each Email: Generate Draft** (Loop)
   - Input to Claude API:
     - Original email (sender, subject, body)
     - voice.md guidelines
     - Email type (informational, action-required, etc.)
   - Output: Draft response text

4. **Create Gmail Draft**
   - Call Gmail API: `users/me/drafts`
   - Subject: `[AI_DRAFT] Re: Original Subject`
   - Body: Draft response + quote of original
   - Labels: ai-draft-pending

5. **Move Original to Review Folder**
   - Label original email: review-draft-created
   - Move to "Review" label (if using labels as folders)

---

### Workflow 3: Learning & Feedback

**Name:** `Learning & Feedback Loop`
**Trigger:** Schedule (every 6 hours)
**Nodes:**

1. **Poll for Labeled Emails**
   - Query: `label:useful OR label:not-useful OR label:wrong-action`
   - Get emails labeled since last run

2. **Extract Patterns**
   - Analyze labeled emails
   - Identify common senders, subjects, keywords
   - Group into patterns

3. **Suggest New Rules**
   - Generate markdown rules for patterns
   - Write to `/tmp/suggested_rules.md`
   - Notify CTO via log/dashboard

4. **Store Feedback**
   - Log feedback in `logs/feedback.jsonl`
   - Track rule accuracy over time

---

## 3. Gmail Integration

### OAuth2 Setup

1. **Credentials:**
   - Stored in n8n credentials manager (encrypted)
   - Scopes: `https://www.googleapis.com/auth/gmail.modify`

2. **Rate Limits:**
   - 250 messages/second quota
   - Implement backoff for 429 responses
   - Monitor quota via n8n

### API Calls

**Get Messages:**
```
GET /gmail/v1/users/me/messages?q={query}&maxResults={limit}
```

**Modify Messages:**
```
POST /gmail/v1/users/me/messages/{messageId}/modify
{
  "addLabelIds": ["labelId"],
  "removeLabelIds": ["labelId"]
}
```

**Create Draft:**
```
POST /gmail/v1/users/me/drafts
{
  "message": {
    "raw": "base64-encoded-email"
  }
}
```

---

## 4. Claude API Integration

### Prompt Structure

```markdown
You are an email assistant drafting responses in the following voice:

## Voice Guidelines
[Content from voice.md]

## Original Email
From: {sender}
Subject: {subject}
Body:
{body}

## Task
Draft a {email_type} response email.

## Output
Provide only the draft response text (no explanations).
```

### API Call

**Model:** claude-3-5-sonnet-20241022 (or latest)
**Temperature:** 0.7
**Max Tokens:** 500

---

## 5. Configuration Management

### Git-Based Configuration

**Location:** `/root/banyan-labs-automations/projects/bl-email-automation/config/`

**Files:**
- `voice.md` — Voice guidelines (not code)
- `email-filters.md` — Filter rules (markdown)

**Workflow:**
1. CTO edits config files
2. Commits to git
3. n8n pulls latest from git on each run
4. No code deployment needed

### File Parsing

- **voice.md:** Parse markdown sections → JSON object
- **email-filters.md:** Parse markdown rules → structured array

---

## 6. Error Handling & Logging

### Logging

**Location:** `/root/banyan-labs-automations/projects/bl-email-automation/logs/`

**Files:**
- `workflow_runs.log` — Each workflow execution
- `errors.log` — Failures and exceptions
- `feedback.jsonl` — Labeled email feedback

### Error Scenarios

| Scenario | Handling |
|----------|----------|
| Gmail API timeout | Exponential backoff; retry next run |
| Rate limit hit | Pause; resume next window |
| Invalid OAuth token | Notify; require re-auth |
| Claude API error | Log; skip draft; mark for manual review |
| Malformed config | Log error; fall back to previous version |

---

## 7. Deployment & Infrastructure

### Containers

- **n8n:** Running on `localhost:32771` (via docker-compose)
- **Gmail & Claude:** Cloud APIs (external)

### Environment Variables

```bash
GMAIL_CREDENTIALS=<oauth-json>
CLAUDE_API_KEY=<sk-ant-...>
GIT_REPO_PATH=/root/banyan-labs-automations/projects/bl-email-automation
```

### n8n Configuration

- **Execution Mode:** Background
- **Timezone:** [CTO's timezone]
- **Workflows:** Version controlled via n8n export (JSON)

---

## 8. Future Enhancements

### Short-term

- [ ] Dashboard UI for rule management
- [ ] Real-time suggestions from feedback
- [ ] Email analytics dashboard

### Medium-term

- [ ] Multi-user support
- [ ] Advanced NLP for intent detection
- [ ] Integration with other tools (Slack, CRM)
- [ ] Local CLI for rule testing

### Long-term

- [ ] Machine learning model for filtering
- [ ] Automated rule generation
- [ ] Integration with calendar for context

---

## 9. Security Considerations

1. **Credentials:** Store in n8n secrets, not in git
2. **API Keys:** Rotate regularly
3. **Email Content:** Don't log full email bodies (PII)
4. **Access Control:** Restrict n8n access to CTO only
5. **Git Permissions:** Only CTO can update config

---

## 10. Testing Strategy

### Unit Testing

- [ ] Config file parser (voice.md, email-filters.md)
- [ ] Rule evaluation logic
- [ ] Draft generation prompts

### Integration Testing

- [ ] Gmail API connectivity
- [ ] Claude API calls
- [ ] End-to-end workflow execution

### User Acceptance Testing

- [ ] Filter accuracy (false positives/negatives)
- [ ] Draft quality (edits required)
- [ ] Learning effectiveness (rule suggestions)

---

## 11. Monitoring & Metrics

### Key Metrics

- **Emails Processed:** Per hour/day
- **Filter Accuracy:** % of correct actions
- **Draft Quality:** % accepted without major edits
- **Learning Velocity:** New rules/week
- **System Health:** Workflow success rate

### Alerts

- Workflow failures
- API quota near limit
- Unusual pattern activity
- Config file syntax errors

---

## Questions & Decisions

**Q:** Should we use Webhook or Schedule trigger?
**A:** Start with Schedule (5 min); can switch to Webhook if Gmail pushes available

**Q:** How to handle partial failures (some emails fail)?
**A:** Log individually; continue processing others; retry failed in next run

**Q:** Where to store secrets (API keys)?
**A:** n8n credentials manager (encrypted); never in git

---

## References

- [n8n Documentation](https://docs.n8n.io/)
- [Gmail API Reference](https://developers.google.com/gmail/api/reference/rest)
- [Claude API Documentation](https://docs.anthropic.com/)
- [OAuth 2.0 for Google APIs](https://developers.google.com/identity/protocols/oauth2)
