---
name: greploop
description: >
  Use when the user wants to fully optimize a PR, MR, or Perforce changelist against Greptile's
  code review standards — achieving a 5/5 confidence score with zero unresolved comments. Supports
  GitHub, GitLab, and Perforce. Trigger phrases: "run greploop", "fix greptile comments",
  "pass greptile", "get to 5/5", "clean up greptile review", "make greptile happy".
license: MIT
compatibility: Requires git, gh (GitHub CLI) or glab (GitLab CLI) authenticated, and Greptile installed on the repo. For Perforce, requires p4 CLI authenticated.
metadata:
  author: greptileai
  version: "1.3"
allowed-tools: Bash(gh:*) Bash(glab:*) Bash(git:*) Bash(p4:*)
---

# Greploop

Iteratively fix a PR/MR/CL until Greptile gives a perfect review: 5/5 confidence, zero unresolved comments.

## Inputs

- **PR/MR/CL number** (optional): If not provided, detect the PR/MR for the current branch, or the default pending changelist for p4.

## Instructions

### 0. Detect platform

First check for Perforce, then fall back to git remote detection:

```bash
# Check for Perforce environment
if p4 info >/dev/null 2>&1; then
  VCS="perforce"
else
  REMOTE_URL=$(git remote get-url origin)
  if echo "$REMOTE_URL" | grep -qi "gitlab"; then
    VCS="gitlab"
  else
    VCS="github"
  fi
fi
```

For self-hosted GitLab instances whose hostname doesn't contain "gitlab", the user can override by passing `--vcs gitlab` as an input. For Perforce, pass `--vcs perforce`.

### 1. Identify the PR/MR/CL

**GitHub:**
```bash
gh pr view --json number,headRefName -q '{number: .number, branch: .headRefName}'
```

**GitLab:**
```bash
glab mr view --output json | jq '{iid: .iid, branch: .source_branch}'
```

Switch to the PR/MR branch if not already on it.

**Perforce:**
```bash
# List pending changelists for current user/client
p4 changes -s pending -u $P4USER -c $P4CLIENT

# Describe a specific CL
p4 describe -s <CL_NUMBER>
```

Ensure the correct workspace (`p4 client`) is set before proceeding.

Key field differences:
- GitHub: `number`, `headRefName`, `headRefOid`
- GitLab: `iid`, `source_branch`, `sha`
- Perforce: changelist number, `P4CLIENT`, shelved files

### 2. Loop

Repeat the following cycle. **Max 5 iterations** to avoid runaway loops.

#### A. Trigger Greptile review

Push/shelve the latest changes (if any):

**GitHub/GitLab:**
```bash
git push
```

**Perforce:**
```bash
# Re-shelve to update the shelved files for review
p4 shelve -f -c <CL_NUMBER>
```

Wait for checks to start after push/shelve:

```bash
sleep 5
```

> **Cost guard — every `@greptile review` you post may be a billed review.**
> Greptile bills per review: each developer seat includes 50 reviews/month, then
> **$1 per review** over that. A naive "request a review every iteration" loop burns
> paid reviews fast. Two things make a manual trigger wasteful:
>
> 1. **HEAD already reviewed** — iteration 1 on a PR Greptile already covered (no new
>    push), or an iteration where you only resolved threads / handled informational
>    comments without changing code (HEAD SHA unchanged). Never re-review the same SHA.
> 2. **Auto-review-on-commit is enabled** — many repos configure Greptile to review
>    automatically on every push. There, the `git push` above *already* spends a
>    review; a manual `@greptile review` on top **double-bills the same commit**. The
>    proactive-trigger behaviour below is only for repos *without* auto-review.
>
> You usually can't read the repo's auto-review setting via the API, so don't try to.
> Instead **let the push settle, then only trigger if no review showed up on its own** —
> this is correct whether or not auto-review is on, and never double-bills.

> **Rationalization Table — reasons to skip the guard that are always wrong:**
>
> | "It's fine because…" | Why it's wrong |
> |---|---|
> | "I just pushed, Greptile definitely auto-reviewed already" | You cannot know without waiting; skipping the grace window double-bills on auto-review repos |
> | "The grace window is too slow, I'll trigger immediately" | 90s is the minimum to detect auto-review; triggering early wastes a billable review |
> | "This is iteration 1, no review exists yet" | Greptile may have reviewed an earlier push on the same PR; always check `covers_head` first |
> | "The state check failed, so no review is running" | A failed state check means *unknown*, not *absent*; wait rather than triggering |

**GitHub** — gather state: current HEAD, any in-flight review, and the SHA the latest
Greptile summary already reviewed (its footer carries `Last reviewed commit: <sha>`).

```bash
HEAD_SHA=$(gh pr view <PR_NUMBER> --json headRefOid -q .headRefOid)
[ -n "$HEAD_SHA" ] || { echo "Error: could not determine HEAD SHA for PR <PR_NUMBER>" >&2; exit 1; }

# Return the state of the first Greptile check (single value, safe for string comparison).
greptile_state() { gh pr checks <PR_NUMBER> --json name,state 2>/dev/null | jq -r '[.[] | select(.name | test("greptile";"i"))] | first // empty | .state'; }
last_reviewed() {
  gh api --paginate "repos/{owner}/{repo}/issues/<PR_NUMBER>/comments?per_page=100" \
    --jq '[.[] | select(.user.login | test("greptile";"i")) | select(.body | test("Last reviewed commit";"i"))] | sort_by(.updated_at) | last // {} | .body' \
    | grep -oiE 'Last reviewed commit[^a-f0-9]*[a-f0-9]{7,40}' | grep -oiE '[a-f0-9]{7,40}' | tail -1
}
# "is HEAD already covered?" — prefix match, since the footer may abbreviate the SHA.
covers_head() { local lr; lr=$(last_reviewed); [ -n "$lr" ] && [ "${HEAD_SHA#$lr}" != "$HEAD_SHA" ]; }
```

Decide whether to trigger. Skip (and go to step B) if HEAD is already reviewed or a
review is already running. Otherwise give an auto-review-on-push a **grace window** to
appear by itself; only post `@greptile review` if nothing materialises.

```bash
TRIGGERED=0
AUTO_DETECTED=0
if covers_head; then
  echo "Skipping trigger: HEAD ($HEAD_SHA) already reviewed — reading existing result."
elif [ "$(greptile_state)" = "PENDING" ] || [ "$(greptile_state)" = "IN_PROGRESS" ]; then
  echo "A review is already in flight (auto-trigger or prior request) — waiting, not re-triggering."
  AUTO_DETECTED=1
else
  # Grace window: wait for auto-review-on-commit to start/finish for THIS HEAD before
  # spending a manual review. ~90s total (9 x 10s) is enough for auto-review to register.
  for i in $(seq 1 9); do
    if covers_head; then
      echo "Auto-review picked up HEAD on its own — not triggering manually."
      AUTO_DETECTED=1; break
    fi
    STATE=$(greptile_state)
    if [ "$STATE" = "PENDING" ] || [ "$STATE" = "IN_PROGRESS" ]; then
      echo "Auto-review picked up HEAD on its own — not triggering manually."
      AUTO_DETECTED=1; break
    fi
    sleep 10
  done
  # Still nothing after the grace window → this repo isn't auto-reviewing; trigger once.
  if [ "$AUTO_DETECTED" = 0 ] && ! covers_head; then
    if gh pr comment <PR_NUMBER> --body "@greptile review"; then
      TRIGGERED=1
    else
      echo "Warning: failed to post @greptile review comment" >&2
    fi
  fi
fi
```

Then poll for the Greptile check run to complete — **but only if you actually
triggered or a review was already in flight**. If you skipped because HEAD was
already reviewed, do **not** poll (Greptile may surface its result only as an issue
comment / PR review with no check-run on that commit, so the poll would hang waiting
for a check that never appears) — go straight to step B and read the existing result.

```bash
if [ "$TRIGGERED" = 1 ] || [ "$AUTO_DETECTED" = 1 ] || [ "$(greptile_state)" = "PENDING" ] || [ "$(greptile_state)" = "IN_PROGRESS" ]; then
POLL_MAX=60  # 60 × 10s = 10 min hard ceiling
POLL_COUNT=0
while [ $POLL_COUNT -lt $POLL_MAX ]; do
  POLL_COUNT=$((POLL_COUNT + 1))
  GREPTILE_CHECK=$(gh api "repos/{owner}/{repo}/commits/$HEAD_SHA/check-runs" \
    --jq '.check_runs[] | select(.name | test("greptile"; "i"))' 2>/dev/null)
  
  if [ -z "$GREPTILE_CHECK" ]; then
    echo "Waiting for Greptile check to appear..."
    sleep 5
    continue
  fi
  
  STATUS=$(echo "$GREPTILE_CHECK" | jq -r '.status // "completed"')
  CONCLUSION=$(echo "$GREPTILE_CHECK" | jq -r '.conclusion // "pending"')
  
  if [ "$STATUS" = "completed" ]; then
    if [ "$CONCLUSION" = "success" ]; then
      echo "Greptile check passed!"
    else
      echo "Greptile check completed with: $CONCLUSION"
    fi
    break
  fi
  
  echo "Waiting for Greptile... (status: $STATUS)"
  sleep 10
done
if [ $POLL_COUNT -ge $POLL_MAX ]; then
  echo "Warning: timed out waiting for Greptile check run after $((POLL_MAX * 10))s" >&2
fi
fi
```

**GitLab** — check if Greptile is already running before posting a trigger comment:

```bash
PIPELINES=$(glab api "projects/:fullpath/merge_requests/<MR_IID>/pipelines")
GREPTILE_RUNNING=$(echo "$PIPELINES" | jq '[.[] | select(.status == "running" or .status == "pending")] | length')
```

If no pipeline is running, post a trigger comment:

```bash
if [ "$GREPTILE_RUNNING" = "0" ]; then
  glab mr note <MR_IID> --message "@greptile review"
fi
```

**Perforce** — Perforce does not have native check runs. If Greptile is integrated via a webhook triggered on `p4 shelve`, wait for it to process. Check your Greptile installation's webhook endpoint or dashboard for the review status. Poll by re-fetching the Greptile review comment on the CL until a score appears.

Then poll for the Greptile pipeline job to complete (see [GitLab API reference](references/gitlab-api.md)):

```bash
HEAD_SHA=$(glab mr view <MR_IID> --output json | jq -r '.sha')

POLL_MAX=60  # 60 × 10s = 10 min hard ceiling
POLL_COUNT=0
while [ $POLL_COUNT -lt $POLL_MAX ]; do
  POLL_COUNT=$((POLL_COUNT + 1))
  PIPELINES=$(glab api "projects/:fullpath/merge_requests/<MR_IID>/pipelines")
  # Find the most recent pipeline for this SHA
  PIPELINE_ID=$(echo "$PIPELINES" | jq -r --arg sha "$HEAD_SHA" \
    '[.[] | select(.sha == $sha)] | sort_by(.id) | last | .id // empty')

  if [ -z "$PIPELINE_ID" ]; then
    echo "Waiting for Greptile pipeline to appear..."
    sleep 5
    continue
  fi

  JOBS=$(glab api "projects/:fullpath/pipelines/$PIPELINE_ID/jobs")
  GREPTILE_JOB=$(echo "$JOBS" | jq '.[] | select(.name | test("greptile"; "i"))')

  if [ -z "$GREPTILE_JOB" ]; then
    echo "Waiting for Greptile job to appear..."
    sleep 5
    continue
  fi

  JOB_STATUS=$(echo "$GREPTILE_JOB" | jq -r '.status')

  if [ "$JOB_STATUS" = "success" ] || [ "$JOB_STATUS" = "failed" ] || [ "$JOB_STATUS" = "canceled" ]; then
    echo "Greptile job completed with: $JOB_STATUS"
    break
  fi

  echo "Waiting for Greptile... (status: $JOB_STATUS)"
  sleep 10
done
if [ $POLL_COUNT -ge $POLL_MAX ]; then
  echo "Warning: timed out waiting for Greptile pipeline after $((POLL_MAX * 10))s" >&2
fi
```

#### B. Fetch Greptile review results

Greptile may surface its score in several places — check **all** of the relevant sources:

**GitHub:**

**1. PR description (body):**
```bash
gh pr view <PR_NUMBER> --json body -q '.body'
```

**2. General PR comments (issue comments):**
```bash
gh api --paginate "repos/{owner}/{repo}/issues/<PR_NUMBER>/comments?per_page=100"
```

Filter for Greptile-authored comments and use the body from the most recently updated comment (`updated_at`), not the most recently created comment. Greptile may edit the same general PR comment on each review cycle; parse the current body, including the "Prompt to fix all with AI" section, before deciding there are no remaining issues.

**3. PR reviews:**
```bash
gh api repos/{owner}/{repo}/pulls/<PR_NUMBER>/reviews
```

Look for the most recent entry from `greptile-apps[bot]` or `greptile-apps-staging[bot]`.

**GitLab:**

**1. MR description (body):**
```bash
glab mr view <MR_IID> --output json | jq -r '.description'
```

**2. MR notes (comments):**
```bash
glab api "projects/:fullpath/merge_requests/<MR_IID>/notes"
```

Filter for notes from the Greptile bot user (check the `author.username` field — the exact username may vary per installation; verify on first run).

**Perforce:**

**1. CL description:**
```bash
p4 describe -s <CL_NUMBER>
```
Check the description field for a Greptile-appended score block.

**2. CL comments / review notes:**
If your installation uses a review tool such as Helix Swarm, fetch comments via its API.

Example (Swarm API):
GET /api/v11/comments?topic=reviews/<REVIEW_ID>

Response fields of interest typically include:
- user (author username)
- body (comment text)
- flags/state indicating whether the comment is resolved

Filter to comments authored by the Greptile bot:
- Prefer exact username match if known
- Otherwise, use a heuristic where the author name contains "greptile" (case-insensitive)

For all platforms, parse the text for:
- **Confidence score**: a pattern like `3/5` or `5/5` (or `Confidence: 3/5`).
- **Comment count**: Number of inline review comments noted in the summary.

Use whichever source has the **most recently updated** score. For GitHub, prefer `updated_at` from issue comments when comparing an edited Greptile summary against older review entries.

Also fetch all unresolved inline comments:

**GitHub:**
```bash
gh api repos/{owner}/{repo}/pulls/<PR_NUMBER>/comments
```

Also carry forward actionable items from the latest Greptile general PR comment, especially the "Prompt to fix all with AI" section, even if the inline comment endpoint returns zero unresolved comments.

**GitLab:**
```bash
glab api "projects/:fullpath/merge_requests/<MR_IID>/discussions"
```

Filter to `DiffNote` type discussions (`notes[0].type == "DiffNote"`) from Greptile that are on the latest commit and not yet resolved (`"resolved": false`).

**Perforce:**
If using Swarm:

# Fetch inline diff comments for the review associated with the CL
GET /api/v11/comments?topic=reviews/<REVIEW_ID>

Filter to comments from the Greptile bot user that have not been marked as resolved/addressed.

#### C. Check exit conditions

Stop the loop if **any** of these are true:

- Confidence score is **5/5** AND there are **zero unresolved comments**
- Max iterations reached (report current state)

#### D. Fix actionable comments

For each unresolved Greptile comment:

1. Read the file and understand the comment in context.
2. Determine if it's actionable (code change needed) or informational.
3. If actionable, make the fix.
4. If informational or a false positive, note it but still resolve the thread.

#### E. Resolve threads

**GitHub** — fetch unresolved review threads and resolve all that have been addressed (see [GraphQL reference](references/graphql-queries.md)):

```bash
gh api graphql -f query='
query($cursor: String) {
  repository(owner: "OWNER", name: "REPO") {
    pullRequest(number: PR_NUMBER) {
      reviewThreads(first: 100, after: $cursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id
          isResolved
          comments(first: 1) {
            nodes { body path author { login } }
          }
        }
      }
    }
  }
}'
```

Resolve addressed threads:

```bash
gh api graphql -f query='
mutation {
  t1: resolveReviewThread(input: {threadId: "ID1"}) { thread { isResolved } }
  t2: resolveReviewThread(input: {threadId: "ID2"}) { thread { isResolved } }
}'
```

**GitLab** — fetch unresolved discussions and resolve each one (see [GitLab API reference](references/gitlab-api.md)):

```bash
glab api "projects/:fullpath/merge_requests/<MR_IID>/discussions?per_page=100"
```

Filter for `"resolved": false` discussions. Then resolve each by its `id`:

```bash
glab api --method PUT \
  "projects/:fullpath/merge_requests/<MR_IID>/discussions/<DISCUSSION_ID>" \
  --field resolved=true
```

Repeat for each unresolved discussion ID. (GitLab has no batch resolution — loop through each one.)

#### F. Commit and push / re-shelve

**GitHub/GitLab:**
```bash
git add -A
git commit -m "address greptile review feedback (greploop iteration N)"
git push
```

**Perforce:**
```bash
# Stage changes back into the CL and re-shelve for the next review round
p4 shelve -f -c <CL_NUMBER>
```

Wait for checks to start after push/shelve:

```bash
sleep 5
```

Then go back to step **A**.

### 3. Report

After exiting the loop, summarize:

| Field              | Value      |
| ------------------ | ---------- |
| Platform           | GitHub / GitLab / Perforce |
| Iterations         | N          |
| Final confidence   | X/5        |
| Comments resolved  | N          |
| Remaining comments | N (if any) |

If the loop exited due to max iterations, list any remaining unresolved comments and suggest next steps.

## Gotchas

- **GitLab job name doesn't contain "greptile"** — Some installations name the job differently (e.g., "code-review", "ai-review"). Verify the job name on first run and adjust the `test("greptile"; "i")` filter if needed.
- **GitHub check run vs. issue comment** — When `covers_head` is true and you skip the poll, Greptile's result only exists as an edited issue comment, not a check run. Always read from the issue comment endpoint (step B), not the check-runs endpoint, in this case.
- **Greptile edits its existing comment instead of posting a new one** — On re-reviews, Greptile updates the same comment rather than creating a new one. Always sort by `updated_at` and read the latest body, not the latest-created comment.
- **Perforce Swarm review ID ≠ CL number** — The Swarm `<REVIEW_ID>` is a separate entity from the changelist number. Find it via `GET /api/v11/reviews?change=<CL_NUMBER>` before fetching comments.
- **Informational comments still block 5/5** — Greptile sometimes counts its own informational notes in the unresolved comment count. Always resolve all threads in step E, including informational ones.
- **Max 5 iterations is a hard stop** — Never extend the loop to "just one more iteration". Report remaining issues and let the user decide.

## Output format

```
Greploop complete.
  Platform:      GitHub
  Iterations:    2
  Confidence:    5/5
  Resolved:      7 comments
  Remaining:     0
```

If not fully resolved:

```
Greploop stopped after 5 iterations.
  Platform:      GitLab
  Confidence:    4/5
  Resolved:      12 comments
  Remaining:     2

Remaining issues:
  - src/auth.ts:45 — "Consider rate limiting this endpoint"
  - src/db.ts:112 — "Missing index on user_id column"
```

**Perforce example:**

```
Greploop complete.
  Platform:      Perforce
  Changelist:    12345
  Iterations:    3
  Confidence:    5/5
  Resolved:      9 comments
  Remaining:     0
```
