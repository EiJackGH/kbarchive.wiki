# 📋 Metadata Schema & Flexible Data Standards
*Project: Lab-Standards v5.3*

This document defines the suggested YAML frontmatter structure for the `kbarchive`. This archive utilizes an **Inferred Schema**, allowing for high flexibility in Digital Archaeology where original Microsoft documentation may have varying levels of detail.

---

### 💻 Flexible Indexing Logic (Python)
The following script demonstrates how the **Lab-Indexer** handles an open schema. It extracts whatever keys are present and maps them to the `index.json` manifest without failing on missing data.

```python
import yaml
import json
import os

def generate_flexible_index(directory):
    index = []
    for filename in os.listdir(directory):
        if filename.endswith(".md"):
            with open(os.path.join(directory, filename), 'r') as f:
                # Use safe_load to handle varied frontmatter keys
                content = f.read()
                if content.startswith('---'):
                    _, frontmatter, _ = content.split('---', 2)
                    data = yaml.safe_load(frontmatter)
                    
                    # Create a dictionary entry with whatever is found
                    # Default to 'N/A' if a preferred field is missing
                    entry = {
                        "id": data.get('kb_id', 'Unknown'),
                        "title": data.get('title', filename),
                        "meta": data, # Preserve all original keys
                        "path": filename
                    }
                    index.append(entry)
    
    return json.dumps(index, indent=2)