# Common Environment variables

## Overview

This section lists **environment variables that recur across multiple components** in the platform. These variables support deployment, runtime behavior, logging, and connectivity.

{% hint style="info" %}
**Note:** Common environment variables are not guaranteed to be present in every component. Always refer to the component-specific section for the authoritative list applicable to a given deployment.
{% endhint %}

## Platform and Deployment Variables

These variables are commonly used for deployment identification and runtime context.

| Environment variable      | Description                                                        | Default value  |
| ------------------------- | ------------------------------------------------------------------ | -------------- |
| `CUR_BRANCH`              | Identifies the source branch associated with the deployment.       | Not set        |
| `HOSTNAME`                | Host or pod name assigned by the runtime environment.              | Auto-generated |
| `IMAGE_TAG`               | Identifies the container image version deployed for the component. | Not set        |
| `XCRO_NS`                 | Kubernetes namespace used for deployment scoping.                  | Not set        |
| `KUBERNETES_SERVICE_HOST` | Kubernetes service host injected by the cluster.                   | Auto-generated |
| `KUBERNETES_SERVICE_PORT` | Kubernetes service port injected by the cluster.                   | Auto-generated |

{% hint style="info" %}
**Note:**\
Kubernetes-injected variables are read-only and must not be modified.
{% endhint %}

## Logging and Runtime Behavior

These variables control logging and runtime execution behavior across multiple components.

| Environment variable | Description                                                                            | Default value     |
| -------------------- | -------------------------------------------------------------------------------------- | ----------------- |
| `LOG_LEVEL`          | Controls the verbosity of application logs.                                            | Component-defined |
| `NODE_ENV`           | Defines the runtime environment mode for Node.js components (for example, production). | Component-defined |

## Network and Service Configuration

These variables define how components expose services and connect to backend systems.

| Environment variable | Description                                                                   | Default value     |
| -------------------- | ----------------------------------------------------------------------------- | ----------------- |
| `PORT`               | Defines the port on which the component listens for requests.                 | Component-defined |
| `MONGO_URL`          | MongoDB connection string used by the component.                              | Not set           |
| `PAYLOAD_SIZE_LIMIT` | Limits the maximum request payload size to protect performance and stability. | Component-defined |

## Debug and Diagnostic Variables

These variables are used primarily for diagnostics and troubleshooting.

| Environment variable | Description                                                       | Default value |
| -------------------- | ----------------------------------------------------------------- | ------------- |
| `MONGOOSE_DEBUG`     | Enables MongoDB query debug logging for Node.js–based components. | false         |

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
