---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/report
---

# Report

## Overview

The **Report** component manages all report configurations in UPP. It controls how the system maps fields and determines which data to fetch when you run a report.

When you access a report in the application, the system sends an API request to the **Report** component to retrieve the configured report data.

If you download a report, the system uses the **DMS** for file download. However, the report content is still fetched and prepared by the **Report** component before the download completes.

## Environment Variables for the Report component

The following environment variables are available for the Report component:

<table><thead><tr><th width="370.75">Environment Variable</th><th width="359">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>ADF_DATA_TIMEOUT</code></td><td>Timeout in seconds for ADF data operations.</td><td>300000</td></tr><tr><td><code>CONSUME_ONLY_ONCE</code></td><td>Flag to ensure messages or jobs are consumed only once.</td><td>FALSE</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>DATABASE_IDENTIFIER</code></td><td>Identifier for the specific database instance used.</td><td>MONGO_DB'</td></tr><tr><td><code>DOMAIN_NAME</code></td><td>The domain name of the application.</td><td></td></tr><tr><td><code>EXTERNAL_MONGO_URL</code></td><td>Connection string for an external MongoDB instance.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>JOB_SWEEP_TIME_MIN</code></td><td>Time interval in minutes for job sweeping.</td><td>60</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>MASK_CHARACTER</code></td><td>Character used for masking sensitive data.</td><td>N/A</td></tr><tr><td><code>MAX_NUMBER_OF_JOBS</code></td><td>Maximum number of concurrent jobs.</td><td>10</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>NFS_MOUNT_PATH</code></td><td>System path where NFS is mounted.</td><td>/tmp/'</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>REPORT_COUNT_TIMEOUT_SEC</code></td><td>Timeout in seconds for counting report records.</td><td>30000</td></tr><tr><td><code>REPORT_DATA_TIMEOUT_SEC</code></td><td>Timeout in seconds for fetching report data.</td><td>5000</td></tr><tr><td><code>REPORT_DATE_FORMAT</code></td><td>Format string for dates in reports.</td><td>YYYY/MM/DD HH:mm:ss'</td></tr><tr><td><code>REPORT_DEFAULT_TIME_ZONE</code></td><td>Default time zone for reports.</td><td>UTC'</td></tr><tr><td><code>REPORT_MAX_ROWS_EXPORT</code></td><td>Maximum number of rows allowed in report exports.</td><td>N/A</td></tr><tr><td><code>REPORT_TTL_IN_MIN</code></td><td>Time-to-live in minutes for generated reports.</td><td>10</td></tr><tr><td><code>TRANSACTION_VIEW_AGGREGATE_QUERY_ENABLED</code></td><td>Boolean to enable aggregate queries for transaction views.</td><td>N/A</td></tr><tr><td><code>USER_SET_LIMIT</code></td><td>User-defined limit configuration.</td><td>20</td></tr><tr><td><code>WHITELIST_EMAIL_DOMAINS</code></td><td>List of whitelisted email domains.</td><td>[]</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr><tr><td><code>DISABLE_TIMEZONE_IN_DOWNLOAD_REPORT</code></td><td>Boolean flag to disable timezone adjustments in download reports</td><td>false</td></tr></tbody></table>
