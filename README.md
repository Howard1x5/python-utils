# Python Utils

A collection of reusable Python utilities for automation engineering, data transformation, log processing, and workflow scripting.

This repository serves as a personal toolkit of simple, dependable Python patterns that can be copied directly into SOAR platforms (Torq, XSOAR, Splunk SOAR, Shuffle) or used in standalone automation projects. Each utility is intentionally designed to be:

- **Lightweight** — minimal dependencies and simple structure  
- **Reusable** — drop-in snippets for JSON, CSV, HTML, and text transformations  
- **Practical** — real patterns used in automation engineering and SOC workflows  
- **Expandable** — new folders and modules can be added as needed  

---

## Purpose

As an automation engineer, transforming data is an everyday task. Whether you're parsing logs, normalizing results from an API, flattening nested JSON, converting formats, or calculating metrics, Python often becomes the fastest and most flexible tool.

This repo provides:

- A **Data Transformation Cookbook** of ready-to-paste Python snippets  
- Reusable helper functions for common automation tasks  
- Clean examples demonstrating JSON normalization, parsing, filtering, conversions, and analytics  
- A structured foundation for future utilities and automation tooling  

---

## Repository Structure

```

python-utils/
│
├── data_transformation/
│   ├── cookbook.md          # Reusable transformation snippets
│   ├── helpers.py           # Reusable helper functions
│   └── examples/            # Practical example scripts
│
├── README.md
└── .gitignore

```

---

## Contents

### **Data Transformation Cookbook**
A growing set of Python recipes including:

- HTML → JSON  
- CSV → JSON  
- Flattening nested JSON  
- Deduplicating lists  
- Extracting fields from complex objects  
- Generating summary statistics (mean, median, 90th percentile)  
- Sorting, grouping, and reshaping data structures  

All examples use **simple, readable Python**, designed for fast reuse in SOAR Python blocks or standalone scripts.

---

## Future Expansion

This repo will grow as additional utilities are developed. Planned additions include:

- `log_parsing/` for common log extraction patterns  
- `analytics/` for statistical and behavioral analysis  
- `enrichment/` for helper functions that integrate with security APIs  
- `api_clients/` for lightweight wrappers around common security platforms  

---

## License

MIT License — feel free to use these utilities in your workflows, automations, or personal projects.

---

## Author

Clinton Howard  
Automation Engineer • SOAR Builder • Security Operations Specialist