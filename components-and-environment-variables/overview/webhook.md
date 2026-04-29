---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/webhook
---

# Webhook

## Overview

The **Webhook** component supports webhook execution when webhook configurations exist for specific API endpoints. A webhook configuration defines:

* The incoming endpoint (called from the UI)
* The remote API to be invoked (a full URL including domain and path)
* The webhook type and behavior

### How Webhooks Work in the Platform

1. The UI calls an API endpoint (for example, `/api/v1/states`).
2. The Web component checks whether a webhook is configured for that endpoint.
3. If a webhook exists, the Web component forwards the request to the Webhook component.
4. The Webhook component identifies the webhook type and triggers the configured remote API.

## Webhook Types

The platform supports two webhook types:

### Post-facto (asynchronous)

* Works as a fire-and-forget call.
* The system does not wait for the remote API response.
* The original flow continues without delay.

### Intrusive (synchronous)

* Works as a blocking call.
* The system waits for the remote API to complete.
* The original flow continues only after receiving the response.

## Relationship Between Web and Webhook Components

The Web component and Webhook component work together as follows:

* The **Web** component routes UI requests and checks for webhook configurations.
* The **Webhook** component executes the configured webhook logic and calls the remote API.
* This behavior applies across components wherever webhook configurations are enabled.

## Environment Variables for the Webhook component

The following environment variables are available for the Webhook component:

<table><thead><tr><th width="229">Environment Variable</th><th width="348.60003662109375">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>REMOTE_TIMER</code></td><td>Timer setting for remote operations.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen'</td></tr><tr><td><code>IL_GENERIC_SERVICE_HOST</code></td><td>Host URL for the generic integration layer service</td><td>empty string</td></tr></tbody></table>
