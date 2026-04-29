---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/dms-document-management-service
---

# DMS—Document Management Service

## Overview

DMS manages file-related operations in the platform. It integrates with MongoDB GridFS to store and retrieve large files that cannot be stored as normal MongoDB records.

MongoDB documents have a size limit (for example, a single record cannot exceed 16 MB). When files exceed this limit (such as images, Excel files, or other large documents), the system stores them in GridFS.

DMS handles:

* File uploads and downloads
* Storage and retrieval through GridFS
* File link generation and reference mapping used by other components during download operations
* Excel file creation (where applicable)

**Typical usage**

* Any file upload request goes through DMS
* Any file download request goes through DMS

## Environment Variables for the DMS component

The following environment variables are available for the DMS component:

<table><thead><tr><th width="433.4444580078125">Environment Variable</th><th width="356.5">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>APP_PORT</code></td><td>Port number on which the application listens.</td><td>N/A</td></tr><tr><td><code>BULK_SELECT_TRANSACTION_ADDITIONAL_KEYS</code></td><td>Additional keys to select when verifying bulk transactions.</td><td>[]</td></tr><tr><td><code>CBS_TIMEOUT_MILLISECONDS</code></td><td>Timeout in milliseconds for CBS API requests.</td><td>120000</td></tr><tr><td><code>CREDITOR_PARTICIPANT_LOOK_UP_KEYS</code></td><td>Keys used to lookup creditor participants.</td><td>N/A</td></tr><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD).</td><td>N/A</td></tr><tr><td><code>CUSTOM_DMS_URL</code></td><td>Base URL for the Custom Document Management System.</td><td>http://127.0.0.1:22004'</td></tr><tr><td><code>DATABASE_IDENTIFIER</code></td><td>Identifier for the specific database instance used.</td><td>MONGO_DB'</td></tr><tr><td><code>DB_HOST</code></td><td>Hostname of the database server.</td><td>N/A</td></tr><tr><td><code>DMS_ENVIRONMENT</code></td><td>Environment identifier for the Document Management System.</td><td>N/A</td></tr><tr><td><code>FILE_SIZE_LIMIT</code></td><td>Maximum allowed size for file uploads.</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod.</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info).</td><td>debug'</td></tr><tr><td><code>MASK_CHARACTER</code></td><td>Character used for masking sensitive data.</td><td>N/A</td></tr><tr><td><code>MINIMUM_AMOUNT</code></td><td>Minimum transaction amount allowed.</td><td>1</td></tr><tr><td><code>MONGO_URL</code></td><td>Connection URL for the main MongoDB.</td><td>N/A</td></tr><tr><td><code>MONGOOSE_DEBUG</code></td><td>Boolean to enable Mongoose debug output.</td><td>N/A</td></tr><tr><td><code>NFS_MOUNT_PATH_DMS</code></td><td>System path where DMS NFS is mounted.</td><td>/tmp/'</td></tr><tr><td><code>NODE_CONFIG_DIR</code></td><td>Directory containing Node.js configuration files.</td><td>N/A</td></tr><tr><td><code>NODE_ENV</code></td><td>The Node.js environment (e.g., development, production).</td><td>N/A</td></tr><tr><td><code>PARTICIPANT_LOOK_UP_KEYS</code></td><td>Keys used to lookup participants.</td><td>N/A</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Maximum allowed size for the request payload.</td><td>(100 * 1024 * 1024)</td></tr><tr><td><code>PERFORM_ADHOC_DUPLICATE_TRANSACTION_CHECK</code></td><td>Boolean to check for duplicate adhoc transactions.</td><td>N/A</td></tr><tr><td><code>PORT</code></td><td>Port number on which the service is running.</td><td>N/A</td></tr><tr><td><code>PREVENT_DOUBLE_EXTENSION_FILE_UPLOADS</code></td><td>Boolean to prevent uploading files with double extensions.</td><td>false) : true</td></tr><tr><td><code>REPORT_DOCUMENTS_EXPIRATION_IN_SECONDS</code></td><td>Expiration time in seconds for report documents.</td><td>7200</td></tr><tr><td><code>REPORT_DOWNLOAD_TIMEOUT_MILLISECONDS</code></td><td>Timeout in milliseconds for report downloads.</td><td>600000</td></tr><tr><td><code>TRANSFORM_ECOMM_INSTRUCTION_BULK_UPLOAD_USING_IL</code></td><td>Boolean to use IL for transforming ecomm instruction bulk uploads.</td><td>N/A</td></tr><tr><td><code>TRANSFORM_INSTRUCTION_BULK_UPLOAD_USING_IL</code></td><td>Boolean to use IL for transforming instruction bulk uploads.</td><td>N/A</td></tr><tr><td><code>TRANSFORM_SI_BULK_UPLOAD_USING_IL</code></td><td>Boolean to use IL for transforming SI bulk uploads.</td><td>N/A</td></tr><tr><td><code>VALIDATE_CUSTOMER_REFERENCE</code></td><td>Boolean to validate customer reference fields.</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application.</td><td>appveen</td></tr><tr><td><code>COLOUR_CODE_CONDITIONAL</code></td><td>Hex color code used to highlight conditional fields in bulk upload templates</td><td>FFFFA500</td></tr><tr><td><code>COLOUR_CODE_MANDATORY</code></td><td>Hex color code used to highlight mandatory fields in bulk upload templates</td><td>FFFFFF00</td></tr><tr><td><code>COLOUR_CODE_OPTIONAL</code></td><td>Hex color code used to highlight optional fields in bulk upload templates</td><td>FF90EE90</td></tr><tr><td><code>ENABLE_DEFAULTS</code></td><td>Boolean flag to enable default settings or configurations</td><td>false</td></tr><tr><td><code>INSTRUCTION_BULK_UPLOAD_LIMIT</code></td><td>Maximum number of instructions allowed in a single bulk upload file</td><td>3000</td></tr></tbody></table>
