---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/payment
---

# Payment

## Overview

The **Payment** component is the core processing component in UPP. It picks up transactions, validates them, and executes payments.

During execution, the Payment component communicates with the bank’s **CBS** (Core Banking System), to submit transactions and receive execution responses. Based on the CBS response, the system updates the transaction status (for example, executed or rejected).

The Payment component processes the following transaction types:

* Ad hoc conventional transactions
* Scheduled conventional transactions

{% hint style="info" %}
**Note:**\
The Payment component does not pick up fee transactions. The system processes fees through a separate component.
{% endhint %}

## Environment Variables for the Payment component

The following environment variables are available for the Payment component:

<table><thead><tr><th width="401">Environment Variable</th><th width="430">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>APP_NAME</code></td><td>Name of the application.</td><td>N/A</td></tr><tr><td><code>CLIENT_LOG_MAP_IDENTIFIER</code></td><td>Identifier used to map client logs.</td><td>DEFAULT'</td></tr><tr><td><code>COUNTRY_CODE</code></td><td>Default two-letter country code.</td><td>N/A</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DATE_TIME_FORMAT_NODE</code></td><td>Date and time format string for Node.js application.</td><td>N/A</td></tr><tr><td><code>DIY_NAMESPACE</code></td><td>Kubernetes namespace for DIY components.</td><td>N/A</td></tr><tr><td><code>ECOMM_BULKUPLOAD_RESPONSE_REPORT_NAME</code></td><td>Name of the report for e-commerce bulk uploads.</td><td>N/A</td></tr><tr><td><code>ECOMM_BULKUPLOAD_RESPONSE_REPORT_PIPELINE</code></td><td>Pipeline name for e-commerce bulk upload reports.</td><td>N/A</td></tr><tr><td><code>ECOMM_BULKUPLOAD_RESPONSE_REPORT_SELECT</code></td><td>Fields to select for e-commerce bulk upload reports.</td><td>N/A</td></tr><tr><td><code>ECOMM_INIT_JOB_EXECUTION_SEC</code></td><td>Interval in seconds for ecomm initiation job execution.</td><td>5')</td></tr><tr><td><code>ECOMM_INIT_JOB_TTL_SECONDS</code></td><td>Time-to-live in seconds for ecomm initiation jobs.</td><td>86400')</td></tr><tr><td><code>ECOMM_INIT_STAGGING_TTL_SECONDS</code></td><td>Time-to-live in seconds for staging ecomm initiations.</td><td>86400')</td></tr><tr><td><code>ECOMM_STAGE_UPDATE_INCASE_OF_FAILURE_MINUTES</code></td><td>Minutes to retry ecomm stage update on failure.</td><td>10')</td></tr><tr><td><code>ENABLE_DEFAULT_NARRATION</code></td><td>Boolean to enable default narration generation.</td><td>N/A</td></tr><tr><td><code>ENABLE_DEFAULTS</code></td><td>Boolean to enable default configurations.</td><td>N/A</td></tr><tr><td><code>EXECUTION_ID_PREFIX</code></td><td>Prefix for execution IDs.</td><td>XCRO'</td></tr><tr><td><code>EXPIRE</code></td><td>Expiration time setting.</td><td>new Date("3000-12-31")</td></tr><tr><td><code>FDT_COUNTER_COLLECTION_NAME</code></td><td>Collection name for FDT counters.</td><td>N/A</td></tr><tr><td><code>FDT_ID_PREFIX</code></td><td>Prefix for FDT IDs.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_BULK_HOST</code></td><td>Host for IL Bulk Validation service.</td><td>N/A</td></tr><tr><td><code>IL_VALIDATE_BULK_PATH</code></td><td>Path for IL Bulk Validation service.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_FORMAT</code></td><td>Format of the logs (e.g., json, text).</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>debug'</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>REQUESTED_EXECUTION_DEFAULT_PLUS_MINUTES</code></td><td>Default minutes added to requested execution time.</td><td>5</td></tr><tr><td><code>SCHEDULE_CREATION_WEEKS</code></td><td>Number of weeks in advance to create schedules.</td><td>12</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr><tr><td><code>ENABLE_PARTICIPANT_PAYMENT_ENRICHMENT</code></td><td>Boolean flag to enable enrichment of participant payment data</td><td>false</td></tr><tr><td><code>VALIDATE_PAYMENT_SYSTEM_USING_IL</code></td><td>Boolean flag to enable payment system validation using IL</td><td>false</td></tr></tbody></table>
