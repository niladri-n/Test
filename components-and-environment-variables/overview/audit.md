---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/audit
---

# Audit

## Overview

The **Audit** component records a tamper-resistant history of critical actions and events across the platform. It helps you track who did what, when, and from where, along with the outcome. Banks use audit records to support compliance, investigations, and operational troubleshooting.

Audit logging is different from application logs. Application logs help engineering teams debug technical issues, while audit records provide an operational and compliance-grade trail for business and security events.

Audit helps you:

* Prove compliance with internal controls and regulatory expectations
* Trace operational changes that affect customer balances or workflows
* Investigate incidents and resolve disputes faster
* Detect suspicious activity and unauthorized access
* Support maker-checker workflows and approval traceability

## Environment Variables for the Audit component

The following environment variables are available for the Audit component:

<table data-full-width="false"><thead><tr><th width="223.6943359375">Environment Variable</th><th width="318.4444580078125">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD)</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info)</td><td>debug</td></tr><tr><td><code>MONGO_AUDIT_URL</code></td><td>Connection URL for the Audit MongoDB</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production)</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application</td><td>appveen</td></tr></tbody></table>
