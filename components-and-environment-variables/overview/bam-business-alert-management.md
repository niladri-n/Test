---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/bam-business-alert-management
---

# BAM—Business Alert Management

## Overview

**BAM** manages **alerts and operational notifications**. It detects irregular or important events in the system and sends notifications to administrators.

For example, if the system detects duplicate executions or other anomalies, BAM triggers an alert and notifies the relevant admin users through the notification mechanism.

Use BAM configuration to control which alerts are generated and how the system notifies administrators.

## Environment Variables for the BAM component

The following environment variables are available for the BAM component:

<table><thead><tr><th width="255.6666259765625">Environment Variable</th><th width="372.75">Description</th><th>Default value</th></tr></thead><tbody><tr><td><code>AVG_CRON_RUN_TIME</code></td><td>Average expected run time for cron jobs</td><td>1</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD)</td><td>N/A</td></tr><tr><td><code>GENERATE_SCHEDULES</code></td><td>Time or Cron expression to generate schedules</td><td>'</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info)</td><td>debug</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production)</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application</td><td>appveen</td></tr></tbody></table>
