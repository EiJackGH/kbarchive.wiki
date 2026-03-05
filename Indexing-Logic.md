# 🗂️ Indexing Logic & Manifest Generation
*Project: Lab-Indexer v5.3*

The Indexing Logic is the bridge between raw Markdown storage and real-time searchability. This page documents how the GitHub Action (`rebuild-index.yml`) transforms the `kb-data/` directory into a structured `index.json` manifest.

---

### 🏗️ The Indexing Architecture
The indexer treats the repository as a NoSQL document store. It performs a recursive scan of the file tree to extract metadata without the overhead of a formal database engine.

1. **Discovery:** The script walks the `kb-data/` directory tree.
2. **Extraction:** It parses the YAML Frontmatter (the header) of each `.md` file.
3. **Validation:** It ensures required fields (ID, Title, Product) are present.
4. **Serialization:** It compiles the data into a minified `index.json`.
5. **Deployment:** The updated index is committed back to the `metadata/` folder.



---

### 🔬 The Metadata "Contract"
For the indexer to function, every archived article must adhere to a strict YAML schema. This allows the **BotBuilder-js** to perform instant filtering by product, category, or date.

```yaml
---
kb_id: 123456          # Integer: Unique Microsoft ID
title: "Article Name"  # String: The descriptive headline
product: "Windows 95"  # String: Primary OS or Software
category: "Hardware"   # String: Functional classification
tags: [Legacy, IRQ]    # Array: Granular search terms
---