---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/mailbox
---

# Mailbox

## Overview

The **Mailbox** component fetches emails from a configured mailbox and displays them in UPP's Mailbox section. You configure the mailbox connection details in the system configuration. The component then uses those settings to connect to the mailbox and retrieve emails.

Typical configuration inputs include the mail server host, port, mailbox username, and password.

## Environment Variables for the Mailbox component

The following environment variables are available for the Mailbox component:

<table><thead><tr><th width="281.5">Environment Variable</th><th width="328">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DATABASE_IDENTIFIER</code></td><td>Identifier for the specific database instance used.</td><td>MONGO_DB'</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>debug'</td></tr><tr><td><code>MAIL_BATCH_SIZE</code></td><td>Number of emails to process in a batch.</td><td>1</td></tr><tr><td><code>MAIL_FETCH_COUNT</code></td><td>Number of emails to fetch in one cycle.</td><td>100</td></tr><tr><td><code>MAIL_FETCH_DURATION</code></td><td>Duration configuration for mail fetch cycle.</td><td>7</td></tr><tr><td><code>MAIL_FETCH_SLEEP_INTERVAL_SECS</code></td><td>Sleep interval in seconds between mail fetches.</td><td>5</td></tr><tr><td><code>MAIL_FETCH_SORT_ORDER_ASC</code></td><td>Boolean to sort fetched mails in ascending order.</td><td>false) : false</td></tr><tr><td><code>MAIL_OPEN_SESSION_TTL_SEC</code></td><td>Time-to-live in seconds for open mail sessions.</td><td>N/A</td></tr><tr><td><code>MAIL_PROTOCOL</code></td><td>Protocol used for mail (e.g., imap).</td><td></td></tr><tr><td><code>MAILBOX_AUTH_TYPE</code></td><td>Authentication type for mailbox (e.g., BASIC, OAUTH).</td><td>BASIC_AUTHENTICATION</td></tr><tr><td><code>MAILBOX_CERTIFICATE_PATH</code></td><td>Path to the mailbox certificate file.</td><td></td></tr><tr><td><code>MAILBOX_SECRET_KEY</code></td><td>Secret key for mailbox encryption/access.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>TRUSTED_EMAIL_DOMAINS</code></td><td>Comma-separated list of trusted email domains.</td><td></td></tr><tr><td><code>UNATTENDED_MAIL_DURATION</code></td><td>Duration setting for unattended mail.</td><td>24</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen'</td></tr></tbody></table>
