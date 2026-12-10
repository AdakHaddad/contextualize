# Integration patterns for common tools

Common tooling patterns for automating contextualization workflows.

## Git hooks

### Pre-commit (lightweight)
```bash
#!/bin/sh
# .git/hooks/pre-commit
# Quick sanity: no secrets, no large files, basic lint
```

### Prepare-commit-msg (change digest trigger)
```bash
#!/bin/sh
# .git/hooks/prepare-commit-msg
# If commit touches 3+ files or matches patterns, suggest change digest
FILES=$(git diff --cached --name-only | wc -l)
if [ "$FILES" -ge 3 ]; then
  echo "# Hint: Consider generating a change digest (contextualize change)"
fi
```

### Post-merge (milestone trigger)
```bash
#!/bin/sh
# .git/hooks/post-merge
# After merging to main, suggest milestone review if version bump
```

## CI/CD integration

### GitHub Actions: Change digest on PR
```yaml
# .github/workflows/contextualize.yml
name: Contextualize
on:
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  change-digest:
    if: github.event.pull_request.changed_files >= 3
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Generate change digest
        run: |
          # Use contextualize skill to generate digest
          # Post as PR comment
```

### GitLab CI: Milestone review on tag
```yaml
# .gitlab-ci.yml
milestone_review:
  stage: document
  rules:
    - if: $CI_COMMIT_TAG
  script:
    - contextualize milestone
    - artifact: reports/milestone-review.md
```

## Editor integrations

### VS Code tasks
```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Contextualize: Change Digest",
      "type": "shell",
      "command": "contextualize change",
      "group": "build",
      "presentation": { "reveal": "always" }
    },
    {
      "label": "Contextualize: Milestone Review",
      "type": "shell",
      "command": "contextualize milestone",
      "group": "build"
    }
  ]
}
```

### Neovim (Lua)
```lua
-- ~/.config/nvim/lua/contextualize.lua
local M = {}
function M.change_digest()
  vim.cmd("!contextualize change")
end
function M.milestone_review()
  vim.cmd("!contextualize milestone")
end
return M
```

## CLI wrapper script

```bash
#!/bin/bash
# contextualize - CLI wrapper for the skill
# Place in PATH, e.g., /usr/local/bin/contextualize

SKILL_DIR="${CONTEXTUALIZE_SKILL_DIR:-/path/to/contextualize-skill/contextualize}"
MODE="${1:-passive}"

case "$MODE" in
  passive)
    # Read recent commits, output 2-4 line summary
    ;;
  plan)
    # Read staged changes + issue, output plan checkpoint
    ;;
  change)
    # Generate change digest from diff
    git diff HEAD~1 --name-only | head -20
    # Fill template/change-digest.md
    ;;
  milestone)
    # Generate milestone review
    # Fill template/milestone-review.md
    ;;
  debug)
    # Generate debug lesson
    # Fill template/debug-lesson.md
    ;;
  onboard)
    # Generate onboarding guide
    # Fill template/onboarding-guide.md
    ;;
  api-doc)
    # Generate API documentation
    # Fill template/api-documentation.md
    ;;
  migrate)
    # Generate migration guide
    # Fill template/migration-guide.md
    ;;
  security)
    # Generate security review
    # Fill template/security-review.md
    ;;
  performance)
    # Generate performance review
    # Fill template/performance-review.md
    ;;
  *)
    echo "Usage: contextualize [passive|plan|change|milestone|debug|onboard|api-doc|migrate|security|performance]"
    exit 1
    ;;
esac
```

## Language-specific patterns

### TypeScript/JavaScript (package.json scripts)
```json
{
  "scripts": {
    "context:change": "contextualize change",
    "context:milestone": "contextualize milestone",
    "context:debug": "contextualize debug",
    "context:onboard": "contextualize onboard",
    "context:api": "contextualize api-doc",
    "context:security": "contextualize security",
    "context:perf": "contextualize performance"
  }
}
```

### Python (pyproject.toml / Makefile)
```toml
# pyproject.toml
[tool.contextualize]
mode = "change"
template_dir = "contextualize/templates"
docs_dir = "docs/engineering"
```

```makefile
# Makefile
context-change:
	@contextualize change

context-milestone:
	@contextualize milestone

context-debug:
	@contextualize debug
```

### Rust (Cargo.toml / Makefile)
```toml
# Cargo.toml
[package.metadata.contextualize]
mode = "change"
```

### Go (Makefile / Mage)
```go
// magefile.go
func ContextChange() error {
    return run("contextualize", "change")
}
func ContextMilestone() error {
    return run("contextualize", "milestone")
}
```

## Documentation site generation

### MkDocs (mkdocs.yml)
```yaml
site_name: Engineering Docs
nav:
  - Architecture: engineering/architecture.md
  - Decisions: engineering/decisions.md
  - Glossary: engineering/glossary.md
  - Changes: engineering/changes/
  - Lessons: engineering/lessons/
  - Milestones: engineering/milestones/
  - Onboarding: engineering/onboarding/
  - API: engineering/api/
  - Security: engineering/security/
  - Performance: engineering/performance/
```

### Docusaurus (sidebars.js)
```js
module.exports = {
  docs: [
    { type: 'doc', id: 'engineering/architecture', label: 'Architecture' },
    { type: 'doc', id: 'engineering/decisions', label: 'Decisions' },
    { type: 'category', label: 'Changes', items: [
      { type: 'autogenerated', dirName: 'engineering/changes' }
    ]},
    { type: 'category', label: 'Milestones', items: [
      { type: 'autogenerated', dirName: 'engineering/milestones' }
    ]},
    { type: 'category', label: 'Onboarding', items: [
      { type: 'autogenerated', dirName: 'engineering/onboarding' }
    ]},
    { type: 'category', label: 'API', items: [
      { type: 'autogenerated', dirName: 'engineering/api' }
    ]},
    { type: 'category', label: 'Security', items: [
      { type: 'autogenerated', dirName: 'engineering/security' }
    ]},
    { type: 'category', label: 'Performance', items: [
      { type: 'autogenerated', dirName: 'engineering/performance' }
    ]},
  ],
}
```

## Automated verification gates

### PR check: Change digest required
```yaml
# .github/workflows/pr-check.yml
jobs:
  require-context:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - name: Check for change digest
        run: |
          CHANGED=$(git diff --name-only origin/main...HEAD | wc -l)
          if [ "$CHANGED" -ge 3 ]; then
            if ! git log --oneline -1 --grep="change-digest" | grep -q .; then
              echo "::error::PR touches $CHANGED files but no change digest found"
              exit 1
            fi
          fi
```

### Release check: Milestone review required
```yaml
# .github/workflows/release-check.yml
jobs:
  require-milestone:
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Verify milestone review exists
        run: |
          if [ ! -f docs/engineering/milestones/$(git describe --tags).md ]; then
            echo "::error::Tagged release missing milestone review"
            exit 1
          fi
```
