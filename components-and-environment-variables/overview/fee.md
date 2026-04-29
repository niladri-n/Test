# Fee

## Overview

The **Fee** component is responsible for processing **fee-related executions** within the system.

Functionally, the Fee component is similar to the Payment component. The key difference is that it handles **only fee executions** and does not process general payment transactions.

You use the Fee component to:

* Identify instructions that generate fees
* Pick up and execute fee-specific processing flows
* Ensure fees are executed independently of payment executions

The Fee component operates on the same execution principles as payments but applies them exclusively to fee-related scenarios.

## Environment Variables for the Fee component

The following environment variables are available for the Fee component:

<table><thead><tr><th width="294.25">Environment Variable</th><th width="467">Description</th><th width="426">Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DECIMAL_POINT_LIMIT</code></td><td>Maximum number of decimal places allowed for amounts.</td><td>N/A</td></tr><tr><td><code>EXECUTION_COLLECTION</code></td><td>MongoDB collection name for execution data.</td><td>N/A</td></tr><tr><td><code>EXECUTION_DATABASE</code></td><td>MongoDB database name for execution data.</td><td>N/A</td></tr><tr><td><code>FEE_BATCH_INTIMATE_IL</code></td><td>URL or path to intimate IL about fee batches.</td><td>N/A</td></tr><tr><td><code>FEE_CONSUMER_POLLING_WINDOW_SEC</code></td><td>Polling window in seconds for fee consumers.</td><td>N/A</td></tr><tr><td><code>FEE_STAGGING_TTL</code></td><td>Time-to-live for fee staging records.</td><td>N/A</td></tr><tr><td><code>FEE_STAGING_MAX_STALENESS</code></td><td>Max staleness allowed for fee staging records.</td><td>N/A</td></tr><tr><td><code>FEE_STAGING_STATUS_CHECK_WINDOW</code></td><td>Window size for checking fee staging status.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_HOST</code></td><td>Host for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_PATH</code></td><td>Path for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_PAYMENT_HOST</code></td><td>Host for IL Payment service.</td><td>N/A</td></tr><tr><td><code>IL_PAYMENT_PATH</code></td><td>Path for IL Payment service.</td><td>N/A</td></tr><tr><td><code>IL_SM_PATH</code></td><td>Path for IL SM service.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>N/A</td></tr><tr><td><code>MAILBOX_SECRET_KEY</code></td><td>Secret key for mailbox encryption/access.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>NATS_CLUSTER_ID</code></td><td>Cluster ID for NATS streaming.</td><td>N/A</td></tr><tr><td><code>NATS_HOST</code></td><td>URL of the NATS server.</td><td>N/A</td></tr><tr><td><code>SCHD_POLLER_SEC</code></td><td>Polling interval in seconds for scheduler.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>N/A</td></tr></tbody></table>
