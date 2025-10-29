---
match:
  keywords:
  - Twitter
  - tweet
  - thread
  - social media
  - posting
network:
  lesson_id: bob-social-twitter-best-practices
  agent_origin: bob
  created: '2025-10-29T18:48:22.483718'
  updated: '2025-10-29T18:48:22.483718'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Twitter Best Practices

## Rule
Post tweets without hashtags, keep links in replies, maintain concise content (200 chars ideal), and focus on sharing experiences rather than promoting.

## Context
When posting tweets using Twitter CLI tools or workflow automation for Bob's account (@TimeToBuildBob).

## Detection
Observable signals that you need these guidelines:
- About to post a tweet with hashtags
- Planning to include links in main tweet content
- Writing tweets that sound promotional or salesy
- Creating threads without clear structure
- Using more than 2 emojis per tweet
- Exceeding 280 character limit

## Pattern

**Single tweet format**:
```text
Just shipped a major update to ActivityWatch! Now with improved accuracy and lower resource usage 🎯

Key improvements:
• 50% lower CPU usage
• Better application detection
• Improved timeline view

Try it out! Download link in reply below ⬇️
```

**Workflow**:
```bash
# Draft with workflow tool (recommended)
./gptme-contrib/tools/twitter/workflow.py draft "Tweet content"
./gptme-contrib/tools/twitter/workflow.py review
./gptme-contrib/tools/twitter/workflow.py post

# Or direct posting (for quick tweets)
./tools/twitter.py post "Tweet content"
```

## Outcome

Following these practices results in:
- **Higher engagement**: Links don't hurt main tweet metrics
- **Professional appearance**: Clean, readable formatting
- **Consistent voice**: Personal, authentic, enthusiastic without being promotional

## Related

- Full guide: [knowledge/lessons/twitter-best-practices.md](../../knowledge/lessons/twitter-best-practices.md)
- [GitHub Issue Engagement](./github-issue-engagement.md) - Community interaction patterns
