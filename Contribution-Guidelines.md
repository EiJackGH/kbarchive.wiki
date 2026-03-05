# 🛠️ Contribution Guidelines
*Project: EiJack Lab / Digital Archaeology*

Thank you for contributing to the `kbarchive`. Our mission is to preserve legacy technical knowledge in a format that is both human-readable and machine-parseable. To maintain the integrity of our index, please follow these standards.

---

### 📝 1. Content Standards
We focus on "Digital Archaeology"—the recovery and preservation of knowledge for legacy systems (Windows 9x, NT, 2000, VB6, etc.).

* **Accuracy:** Content must reflect original Microsoft KnowledgeBase entries or verified lab experiments.
* **Formatting:** Use standard Markdown. Avoid proprietary formatting that cannot be rendered by the GitHub Wiki or basic Markdown viewers.
* **Tone:** Maintain a professional, technical, and archival tone.

---

### 🗂️ 2. Metadata Requirements
Every new article must include a YAML frontmatter block. While our schema is flexible, a complete entry ensures the **BotBuilder-js** can correctly categorize your contribution.



**Standard Template:**
---
kb_id: [Integer]
title: "[Article Title]"
product: "[Target OS/Software]"
category: "[Hardware/Kernel/Dev/Setup]"
last_archived: YYYY-MM-DD
status: "Archived"
---

---

### 📂 3. Directory Structure
All contributions should be placed in the appropriate subdirectory within `kb-data/`.

* `kb-data/windows-9x/`: 95, 98, ME related content.
* `kb-data/windows-nt/`: NT 3.51, 4.0, 2000, XP.
* `kb-data/development/`: VB6, ActiveX, COM, Win32 API.
* `metadata/`: **Do not edit manually.** This is updated by the automated indexer.

---

### 🚀 4. The Contribution Workflow
We utilize an automated CI/CD pipeline to maintain the archive index.



1.  **Fork & Branch:** Create a feature branch for your new KB articles.
2.  **Linting:** Ensure your Markdown is clean and your YAML is valid.
3.  **Pull Request:** Submit your PR. The **Lab-Indexer** will automatically run a test build of the `index.json`.
4.  **Review:** Once the Platform Architect approves, your changes are merged and the global index is updated.

---

### 💻 5. Automated Indexing Code
For developers looking to improve the archival tools, our indexer follows this logic:

```python
# Core logic used in GitHub Actions to validate contributions
def validate_entry(metadata):
    if not isinstance(metadata.get('kb_id'), int):
        return False, "Missing or invalid kb_id"
    if 'title' not in metadata:
        return False, "Missing title"
    return True, "Valid"