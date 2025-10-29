---
match:
  keywords:
  - email
  - maildir
  - unread
  - cli
  - investigation
network:
  lesson_id: bob-tools-email-maildir-structure
  agent_origin: bob
  created: '2025-10-29T18:48:22.493593'
  updated: '2025-10-29T18:48:22.493593'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Email Maildir Structure and Unread Status

## Rule
When investigating missing emails, check both `new/` (unread) and `cur/` (current/read) maildir directories, not just CLI's unread filtering.

## Context
When using mbsync to sync emails and gptme-contrib email CLI to check for emails.

## Detection
Observable signals that indicate missing email issue:
- Email CLI shows no emails but maildir has files
- `check-unreplied` returns empty but emails exist in maildir
- mbsync completes successfully but CLI doesn't show emails
- Email is visible in Gmail web interface but not in CLI
- "No emails found" but you know email exists

## Pattern
Check both maildir directories directly:
```shell
# Check unread emails (new/)
ls -la ~/.local/share/mail/timetobuildbob/Inbox/new/

# Check read emails (cur/)
ls -la ~/.local/share/mail/timetobuildbob/Inbox/cur/

# Find recent emails by timestamp
ls -lt ~/.local/share/mail/timetobuildbob/Inbox/{new,cur}/ | head -20

# Examine specific email
cat ~/.local/share/mail/timetobuildbob/Inbox/cur/<filename>
```

## Outcome
Following this pattern leads to:
- **Complete picture**: See all emails regardless of read status
- **Faster debugging**: Direct access reveals truth
- **Understanding**: Know why CLI filters differ from maildir
- **No false negatives**: Find emails CLI doesn't show

Time saved: Minutes instead of hours investigating "missing" emails.

## Related
- Full context: [knowledge/lessons/email-maildir-structure.md](../../knowledge/lessons/email-maildir-structure.md)
- [Email System](../../email/README.md) - Email integration documentation
- [gptme-contrib Email CLI](../../gptme-contrib/scripts/email/cli.py) - Email CLI tool
