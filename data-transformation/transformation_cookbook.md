# **transformation_cookbook.md**

````markdown
# Data Transformation Cookbook

A practical collection of reusable Python snippets for workflow automation, SOAR scripting, log processing, and JSON manipulation.  
All examples are intentionally simple and designed for immediate reuse.

---

## 1. HTML Table → JSON (via pandas)

```python
import pandas as pd
from io import StringIO

html_data = variables["table_html"]

dfs = pd.read_html(StringIO(html_data))
json_output = dfs[0].to_json(orient="records")

print(json_output)
````

---

## 2. CSV → JSON

```python
import pandas as pd
from io import StringIO
import json

csv_str = variables["csv_data"]

df = pd.read_csv(StringIO(csv_str))
print(df.to_json(orient="records"))
```

---

## 3. Flatten Deeply-Nested JSON

```python
from itertools import chain

def flatten_json(obj, parent_key=""):
    items = []
    for k, v in obj.items():
        new_key = f"{parent_key}.{k}" if parent_key else k
        if isinstance(v, dict):
            items.extend(flatten_json(v, new_key).items())
        else:
            items.append((new_key, v))
    return dict(items)

flat = flatten_json(variables["json"])
print(flat)
```

---

## 4. Deduplicate a List While Preserving Order

```python
seen = set()
unique_list = []

for item in variables["items"]:
    if item not in seen:
        seen.add(item)
        unique_list.append(item)

print(unique_list)
```

---

## 5. Extract Fields from a JSON List

(Like jq `.[] | .uid` but in Python)

```python
data = variables["json_list"]

uids = [item["uid"] for item in data]
print(uids)
```

---

## 6. Summaries: Average, Median, 90th Percentile

```python
import numpy as np

values = [x["duration"] for x in variables["dataset"]]

summary = {
    "avg": float(np.mean(values)),
    "median": float(np.median(values)),
    "p90": float(np.percentile(values, 90))
}

print(summary)
```

---

## 7. Transform Records (Rename Keys)

```python
data = variables["json_list"]

transformed = [
    {
        "user": rec["name"],
        "active": rec["isActive"],
        "dept": rec["department"]
    }
    for rec in data
]

print(transformed)
```

---

## 8. Filter Records by Date

```python
from datetime import datetime

cutoff = datetime.fromisoformat("2024-01-01T00:00:00")

filtered = [
    r for r in variables["records"]
    if datetime.fromisoformat(r["lastLogin"]) > cutoff
]

print(filtered)
```

---

## 9. Sort a JSON List

```python
sorted_users = sorted(variables["users"], key=lambda x: x["lastLogin"])
print(sorted_users)
```

---

## 10. Convert JSON List → Multiline Text Block

```python
lines = [f"{u['name']} - {u['department']}" for u in variables["users"]]
output = "\n".join(lines)
print(output)
```

---

This cookbook will continue expanding as new transformation patterns emerge.