---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview/common-environment-variables
---

# Common Environment variables

## Overview

This section lists **environment variables that recur across multiple components** in the platform. These variables support deployment, runtime behavior, logging, and connectivity.

{% hint style="info" %}
**Note:** Common environment variables are not guaranteed to be present in every component. Always refer to the component-specific section for the authoritative list applicable to a given deployment.
{% endhint %}

## Platform and Deployment Variables

These variables are commonly used for deployment identification and runtime context.

<table><thead><tr><th width="275.66668701171875">Environment variable</th><th>Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>Identifies the source branch associated with the deployment.</td><td>Not set</td></tr><tr><td><code>HOSTNAME</code></td><td>Host or pod name assigned by the runtime environment.</td><td>Auto-generated</td></tr><tr><td><code>IMAGE_TAG</code></td><td>Identifies the container image version deployed for the component.</td><td>Not set</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes namespace used for deployment scoping.</td><td>Not set</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>Kubernetes service host injected by the cluster.</td><td>Auto-generated</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>Kubernetes service port injected by the cluster.</td><td>Auto-generated</td></tr><tr><td><code>INSTRUCTION_BULK_UPLOAD_LIMIT</code></td><td>Maximum number of instructions allowed in a bulk upload</td><td>3000</td></tr><tr><td><code>AUTO_PARTICIPANT_ID_PREFIX</code></td><td>Prefix used for auto-generated participant IDs</td><td>PARTY</td></tr><tr><td><code>DAYS_PRIOR_DEAL_EXPIRY</code></td><td>Number of days prior to deal expiry used for internal logic</td><td>15</td></tr></tbody></table>

{% hint style="info" %}
**Note:**\
Kubernetes-injected variables are read-only and must not be modified.
{% endhint %}

## Logging and Runtime Behavior

These variables control logging and runtime execution behavior across multiple components.

<table><thead><tr><th width="319.22216796875">Environment variable</th><th width="285.111083984375">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>LOG_LEVEL</code></td><td>Controls the verbosity of application logs.</td><td>Component-defined</td></tr><tr><td><code>NODE_ENV</code></td><td>Defines the runtime environment mode for Node.js components (for example, production).</td><td>Component-defined</td></tr><tr><td><code>ENABLE_ADVANCE_OPTIONS_TRANSACTION</code></td><td>Boolean flag to enable advanced options in transaction instructions</td><td>false</td></tr><tr><td><code>EXECUTION_MODIFY_BUFFER_MINUTES</code></td><td>Buffer time in minutes required before an execution's scheduled time to allow modification/cancellation</td><td>5</td></tr><tr><td><code>SCHEDULED_TIME_BUFFER_IN_MINS</code></td><td>Buffer time in minutes used for scheduled operations</td><td>5</td></tr><tr><td><code>ENABLE_PARTY_PREVALIDATION</code></td><td>Boolean flag to enable pre-validation checks for parties</td><td>false</td></tr><tr><td><code>VALIDATE_REQUEST_PAYLOAD</code></td><td>Boolean flag to enable validation of the checksum/structure of the request payload </td><td>false</td></tr><tr><td><code>VALIDATE_PAYMENT_SYSTEM_USING_IL</code></td><td>Boolean flag to enable payment system validation using IL</td><td>false</td></tr></tbody></table>

## Network and Service Configuration

These variables define how components expose services and connect to backend systems.

<table><thead><tr><th width="270.3333740234375">Environment variable</th><th>Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>PORT</code></td><td>Defines the port on which the component listens for requests.</td><td>Component-defined</td></tr><tr><td><code>MONGO_URL</code></td><td>MongoDB connection string used by the component.</td><td>Not set</td></tr><tr><td><code>PAYLOAD_SIZE_LIMIT</code></td><td>Limits the maximum request payload size to protect performance and stability.</td><td>Component-defined</td></tr><tr><td><code>IL_CORE_PORTION_BALANCE_HOST</code></td><td>Host URL for the Internal Layer (IL) core portion balance service</td><td>N/A</td></tr><tr><td><code>IL_CORE_PORTION_BALANCE_PATH</code></td><td>API path for the Internal Layer (IL) core portion balance service</td><td>N/A</td></tr><tr><td><code>LQM_HOST</code></td><td>Host URL for the Liquidity Management (LQM) service.</td><td>N/A</td></tr></tbody></table>

## Debug and Diagnostic Variables

These variables are used primarily for diagnostics and troubleshooting.

| Environment variable | Description                                                       | Sample value |
| -------------------- | ----------------------------------------------------------------- | ------------ |
| `MONGOOSE_DEBUG`     | Enables MongoDB query debug logging for Node.js–based components. | false        |

## Usage Guidelines

* Apply common environment variables **only to components that support them**.
* Validate changes in a non-production environment before applying them to Production.
* Restart the affected component after changing any environment variable.
* Do not assume availability of a common variable without checking the component-level documentation.

## Relationship to Component-Level Documentation

The component-specific environment variable sections remain the **source of truth** for:

* Mandatory variables
* Component-specific defaults
* Runtime-specific behavior

This section is intended as a **quick reference** for frequently used variables across the platform.
