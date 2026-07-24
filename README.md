# Setting Up ChatGPT Work with GitHub

## 1. Purpose

Connect GitHub to ChatGPT Work so ChatGPT can:

- Read technical documents stored in GitHub
- Search repository content
- Use database schemas, integration flows, and API conventions as context
- Generate API payloads based on repository documents
- Prepare proposed document changes for review

> **Important:** The standard GitHub connection is read-only. ChatGPT Work cannot directly edit, commit, or push files to GitHub.

---

## 2. What Is Required

Before starting, confirm that you have:

- A ChatGPT Business account
- Access to the required GitHub repository
- A GitHub account
- Approval from your ChatGPT workspace administrator, if GitHub access is restricted
- Approval from your GitHub organization administrator, if third-party applications require approval

---

## 3. GitHub Setup

### Step 1 — Prepare the Repository

Create or identify the GitHub repository that will store the technical documents.

Recommended formats:

- Markdown files (`.md`)
- JSON files
- YAML files
- SQL schema files
- Mermaid diagrams

Example structure:

```text
technical-docs/
├── database/
├── integrations/
├── api/
├── workflows/
└── templates/
```

Markdown is recommended because it is easier for ChatGPT to read and easier for the team to review through GitHub.

### Step 2 — Confirm Repository Access

Confirm that your GitHub account can open the repository.

For a private organization repository, the GitHub administrator may need to allow the ChatGPT GitHub application.

---

## 4. ChatGPT Setup

### Step 1 — Open ChatGPT Settings

In ChatGPT:

1. Switch to the correct ChatGPT Business workspace.
2. Open **Settings**.
3. Select **Apps** or **Plugins**.
4. Search for **GitHub**.
5. Select **Connect**.

### Step 2 — Authorize GitHub

ChatGPT will redirect you to GitHub.

In GitHub:

1. Sign in to the correct GitHub account.
2. Authorize the ChatGPT application.
3. Select the GitHub organization.
4. Choose the repositories ChatGPT may access.
5. Confirm the installation.

Use **Only select repositories** instead of granting access to every company repository.

### Step 3 — Confirm the Connection

Return to ChatGPT and open the GitHub app settings.

Confirm that the required repository is available. New or private repositories may take several minutes to appear.

---

## 5. Using GitHub in ChatGPT Work

Start a new Work session and ask ChatGPT to use the connected GitHub repository.

Example:

```text
Use the connected GitHub repository as the source.

Read the API convention and integration workflow documents.

Generate an OUTBOUND_ITEM_CHANGED payload that follows the documented rules.
Do not invent fields that are not defined in the repository.
```

For a proposed document update:

```text
Read the current API payload design document from GitHub.

Prepare an updated version containing the approved API naming convention.

Do not change unrelated sections.

Show the proposed changes for review.
```

ChatGPT can prepare the revised content, but a team member must copy the approved changes into the repository and push them through the normal Git workflow.

---

## 6. Recommended Workflow

```text
GitHub repository
        ↓
ChatGPT Work reads the documents
        ↓
ChatGPT prepares new or updated content
        ↓
Team reviews the proposed changes
        ↓
Team member updates the repository
        ↓
Commit and Pull Request
        ↓
Review and merge
```

---

## 7. Limitation

The standard GitHub connection in ChatGPT is read-only.

ChatGPT Work can:

- Read repository files
- Search repository content
- Analyze documentation
- Generate proposed changes
- Generate API payloads from documented context

ChatGPT Work cannot:

- Directly modify GitHub files
- Create commits
- Push branches
- Open Pull Requests

Direct repository editing and pushing require Codex or a custom GitHub integration with approved write actions.
