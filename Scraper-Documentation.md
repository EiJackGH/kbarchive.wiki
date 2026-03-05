# 🛠️ Scraper Documentation & Logic
*Project: Clicknow-Collector v5.3*

This page documents the internal logic of the Python and Node.js scripts used to ingest legacy Microsoft KnowledgeBase data. To ensure a "No-Asset" archive, the scraper prioritizes text extraction and structural preservation over visual fidelity.

---

### ⚙️ The Ingestion Pipeline
The scraper follows a four-stage process to transform a legacy HTML support page into a GitHub-optimized Markdown document.

1. **Request:** Fetches the URL using specific headers to bypass modern redirects to the "Microsoft Learn" platform.
2. **Sanitization:** Removes all `<script>`, `<style>`, `<iframe>`, and `<img>` tags.
3. **Extraction:** Targets the `main-content` or `article-body` DIV containers.
4. **Transformation:** Converts HTML headers, lists, and code blocks into GFM (GitHub Flavored Markdown).



---

### 🐍 Python Implementation (Reference)
The core logic uses `BeautifulSoup4` for DOM traversal and `markdownify` for the final conversion.

```python
import requests
from bs4 import BeautifulSoup
import markdownify

def ingest_kb(kb_id):
    # Target legacy support URL structure
    url = f"[https://support.microsoft.com/help/](https://support.microsoft.com/help/){kb_id}"
    
    # Identify as EiJack Lab bot to ensure proper handling
    headers = {'User-Agent': 'EiJack-Lab-Collector/5.3'}
    
    response = requests.get(url, headers=headers)
    if response.status_code == 200:
        soup = BeautifulSoup(response.text, 'html.parser')
        
        # Phase 1: Clean Assets
        for asset in soup(['script', 'style', 'img', 'video']):
            asset.decompose()
            
        # Phase 2: Extract Body
        content = soup.find('div', {'id': 'main-content'})
        
        # Phase 3: Convert to Markdown
        md = markdownify.markdownify(str(content), heading_style="ATX")
        return md