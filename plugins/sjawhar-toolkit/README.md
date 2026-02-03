# sjawhar-toolkit

Specialized agents and workflows from [sjawhar's dotfiles](https://github.com/sjawhar/dotfiles) - a curated collection of high-quality Claude Code extensions for code review, security analysis, performance optimization, and collaborative workflows.

## Agents

| Agent | Description | Model |
|-------|-------------|-------|
| **red-teamer** | Intellectual pushback and critical thinking partner. Challenges your reasoning without being contrarian. | opus |
| **prompt-engineer** | Reviews prompts, plans, and agent configurations for effectiveness with LLMs. | opus |
| **cybersecurity-expert** | Security vulnerability analysis: injection, auth, crypto, data exposure, SSRF, etc. | opus |
| **performance-engineer** | Performance optimization: bottlenecks, memory, N+1 queries, caching opportunities. | opus |
| **ux-designer** | User experience review for CLIs, APIs, error messages, and developer tools. | opus |
| **test-analyzer** | Test coverage quality analysis - behavioral coverage, not line coverage. | sonnet |
| **comment-analyzer** | Code comment accuracy and maintainability review. Prevents comment rot. | sonnet |

## Commands

| Command | Description |
|---------|-------------|
| `/centaur-review <pr>` | **Collaborative code review**: You narrate, Claude tracks, red-teams your comments, then posts a polished GitHub review. |
| `/design-review` | Multi-agent plan review from architecture, security, UX, performance, and bug perspectives. |
| `/review-pr [aspects]` | Comprehensive PR review using specialized agents. Supports filtering by aspect (tests, bugs, types, etc.). |
| `/review-comments [pr]` | Fetch PR review comments and create a categorized action plan. |
| `/review-requested` | Find open PRs where you're requested as a reviewer. |
| `/safe-ship` | Full shipping workflow: analyze → review → CI → merge → track deferred issues. |
| `/load-issue <number>` | Load a GitHub issue as your current working plan with verification and breakdown. |

## Highlights

### Centaur Review
The standout command. Instead of fully automated reviews, this creates a human-AI collaboration:
1. You read the code and narrate your thoughts
2. Claude tracks your comments and infers file/line locations
3. Background agents analyze for bugs, simplifications, etc.
4. Red-teamer challenges your comments before posting
5. Final review is friendly, specific, and posted to GitHub

### Design Review
Before implementing a plan, get parallel feedback from five perspectives:
- Architecture decisions and trade-offs
- Security vulnerabilities
- User experience implications
- Performance bottlenecks
- Subtle bugs and edge cases

### Red Teamer
Not just for code - use this agent when you want genuine intellectual pushback on any idea, approach, or decision. It holds its ground appropriately and doesn't manufacture disagreement.

## Installation

Add to your Claude Code plugins:

```bash
/plugin marketplace add METR/claude-code/sjawhar-toolkit
```

## Attribution

Original content from [sjawhar/dotfiles](https://github.com/sjawhar/dotfiles), adapted for the METR Claude Code marketplace.
