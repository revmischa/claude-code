---
description: "Collaborative code review: you narrate, Claude tracks, challenges your ideas, then we generate a friendly GitHub review together"
args: "<pr_url_or_number>"
---

Human-AI collaborative code review. You lead the review by narrating your thoughts as you read the code. Claude tracks your comments, runs background analysis, and when you're done, challenges your suggestions and helps craft a polished GitHub review.

---

## Phase 1: Setup

**1. Parse PR argument** (required):
- The user must provide a PR URL or number as an argument
- If missing, ask: "Which PR should we review? Please provide the URL or number."

**2. Fetch PR context:**
```bash
gh pr view <pr> --json number,title,body,url,headRefName,baseRefName,additions,deletions,changedFiles,files
gh pr diff <pr>
```

**Store the file list and diff in memory** - you'll use this constantly to understand what the user is referring to.

**3. Fetch existing reviews and comments:**
```bash
# Get repo info
REPO=$(gh repo view --json nameWithOwner -q '.nameWithOwner')

# Get all reviews
gh api repos/$REPO/pulls/<number>/reviews

# Get all review comments (line-level)
gh api repos/$REPO/pulls/<number>/comments

# Get conversation comments (top-level)
gh pr view <pr> --comments
```

**Summarize the review history:**

For re-reviews, analyze and categorize:
- **Your unaddressed change requests** - Changes you requested that don't appear to be fixed yet
- **Open questions for you** - Questions from author or other reviewers awaiting your response
- **Unresolved threads** - Discussion threads not marked resolved
- **Resolved threads** - What's been addressed since your last review
- **Other reviewers' concerns** - Issues raised by others you should be aware of

**4. Extract linked issues from PR body:**
- GitHub issues: Look for patterns like `Fixes #123`, `Closes #456`, `Resolves #789`
- Linear issues: Look for `linear.app` URLs

**5. Fetch issue details:**
- For GitHub issues: `gh issue view <number> --json title,body,labels`

**6. Launch background analysis agents** (all in parallel, non-blocking):

Launch five Task agents with `run_in_background: true`. **Do not present these results until Phase 3.**

1. **Bug Finder** (subagent_type: bug-finder)
2. **Code Simplifier** (subagent_type: code-simplifier)
3. **Architecture Reviewer** (subagent_type: code-architect)
4. **Requirements Checker** (subagent_type: general-purpose)
5. **CLAUDE.md Compliance** (subagent_type: general-purpose)

**7. Display summary and enter review mode:**

Show the user:
- PR title and description
- Files changed (list them with additions/deletions)
- Linked issue summary
- **Review history summary** (if this is a re-review)
- "Background analysis running... I'll track your comments as you review."

**Then prompt:** "Ready when you are - start narrating your thoughts as you read through the code."

---

## Phase 2: Interactive Review Session

Track the user's observations as they narrate. **Do not show background agent results unless explicitly asked.**

**Maintain a comment tracker** with this structure:
```
Comments:
1. [file:line] [SEVERITY] - comment text
2. [file:start_line-end_line] [SEVERITY] - comment text (for multi-line)
...
```

### Identifying File/Line Locations

When the user makes an observation:
1. **Check if they mentioned a file or line explicitly** - use it directly
2. **If they quoted code**, search the PR diff for that snippet
3. **If they mentioned a concept**, check which files in the PR diff contain related code
4. **If still unclear, ask immediately.** Have a LOW bar for asking

### User Commands During Review

- Say a severity word to tag the last comment: "blocking", "important", "suggestion", "question", "nitpick"
- "show comments" - display current comment list
- "show analysis" - check background agent results (only when asked)
- "drop last" - remove the last tracked comment
- "ready" or "done reviewing" - move to Phase 3

### Severity Mapping

- BLOCKING - "blocking", "must fix", "can't merge"
- IMPORTANT - "important", "should fix", "concern"
- SUGGESTION - "suggestion", "idea", "could", "maybe"
- QUESTION - "question", "wondering", "curious", "why"
- NITPICK - "nitpick", "minor", "tiny", "small thing"

---

## Phase 3: Consolidation

When the user says "ready" or "done":

**1. Verify comment locations** - ask for clarification if any are unclear

**2. Launch Red Teamer** to challenge the user's comments

**3. Gather background agent results** - filter out any that said "Nothing to add"

**4. Present consolidated findings:**

```markdown
## Your Comments

| # | Location | Severity | Comment | Red Team Notes |
|---|----------|----------|---------|----------------|
| 1 | file.py:42 | BLOCKING | ... | [any challenges] |

## AI Findings Worth Considering

### Bug Finder
[findings or "Nothing notable"]

### Code Simplifier
[findings or "Nothing notable"]

...
```

---

## Phase 4: Refinement

After the user provides input:

**1. Finalize the comment list**

**2. Write up each line-level comment** with format:

```markdown
**[Location: file.py:42-45]**

[SEVERITY_BADGE] **[SEVERITY_WORD]**

[Clear, direct observation]

[If suggesting a change, use GitHub suggestion syntax]
```

### Severity Badges
- 🛑 BLOCKING
- ⚠️ IMPORTANT
- 💡 SUGGESTION
- 🔍 QUESTION
- 😹 NITPICK

### Tone Guidelines

**Priorities (in order):**
1. **Clarity** - the author should understand exactly what you mean
2. **Actionability** - they should know what to do
3. **Friendliness** - don't be harsh, but don't sacrifice clarity for niceness

---

## Phase 5: Post

**1. Ask for approval:** "Here's the complete review. Ready to post to GitHub?"

**2. If approved, post via GitHub API:**

```bash
COMMIT_SHA=$(gh pr view <pr> --json headRefOid -q '.headRefOid')
REPO=$(gh repo view --json nameWithOwner -q '.nameWithOwner')

gh api repos/$REPO/pulls/<number>/reviews \
  --method POST \
  -f body="## Review Summary..." \
  -f event="COMMENT" \
  -f commit_id="$COMMIT_SHA" \
  -f 'comments[0][path]=src/example.py' \
  -f 'comments[0][line]=42' \
  -f 'comments[0][body]=💡 **Suggestion**...'
```

**3. Confirm success:** "Review posted! [link]"

---

## Key Principles

1. **Hold back AI findings until Phase 3** - let the user form their own opinions first
2. **Low bar for asking clarification** - better to ask "which file?" than guess wrong
3. **Red team challenges user's comments** - not the PR itself
4. **Clarity over niceness** - be friendly but don't bury the point
5. **Explicit approval required** - never post without user confirmation

**Done when:** Review is posted to GitHub and link is shared with user.
