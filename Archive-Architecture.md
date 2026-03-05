# Archive Architecture

To ensure the longevity of the data, we use a **No-Asset Policy**. This means all KB articles are converted to pure Markdown text.

### Data Flow
1. **Extraction:** Scraper pulls HTML from legacy support mirrors.
2. **Sanitization:** All `<img>` tags and `<script>` blocks are removed.
3. **Conversion:** HTML is mapped to GitHub Flavored Markdown (GFM).
4. **Versioning:** Articles are committed with YAML frontmatter for indexing.



### Metadata Schema
Every article must contain:
- `kb_id`: The original Microsoft ID.
- `title`: The descriptive headline.
- `product`: The primary OS or software affected.
- `last_archived`: ISO date of the last pull.