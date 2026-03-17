# bl-email-automation: Product Requirements Document

**Project:** Email Automation & Response Drafting
**Owner:** Banyan Labs CTO
**Status:** In Development
**Last Updated:** 2026-03-17

---

## 1. Overview

An automation system that helps the CTO manage a crowded inbox by:
1. **Filtering** unwanted emails based on configurable rules
2. **Drafting** responses in the CTO's voice using AI
3. **Learning** email preferences through Gmail labels
4. **Streamlining** the review process with minimal friction

### Goals

- Reduce inbox clutter by removing or archiving non-actionable emails
- Accelerate email composition with AI-drafted responses
- Continuously improve filtering accuracy through feedback
- Clear the main inbox for focused work (move to review folder)

---

## 2. User Stories

### 2.1 Email Filtering

**Story:** As the CTO, I want unwanted emails automatically archived or deleted
**Acceptance Criteria:**
- System evaluates all incoming emails against configurable rules
- Rules defined in `config/email-filters.md` in markdown format
- Rules can include: sender, subject keywords, domain, content patterns
- Matching emails are moved to Archive or Deleted folder based on rule type
- Rules are versioned and updated by the CTO without code changes

### 2.2 AI-Drafted Responses

**Story:** As the CTO, I want AI to draft responses in my voice
**Acceptance Criteria:**
- System identifies emails requiring responses (based on filter rules)
- AI uses `config/voice.md` to understand writing style, tone, email types
- Drafts are created in Gmail Drafts folder with unique subject prefix
- CTO reviews and edits drafts before sending
- Multiple email types supported (informational, action-required, etc.)

### 2.3 Learning from Feedback

**Story:** As the CTO, I want the system to learn what emails I care about
**Acceptance Criteria:**
- System tracks Gmail labels applied to emails (useful/not useful feedback)
- Rules are refined based on patterns in labeled emails
- Learning is continuous—system suggests new filter rules
- CTO can mark emails with labels to train the system
- Feedback loop integrates with filter rule suggestions

### 2.4 Inbox Cleanup

**Story:** As the CTO, I want my main inbox cleared of reviewed emails
**Acceptance Criteria:**
- Processed emails moved out of main inbox
- Archive for emails that might be needed later
- Delete for obvious spam/clutter
- Draft responses created in Drafts folder
- Main inbox contains only unprocessed or review-needed items

---

## 3. Technical Architecture

### 3.1 System Components

```
┌─────────────────┐
│  Gmail API      │  Email source & sink
└────────┬────────┘
         │
    ┌────▼─────────────────────────────────┐
    │         n8n Orchestration            │
    │  ┌──────────────────────────────┐   │
    │  │ Email Ingestion Workflow     │   │
    │  │ - Poll for new emails        │   │
    │  │ - Apply filter rules         │   │
    │  │ - Route to processing        │   │
    │  └──────────────────────────────┘   │
    │                                      │
    │  ┌──────────────────────────────┐   │
    │  │ Response Drafting Workflow   │   │
    │  │ - Call Claude API            │   │
    │  │ - Use voice.md as context    │   │
    │  │ - Create draft in Drafts     │   │
    │  └──────────────────────────────┘   │
    │                                      │
    │  ┌──────────────────────────────┐   │
    │  │ Learning & Feedback Loop     │   │
    │  │ - Monitor Gmail labels       │   │
    │  │ - Suggest new rules          │   │
    │  │ - Update filter rules        │   │
    │  └──────────────────────────────┘   │
    └─────────────────────────────────────┘
         │                 │
         │                 │
    ┌────▼──────────┐ ┌────▼──────────────┐
    │ Configuration │ │  Claude API       │
    │ - voice.md    │ │  (for drafting)   │
    │ - filters.md  │ └───────────────────┘
    └───────────────┘
```

### 3.2 Data Flow

1. **Ingestion:** n8n polls Gmail API every X minutes
2. **Filtering:** Each email evaluated against rules in `email-filters.md`
3. **Classification:** Emails categorized as:
   - Archive (keep for reference, move to Archive folder)
   - Delete (trash/spam, move to Deleted folder)
   - Draft Required (needs AI-drafted response)
   - Review (manual review needed)
4. **Drafting:** Claude API drafts responses using voice guidelines
5. **Feedback:** CTO labels emails; system learns patterns

### 3.3 Configuration Files

**`config/voice.md`**
- Writing style guide (formal, casual, etc.)
- Email tone for different contexts
- Signature and closing preferences
- Examples of previous emails (optional)

**`config/email-filters.md`**
- Filter rules in markdown format
- Each rule: name, conditions, action (archive/delete)
- Versioned for change tracking
- Updated by CTO without code changes

---

## 4. n8n Workflows

### 4.1 Workflow: Email Ingestion & Filtering

**Trigger:** Schedule (every 5 minutes)
**Steps:**
1. Get new emails from Gmail (unread + last 4 hours)
2. Load filter rules from `config/email-filters.md`
3. For each email:
   - Evaluate against rules
   - Apply action (archive/delete) if match
   - Mark as read
4. Store unprocessed emails for drafting workflow

### 4.2 Workflow: Response Drafting

**Trigger:** Email ingestion workflow completion
**Steps:**
1. Get unprocessed emails
2. Load voice guidelines from `config/voice.md`
3. For each email:
   - Call Claude API with email + voice context
   - Generate draft response
   - Create draft in Gmail Drafts folder
   - Tag with `[AI_DRAFT]` prefix in subject
   - Move original email to Review folder

### 4.3 Workflow: Learning & Feedback

**Trigger:** Schedule (every 6 hours)
**Steps:**
1. Poll Gmail for labeled emails (useful/not-useful labels)
2. Extract patterns from labeled emails
3. Suggest new filter rules to CTO
4. (Future) Auto-update filters based on patterns

---

## 5. Integration Points

### 5.1 Gmail API

- **Authentication:** OAuth2 (via n8n)
- **Scopes:**
  - Read emails
  - Modify labels
  - Create drafts
  - Manage folders
- **Rate Limits:** Respect Gmail API quotas

### 5.2 Claude API

- **Purpose:** Draft email responses
- **Input:** Original email + voice.md context
- **Output:** Draft response text
- **Integration:** Via n8n HTTP node or custom webhook

### 5.3 Git/GitHub

- **Config Management:** voice.md and email-filters.md stored in repo
- **Versioning:** Track config changes over time
- **CI/CD:** (Future) Automated rule validation

---

## 6. User Workflow

### 6.1 Daily Workflow

1. CTO reviews main inbox (only processed items)
2. Reviews AI-drafted responses in Drafts folder
3. Edits and sends responses as needed
4. Labels emails as "useful" or "not-useful" for learning

### 6.2 Configuration Updates

1. CTO updates `config/email-filters.md` with new rules
2. Commits changes to git (or via web UI in future)
3. Next workflow run applies updated rules
4. Changes are versioned in git history

### 6.3 Learning Loop

1. System suggests new filter rules (based on labeled emails)
2. CTO reviews suggestions
3. Accepts/rejects suggested rules
4. Rules are added to `email-filters.md`

---

## 7. Success Metrics

- **Inbox Reduction:** % of emails archived/deleted automatically
- **Draft Quality:** CTO acceptance rate for AI-drafted responses
- **Time Saved:** Hours/week spent on email management
- **Learning Accuracy:** % of suggested rules that are accepted
- **False Positives:** % of incorrectly filtered emails

---

## 8. Future Enhancements

### Phase 2
- Web dashboard for CTO to manage filters
- Real-time rule suggestions
- Email analytics & insights
- Integration with calendar for context-aware drafting

### Phase 3
- Multi-user support (other Banyan Labs team members)
- Advanced NLP for intent detection
- Integration with other tools (Slack, CRM, etc.)

---

## 9. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|-----------|
| Over-aggressive filtering | Lost important emails | Start conservative; CTO reviews; feedback loop |
| Poor draft quality | Wasted time editing | Use examples in voice.md; iterative refinement |
| API rate limits | Workflow delays | Implement backoff & retry logic; monitor usage |
| Security (API keys) | Credential exposure | Use n8n secrets; no hardcoding; rotate keys |

---

## 10. Timeline & Deliverables

**Week 1:**
- [ ] PRD finalized & approved
- [ ] Configuration templates created
- [ ] n8n workflows designed

**Week 2:**
- [ ] Gmail OAuth integration
- [ ] Filter rules evaluated
- [ ] Claude API drafting tested

**Week 3:**
- [ ] Full integration & testing
- [ ] CTO voice guidelines finalized
- [ ] Learning loop implemented

**Week 4:**
- [ ] Production deployment
- [ ] Documentation
- [ ] Knowledge transfer

---

## Questions & Clarifications

**Q:** How often should n8n poll for new emails?
**A:** Every 5 minutes (user preference; adjustable)

**Q:** Should the system auto-delete or always archive first?
**A:** Archive by default; delete only for obvious spam (user configurable)

**Q:** Can rules be complex (AND/OR logic)?
**A:** Start with simple rules; extend to complex logic if needed

**Q:** What about emails requiring no response?
**A:** Archive/delete per rules; no draft created

**Q:** How long should drafts remain in Gmail Drafts?
**A:** Indefinite; CTO deletes manually or archival workflow cleans up old drafts
