---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/smtp
---

# SMTP

## Overview

The **SMTP** component handles notifications that are leaving the system. It sends emails (and SMS where applicable) through configured messaging endpoints.

In UPP, the SMTP component is used only for **email notifications**. It accepts the email content (body, subject, and attachments) from the application and forwards it to the configured messaging service (for example, an internal bank messaging service or an external integration). The messaging service then delivers the email to the intended recipients, such as bank customers or operations users.

You configure the SMTP component using environment variables that define the remote email service details (for example, host, port, and routing parameters).

## Environment Variables for the SMTP component

The following environment variables are available for the SMTP component:

<table><thead><tr><th width="264.5">Environment Variable</th><th width="320">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>SMTP_EMAIL</code></td><td>Email address for SMTP authentication.</td><td>N/A</td></tr><tr><td><code>SMTP_FROM_EMAIL</code></td><td>From email address for outgoing mails.</td><td>N/A</td></tr><tr><td><code>SMTP_HOST</code></td><td>Hostname of the SMTP server.</td><td>N/A</td></tr><tr><td><code>SMTP_PASSWD</code></td><td>Password for SMTP authentication.</td><td>N/A</td></tr><tr><td><code>SMTP_PORT</code></td><td>Port number of the SMTP server.</td><td>N/A</td></tr><tr><td><code>SMTP_SECURE_AUTH</code></td><td>Boolean to enable secure SMTP authentication.</td><td>N/A</td></tr><tr><td><code>SMTP_SERVER_CERTIFICATE</code></td><td>Path to SMTP server certificate.</td><td>N/A</td></tr><tr><td><code>SMTP_TLS_REJECT_UNAUTHORIZED</code></td><td>Boolean to reject unauthorized TLS connections for SMTP.</td><td>N/A</td></tr><tr><td><code>SMTP_TLS_REQUIRE</code></td><td>Boolean to require TLS for SMTP.</td><td>N/A</td></tr></tbody></table>
