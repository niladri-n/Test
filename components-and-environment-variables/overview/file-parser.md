---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/file-parser
---

# File parser

## Overview

The **File Parser** component is responsible for **ingesting and interpreting input files** provided to the system.

You use the File Parser component to:

* Read files uploaded in supported formats
* Validate file structure and mandatory fields
* Extract data records for downstream processing

When a file is received, the File Parser component:

1. Identifies the file type and format.
2. Validates the file against the expected schema.
3. Parses the file contents into structured records.
4. Flags invalid or unsupported records for further handling.

The File Parser component does not perform business processing. It **prepares and standardizes file data** so that other components can reliably consume it for execution.

If a file fails validation, the File Parser component ensures the failure is captured and reported, preventing incorrect or incomplete data from entering the processing flow.

## Environment Variables for the File parser component

The following environment variables are available for the File parser component:

<table><thead><tr><th width="428">Environment Variable</th><th width="467">Description</th><th width="426">Sample value</th></tr></thead><tbody><tr><td><code>EXECUTION_DATABASE</code></td><td>MongoDB database name for execution data.</td><td>N/A</td></tr><tr><td><code>EXTRACTION_TECHNIQUE</code></td><td>Method used for file/data extraction.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>OLLAMA_LLM</code></td><td>Endpoint or model name for Ollama LLM integration.</td><td>N/A</td></tr></tbody></table>
