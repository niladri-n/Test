---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/workflow
---

# Workflow

## Overview

The **Workflows** component manages structured approval processes before any data operation is executed in the system.

You use the Workflows component to:

* Enforce controlled data changes through formal approval routes
* Define approval sequences for different business scenarios
* Prevent unauthorized or premature data modifications

When a record requires approval, the Workflows component routes it through the configured approval chain. The record is saved and becomes effective **only after all required approvers complete their actions**.

The Workflows component supports **multi-level approvals**, allowing organizations to implement role-based or hierarchical review processes that align with internal governance policies.

This component does not perform business execution itself. It acts as a **governance and control layer** that ensures data changes follow the required authorization process before moving to downstream processing.

## Environment Variables for the Workflow component

The following environment variables are available for the Workflow component:

<table><thead><tr><th width="225.25">Environment Variable</th><th width="366">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>BPMN_API_KEY</code></td><td>API Key for accessing the BPMN engine.</td><td>12345</td></tr><tr><td><code>BPMN_DEFINITIONS_PATH</code></td><td>File path to BPMN process definitions.</td><td>./api/processes/</td></tr><tr><td><code>BPMN_PRECISION</code></td><td>Precision setting for BPMN execution metrics.</td><td>3000</td></tr><tr><td><code>ENABLE_BPMN_SERVER_LOGS</code></td><td>Boolean to enable/disable BPMN server logging.</td><td>FALSE</td></tr><tr><td><code>EXECUTION_DATABASE</code></td><td>MongoDB database name for execution data.</td><td>xcro6-db</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>MAX_FILE_UPLOAD_COUNT</code></td><td>Maximum number of files allowed in a single upload.</td><td>25</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>SENDGRID_API_KEY</code></td><td>API Key for SendGrid email service.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr><tr><td><code>BPMN_INSTANCE_COLLECTION</code></td><td>MongoDB collection name for storing BPMN instances</td><td>wf_instances</td></tr><tr><td><code>BPMN_INSTANCE_SAVE_LOGS</code></td><td>Boolean flag to enable saving of BPMN instance logs</td><td>false</td></tr><tr><td><code>BPMN_INSTANCE_SAVE_SOURCE</code></td><td>Boolean flag to enable saving of the BPMN execution source/state</td><td>false</td></tr><tr><td><code>WF_INVOKE_BATCH_SIZE</code></td><td>Batch size for processing workflow invocations</td><td>100</td></tr><tr><td><code>WF_RESTRICTED_ACTIONS</code></td><td>Comma-separated list of actions that are restricted/controlled in the workflow</td><td>'reject', 'approve', 'submit'</td></tr></tbody></table>
