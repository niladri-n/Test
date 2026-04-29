---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/web
---

# Web

## Overview

The **Web** component acts as an intermediary between the UI and backend services. When a user performs an action in the UI (for example, selecting a menu option or clicking **Next**), the request reaches the **Web** component first. The Web component then routes the request to the appropriate backend service.

## Key Responsibilities

**1) Request routing (UI to backend)**

The Web component receives requests from the UI and forwards them to the relevant backend component (for example, Deal). This routing ensures that UI actions follow the correct backend processing flow.

**2) Proxy mechanism for external endpoints**

The Web component also acts as a **proxy** for external systems that are not deployed as internal components.

**Example:** Core Banking System (CBS) API\
If the UI calls an endpoint, the platform may not have a CBS component internally. In such cases, the Web component uses environment variables (such as host and path values) to map the internal route to the bank’s external CBS endpoint.

This allows the platform to redirect requests to the configured external domain and endpoint.

## Environment Variables for the Web component

The following environment variables are available for the Web component:

<table><thead><tr><th width="354.0001220703125">Environment Variable</th><th width="428.6666259765625">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>CACHE_CLUSTER</code></td><td>Name or identifier of the Redis cache cluster.</td><td>N/A</td></tr><tr><td><code>CACHE_HOST</code></td><td>Hostname of the Redis cache server.</td><td>N/A</td></tr><tr><td><code>CACHE_PORT</code></td><td>Port number of the Redis cache server.</td><td>N/A</td></tr><tr><td><code>CUR_BRANCH_UI</code></td><td>The current git branch name for the UI.</td><td>N/A</td></tr><tr><td><code>CUR_BRANCH_WEB</code></td><td>The current git branch name for the Web component.</td><td>N/A</td></tr><tr><td><code>ECOMM_INIT_REQUEST_TIMEOUT_MILLISECONDS</code></td><td>Timeout in milliseconds for ecomm initiation requests.</td><td>600000</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_HOST</code></td><td>Host for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_PATH</code></td><td>Path for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_CUSTOMERS_HOST</code></td><td>Host for IL Customers service.</td><td>N/A</td></tr><tr><td><code>IL_CUSTOMERS_PATH</code></td><td>Path for IL Customers service.</td><td>N/A</td></tr><tr><td><code>IL_INTERNAL_PARTY_HOST</code></td><td>Host for IL Internal Party service.</td><td>N/A</td></tr><tr><td><code>IL_INTERNAL_PARTY_PATH</code></td><td>Path for IL Internal Party service.</td><td>N/A</td></tr><tr><td><code>IL_LOOKUP_HOST</code></td><td>Host for IL Lookup service.</td><td>N/A</td></tr><tr><td><code>IL_LOOKUP_PATH</code></td><td>Path for IL Lookup service.</td><td>N/A</td></tr><tr><td><code>IL_SIGNATURES_HOST</code></td><td>Host for IL Signatures service.</td><td>N/A</td></tr><tr><td><code>IL_SIGNATURES_PATH</code></td><td>Path for IL Signatures service.</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_HOST</code></td><td>Host for IL Validation service.</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_PATH</code></td><td>Path for IL Validation service.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>JWT_EXPIRY</code></td><td>Expiration time for JSON Web Tokens.</td><td>86400</td></tr><tr><td><code>JWT_KEY</code></td><td>The signing key for JSON Web Tokens.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>debug'</td></tr><tr><td><code>NODE_CONFIG_DIR</code></td><td>Directory containing Node.js configuration files.</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>REPORT_DOWNLOAD_TIMEOUT_MILLISECONDS</code></td><td>Timeout in milliseconds for report downloads.</td><td>600000</td></tr><tr><td><code>REQUEST_TIMEOUT_MILLISECONDS</code></td><td>Global timeout in milliseconds for requests.</td><td>600000</td></tr><tr><td><code>SUPERADMIN_MULTI_SESSION</code></td><td>Boolean to allow multiple sessions for superadmin.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr><tr><td><code>IL_CORE_PORTION_BALANCE_HOST</code></td><td>Host URL for the Internal Layer (IL) service that provides core portion balance</td><td>N/A</td></tr><tr><td><code>IL_CORE_PORTION_BALANCE_PATH</code></td><td>API path for the Internal Layer (IL) service to fetch core portion balance</td><td>N/A</td></tr><tr><td><code>WEBHOOK_INITIAL_LOAD_ATTEMPTS</code></td><td>Maximum number of attempts to load webhook data on startup</td><td>24</td></tr><tr><td><code>WEBHOOK_INITIAL_LOAD_INTERVAL_SECS</code></td><td>Interval in seconds between attempts to initially load webhook data</td><td>20</td></tr></tbody></table>
