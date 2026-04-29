---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/notification
---

# Notification

## Overview

The **Notification** component manages notification generation and delivery in UPP. It handles:

* Email templates and email attachments
* Bell notifications (in-app notifications)
* Notification logic for system events such as deal updates and transaction updates

Before the system sends an email, the Notification component prepares the email subject and body using the configured templates.

## Environment Variables for the Notification component

The following environment variables are available for the Notification component:

<table><thead><tr><th width="378">Environment Variable</th><th width="266">Description</th><th width="141.33331298828125">Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DEFAULT_TEMPLATE</code></td><td>Default template ID or name for notifications.</td><td>N/A</td></tr><tr><td><code>FILE_PASSWORD_PROTECTED</code></td><td>Boolean indicating if files are password protected.</td><td>N/A</td></tr><tr><td><code>FILENAME_VALUE_FROM_EXECUTION</code></td><td>Flag to derive filename from execution data.</td><td>refId'</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IL_SMTP_HOST</code></td><td>Host for IL SMTP (Mail) service.</td><td>e.get('smtp')</td></tr><tr><td><code>IL_SMTP_PATH</code></td><td>Path for IL SMTP (Mail) service.</td><td>baseURL + '/send/mail')</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>INSTRUCTION_NOTFICATION_ATTACHMENT_PREFIX</code></td><td>Prefix for instruction notification attachments.</td><td>UPP'</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>MAIL_RETRY</code></td><td>Number of retries for mail operations.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NATS_CLUSTER_NAME</code></td><td>Cluster Name for NATS.</td><td>N/A</td></tr><tr><td><code>NATS_HOST</code></td><td>URL of the NATS server.</td><td>N/A</td></tr><tr><td><code>NATS_PASS</code></td><td>Password for NATS authentication.</td><td>N/A</td></tr><tr><td><code>NATS_RECONN_ATTEMPTS</code></td><td>Number of reconnection attempts for NATS.</td><td>N/A</td></tr><tr><td><code>NATS_RECONN_TIMEWAIT</code></td><td>Time to wait between NATS reconnection attempts.</td><td>N/A</td></tr><tr><td><code>NATS_USER</code></td><td>Username for NATS authentication.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>NOTIFICATION_BELL_TTL_SECONDS</code></td><td>Time-to-live in seconds for notification bell items.</td><td>86400')</td></tr><tr><td><code>NOTIFICATION_DATE_TIMEZONE</code></td><td>Timezone used for notification dates.</td><td>N/A</td></tr><tr><td><code>NOTIFICATION_INSTRUCTION_TTL</code></td><td>Time-to-live for instruction notifications.</td><td>86400')</td></tr><tr><td><code>NOTIFICATION_WEBHOOK_BATCH_SIZE</code></td><td>Batch size for notification webhooks.</td><td>3</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PDF_ORIENTATION</code></td><td>Orientation for generated PDFs (portrait/landscape).</td><td>landscape'</td></tr><tr><td><code>PENDING_BATCH_SIZE</code></td><td>Batch size for processing pending items.</td><td>300</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>REPORT_DOWNLOAD_TIMEOUT_MILLISECONDS</code></td><td>Timeout in milliseconds for report downloads.</td><td>1200000</td></tr><tr><td><code>SEND_PDF_ATTACHMENT_AS_TXT</code></td><td>Boolean to send PDF attachments as text (base64).</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen'</td></tr><tr><td><code>PDF_MARGIN</code></td><td>Margin size for generated PDF documents</td><td>0.5in</td></tr><tr><td><code>PDF_PAGE_SIZE</code></td><td>Page size for generated PDF documents</td><td>A3</td></tr></tbody></table>
