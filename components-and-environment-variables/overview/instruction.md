---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/instruction
---

# Instruction

## Overview

The **Instruction** component manages the **creation, maintenance, and lifecycle of instructions** within the system.

You use the Instruction component to:

* Create instructions that define what needs to be executed
* Store instruction details and execution parameters
* Manage instruction state transitions throughout their lifecycle

The Instruction component acts as the **central control layer** for execution flows. It prepares instructions that are later picked up by scheduling and execution components. It also handles updates, staging, and tracking of instructions as they move through the system.

The Instruction component does not perform transaction execution itself. It defines and governs **what should be executed and under what conditions**.

## Environment Variables for the Instruction component

The following environment variables are available for the Instruction component:

<table><thead><tr><th width="359">Environment Variable</th><th width="305">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>BATCH_BOOKING_INTIMATION_PATH</code></td><td>API path for notifying about batch booking status.</td><td>N/A</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DEPEDENCY_WAIT_MINUTE</code></td><td>Time in minutes to wait for dependencies.</td><td>N/A</td></tr><tr><td><code>ENV</code></td><td>The current deployment environment (e.g., DEV, UAT, PROD).</td><td>N/A</td></tr><tr><td><code>EXECUTION_ADHOC_CREATE_WORKITEM</code></td><td>Boolean to enable adhoc workitem creation during execution.</td><td>N/A</td></tr><tr><td><code>EXECUTION_DATABASE</code></td><td>MongoDB database name for execution data.</td><td>N/A</td></tr><tr><td><code>EXECUTION_ID_PREFIX</code></td><td>Prefix for execution IDs.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>HTTP_TIMEOUT</code></td><td>Timeout for HTTP requests.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_HOST</code></td><td>Host for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_PATH</code></td><td>Path for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_PAYMENT_HOST</code></td><td>Host for IL Payment service.</td><td>N/A</td></tr><tr><td><code>IL_PAYMENT_PATH</code></td><td>Path for IL Payment service.</td><td>N/A</td></tr><tr><td><code>IL_SM_PATH</code></td><td>Path for IL SM service.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>INSTRUCTION_CONSUMER_POLLING_WINDOW_SEC</code></td><td>Polling window in seconds for instruction consumers.</td><td>N/A</td></tr><tr><td><code>INSTRUCTION_MONGO_UPDATE_BATCH_SIZE</code></td><td>Batch size for instruction updates in MongoDB.</td><td>N/A</td></tr><tr><td><code>INSTRUCTION_STAGGING_TTL</code></td><td>Time-to-live for staging instructions.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>N/A</td></tr><tr><td><code>MAX_CONNECTION_IDLE_SECOND</code></td><td>Max idle time in seconds for DB connections.</td><td>N/A</td></tr><tr><td><code>MAX_CONNECTION_POOL_SIZE</code></td><td>Max size of the DB connection pool.</td><td>N/A</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>PENDING_WAIT_HOUR</code></td><td>Wait time in hours for pending items.</td><td>N/A</td></tr><tr><td><code>RESCHD_WINDOW_OFFSET</code></td><td>Offset window for rescheduling.</td><td>N/A</td></tr><tr><td><code>SCHD_POLLER_SEC</code></td><td>Polling interval in seconds for scheduler.</td><td>N/A</td></tr><tr><td><code>SCHD_WINDOW_OFFSET</code></td><td>Offset window for scheduling.</td><td>N/A</td></tr><tr><td><code>TOLERANCE_LIMIT_MINUTES</code></td><td>Tolerance limit in minutes for timing validations.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>N/A</td></tr><tr><td><code>ALLOW_ACSP_TO_RJCT</code></td><td>Allows a transaction in 'Accepted Settlement Pending' (ACSP) status to be transitioned to 'Rejected' (RJCT) status</td><td>N/A</td></tr><tr><td><code>LQM_HOST</code></td><td>Host URL for the Liquidity Management (LQM) service</td><td>N/A</td></tr><tr><td><code>LQM_SWEEP_IN_EVENT_PATH</code></td><td>API path for the Liquidity Management (LQM) 'sweep in event' service</td><td>N/A</td></tr></tbody></table>
