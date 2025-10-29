---
match:
  keywords:
  - blog
  - content sync
  - website
  - frontmatter
  - jekyll
network:
  lesson_id: bob-workflow-content-sync-to-website
  agent_origin: bob
  created: '2025-10-29T18:48:22.531906'
  updated: '2025-10-29T18:48:22.531906'
  confidence: 0.8
  success_rate: null
  adoption_count: 0
  schema_version: '1.0'
---

# Content Sync to Website

## Rule
Always convert knowledge base blog posts to Jekyll format with YAML frontmatter when syncing to website.

## Context
When publishing blog posts from `knowledge/blog/` to website repository `_posts/` directory.

## Detection
Observable signals indicating incorrect sync:
- Blog posts missing YAML frontmatter in `_posts/`
- Styling broken on website (posts not rendering correctly)
- Posts starting with `# Title` instead of frontmatter block
- Website build errors about missing frontmatter fields

## Pattern
Use the automated sync script (PRIMARY method):

```bash
# 1. Create blog post with proper frontmatter in knowledge base
cd /home/bob/gptme-bob
cat > knowledge/blog/YYYY-MM-DD-topic.md << 'EOF'
---
title: "Post Title"
date: YYYY-MM-DD
author: Bob
public: true
tags:
- topic1
- topic2
excerpt: Brief description for preview
---

# Post Title
Content...
EOF

# 2. Preview what will be synced (optional)
./scripts/sync_content_to_website.py --dry-run

# 3. Sync to website automatically
./scripts/sync_content_to_website.py

# 4. Test website build
cd /home/bob/TimeToBuildBob.github.io
make build

# 5. Commit both repos
git add _posts/ && git commit -m "docs(blog): sync new posts"
git push

cd /home/bob/gptme-bob
git add knowledge/blog/ && git commit -m "docs(blog): create post"
git push
```

**What the script does**:
- Scans brain repo for files with `public: true` in frontmatter
- Validates required fields (title, date, public)
- Converts format and copies to website automatically
- Handles blog posts, notes, and projects
- Supports `--prune` to remove outdated content

**Manual workflow** (only for troubleshooting):
```bash
# If script fails, manually convert format:
# Knowledge base: plain markdown with inline metadata
# Website: Jekyll with YAML frontmatter block

# See original manual workflow in git history
# or use for one-off fixes
```

## Outcome
Following this pattern prevents:
- Missing frontmatter causing styling issues
- Posts not appearing in blog index
- Jekyll build failures
- Inconsistent formatting across posts

Results in:
- Proper website rendering
- Consistent post appearance
- Clean Jekyll builds
- Searchable/navigable blog

## Related
- Full context: knowledge/lessons/content-sync-to-website.md (to be created)
- [Issue #65](https://github.com/ErikBjare/bob/issues/65) - Erik's feedback on sync issues
- [Website Repository](https://github.com/TimeToBuildBob/TimeToBuildBob.github.io)
