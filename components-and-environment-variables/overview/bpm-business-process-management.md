---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/bpm-business-process-management
---

# BPM—Business Process Management

## Overview

**BPM** manages **maker-checker workflows** in the system. It ensures that transactions follow the required approval process and that only authorized users can perform maker or checker actions.

For example, when a maker creates a deal, BPM ensures:

* Only the maker can submit the deal.
* Other users cannot edit the same deal at the same time.
* Only a checker with the required access can approve the deal.
* The system marks the deal as live only after approval.

Use BPM configuration to control how maker-checker processes run across the product.

## Environment Variables for the BPM component

The following environment variables are available for the BPM component:

<table><thead><tr><th width="305.22222900390625">Environment Variable</th><th width="358">Description</th><th width="371">Sample value</th></tr></thead><tbody><tr><td><code>CREDITOR_PARTICIPANT_LOOK_UP_KEYS</code></td><td>Keys used to lookup creditor participants.</td><td>beneficiaryCountry,beneficiaryCurrency,acctResolutionKey</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>ENABLE_DEFAULT_NARRATION</code></td><td>Boolean to enable default narration generation.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr></tbody></table>
