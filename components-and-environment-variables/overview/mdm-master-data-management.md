---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/mdm-master-data-management
---

# MDM—Master Data Management

## Overview

The MDM component manages the master data used across the system.

MDM handles configuration data such as master data and master parties. (User management is handled by the IDAM component.)

#### Deployment dependency

MDM is a prerequisite for most components. To ensure a successful deployment, deploy the MDM component first. Components (except BFF) depend on MDM being available in the environment.

## Environment Variables for the MDM component

The following environment variables are available for the MDM component:

<table><thead><tr><th width="332.66668701171875">Environment Variable</th><th width="319.611083984375">Description</th><th width="144.8887939453125">Sample value</th></tr></thead><tbody><tr><td><code>API_RESPONSE_TIME_THRESHOLD_MS</code></td><td>Threshold in milliseconds for tracking API response time alerts</td><td>5000</td></tr><tr><td><code>CBS_API_BATCH_SIZE</code></td><td>Batch size for calls to the Core Banking System API</td><td>25</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD)</td><td>N/A</td></tr><tr><td><code>DATABASE_IDENTIFIER</code></td><td>Identifier for the specific database instance used</td><td>MONGO_DB'</td></tr><tr><td><code>DEAL_PARTY_STATUS_CHANGE_CRON_SEC</code></td><td>Interval in seconds for checking deal party status changes</td><td>1800</td></tr><tr><td><code>DEAL_PARTY_STATUSES</code></td><td>Comma-separated list of valid deal party statuses</td><td>Active,Inactive</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_HOST</code></td><td>Host for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_ACCOUNTS_PATH</code></td><td>Path for IL Accounts service.</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_BULK_HOST</code></td><td>Host for IL Bulk Validation service</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_BULK_PATH</code></td><td>Path for IL Bulk Validation service.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info)</td><td>debug</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production)</td><td>production</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PAYMENT_STATIC_DATA_COLLECTION_NAME</code></td><td>Collection name for payment static data</td><td>mdm.paymentProfile.staticData'</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running</td><td>N/A</td></tr><tr><td><code>VALIDATE_PAYMENT_SYSTEM_USING_IL</code></td><td>Boolean to validate payment system using IL</td><td>N/A</td></tr><tr><td><code>VALIDATE_VA_USING_IL</code></td><td>Boolean to validate Virtual Accounts using IL</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application</td><td>appveen</td></tr><tr><td><code>AUTO_PARTICIPANT_ID_PREFIX</code></td><td>Prefix used for auto-generated participant IDs</td><td>PARTY</td></tr><tr><td><code>EXECUTION_MODIFY_BUFFER_MINUTES</code></td><td>Buffer time in minutes required before an execution's scheduled time to allow modification/amendment</td><td>5</td></tr><tr><td><code>DAYS_PRIOR_DEAL_EXPIRY</code></td><td>Number of days prior to deal expiry used for internal logic</td><td>15</td></tr><tr><td><code>ENABLE_PARTY_PREVALIDATION</code></td><td>Boolean flag to enable pre-validation checks for parties</td><td>false</td></tr><tr><td><code>ENABLE_PARTY_PREVALIDATION_BATCH</code></td><td>Batch size for party pre-validation processing</td><td>10</td></tr><tr><td><code>PARTY_PREVALIDATION_PROJECTIONS</code></td><td>Comma-separated list of field projections to use during party pre-validation</td><td>'contact', 'account', 'dealBasic'</td></tr></tbody></table>
