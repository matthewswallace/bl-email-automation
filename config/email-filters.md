# Email Filter Rules

**Purpose:** Define rules for automatically filtering, archiving, or deleting emails.

**Format:** Each rule is a markdown section with conditions and actions.

---

## Filter Rule Format

```markdown
## Rule Name

**Action:** archive | delete | draft | review
**Priority:** [1-10, higher = evaluated first]
**Description:** What this rule catches and why

**Conditions:**
- From: [sender email or pattern]
- Subject: [subject keywords or regex]
- Content: [body keywords or regex]
- Domain: [sender domain]

**Labels:** [Optional: Gmail labels to apply]
**Notes:** [Any additional context]
```

---

## Active Filter Rules

### Rule 1: Marketing Newsletters

**Action:** archive
**Priority:** 3
**Description:** Automatically archive marketing and promotional emails

**Conditions:**
- From: [e.g., noreply@, marketing@]
- Subject: [newsletter, promotion, unsubscribe footer detected]
- Content: [promotional language patterns]

**Labels:** marketing
**Notes:** Check monthly for important announcements mixed into marketing

---

### Rule 2: Social Media Notifications

**Action:** delete
**Priority:** 2
**Description:** Delete social media platform notifications (can check directly in apps)

**Conditions:**
- From: [notifications@twitter.com, noreply@linkedin.com, etc.]
- Subject: [You have new notifications, New message, etc.]

**Labels:** social-notifications
**Notes:** Prefer in-app notifications; emails are noise

---

### Rule 3: Automated Reports & Logs

**Action:** archive
**Priority:** 4
**Description:** Archive automated system reports and log digests

**Conditions:**
- From: [monitoring@, alerts@, logs@, noreply@your-company.com]
- Subject: [daily report, weekly digest, monitoring alert]

**Labels:** automated-reports
**Notes:** Keep for audit purposes; archive for search later

---

### Rule 4: [Your Custom Rule]

**Action:** [archive | delete | draft | review]
**Priority:** [1-10]
**Description:** [What this rule catches]

**Conditions:**
- From: [sender pattern]
- Subject: [keywords]
- Content: [patterns]

**Labels:** [optional]
**Notes:** [context]

---

## Rule Development Guidelines

### Creating New Rules

1. **Identify the pattern:** What type of email do you want to filter?
2. **Choose the action:**
   - **archive:** Keep for reference but remove from inbox
   - **delete:** Remove immediately (spam, obvious clutter)
   - **draft:** Create AI draft response
   - **review:** Keep in inbox for manual review

3. **Set priority:** Higher numbers evaluated first (prevent conflicts)
4. **Test before committing:** Let the rule run for a few days before finalizing
5. **Document the reason:** Explain why you want to filter this pattern

### Best Practices

- **Start broad, then narrow:** Begin with safe patterns (e.g., specific sender) before using content patterns
- **Avoid overfitting:** Don't create rules so specific they only match one email
- **Review false positives:** Check archived emails weekly to catch mistakes
- **Version your changes:** Commit updates to git with explanations
- **Monitor feedback:** Use Gmail labels to train the system

---

## Suggested Feedback Labels

These labels help the system learn:

- **useful:** "This email was important and helpful; don't filter similar ones"
- **not-useful:** "This email should have been filtered out; refine the rules"
- **wrong-action:** "This was archived but should have been deleted (or vice versa)"

Apply these labels to the original emails, and the system will suggest rule refinements.

---

## Archive vs. Delete Decision Matrix

| Email Type | Likely Action | Notes |
|------------|---------------|-------|
| Newsletters | Archive | Might need to reference; searchable |
| Social notifications | Delete | Accessible in app; redundant |
| Promotional ads | Delete | Not needed; clear space |
| Internal reports | Archive | Compliance/audit trail needed |
| Recurring auto-emails | Archive | Useful for troubleshooting |
| Spam/phishing | Delete | Never needed |
| Meeting confirmations | Depends | Draft response if needed; otherwise archive |

---

## Advanced Rule Conditions (Future)

When we expand filter capabilities:

- **AND logic:** `(From: X) AND (Subject: contains Y)`
- **OR logic:** `(From: X) OR (From: Y)`
- **NOT logic:** `(Subject: important) NOT (spam keywords)`
- **Regex patterns:** `/^newsletter.*\d{4}$/i`
- **Time-based:** `(received after 5pm) AND (from @domain.com)`
- **Size-based:** `(has attachment > 10MB)`

---

## Rule Audit Log

This section tracks when rules are added, modified, or removed.

| Date | Rule | Action | Reason |
|------|------|--------|--------|
| 2026-03-17 | Marketing Newsletters | Added | Too much noise in inbox |
| 2026-03-17 | Social Media Notifications | Added | App notifications sufficient |
| 2026-03-17 | Automated Reports | Added | Reference needed but not inbox priority |

---

## Questions & Testing

### How do I test a rule?

1. Create the rule above
2. Let it run for 24-48 hours
3. Check archived/deleted emails for false positives
4. Apply "useful" or "not-useful" labels
5. Refine and commit once confident

### What if a rule is too aggressive?

1. Adjust conditions to be more specific
2. Increase priority of conflicting rules
3. Add an exception (NOT logic, when available)
4. Manually recover emails and check labels

### How often should I review rules?

- Weekly: Check archived emails for false positives
- Monthly: Review what you're archiving and adjust if needed
- Quarterly: Full audit of rule effectiveness

---

## Next Steps

1. Fill in the template rules above with your email patterns
2. Commit this file to git
3. Test rules in n8n workflows
4. Refine based on feedback labels
5. Update this document as you discover new patterns
