---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/98mlLnyol64D6O7df2lv/components-and-environment-variables/overview
---

# Overview

Environment variables control how each application component behaves at runtime. You use them to configure deployments, integrations, security settings, performance limits, and feature behavior without changing application code.

Each component reads its environment variables during startup and applies them for the lifetime of the deployment. When you update a variable, you must restart the affected component for the change to take effect.

## Why Environment Variables Matter

Environment variables allow you to:

* Configure component-specific behavior per environment (for example, UAT or Production)
* Control external system integrations and endpoints
* Enforce security and authentication settings
* Tune performance and operational limits
* Enable or disable selected features safely

## How Environment Variables Are Documented

Environment variables are organized **by component**, because each component represents a separate runtime deployment. This structure helps you quickly identify which variables apply to the component you are configuring.

{% hint style="info" %}
**Note:**\
Not all environment variables are visible in **SETTINGS** > **System Configs** > **System Info**. System Info displays a limited set of variables for runtime visibility only. This documentation is the authoritative source for supported environment variables.
{% endhint %}

### Usage Guidelines

* Update environment variables only for the component they belong to.
* Validate changes in a non-production environment before applying them to Production.
* Restart the affected component after changing any environment variable.
* Do not modify internal variables unless explicitly instructed.

## Component Dependency Overview

Component dependency defines the order in which you must deploy and start platform components so the system initializes correctly and services can communicate without errors.

In this platform, components rely on shared services and core modules during startup. If you start a dependent component before its required service is available, the component may fail health checks, throw connection errors, or generate avoidable log noise.

### Deployment Order (Recommended)

Deploy components in the following sequence:

1. **MDM**
2. **NATS** and **Redis**\
   &#xNAN;_&#x54;hese are client-managed open-source services and are not part of the application codebase._
3. **Core application components**
   * Deal
   * Execution
   * BFF
   * BPM
   * Other supporting components (except Payment Engine, Fee, and Scheduler)
4. **Payment Engine**
5. **Fee**
6. **Scheduler** (deploy last)

### Why Scheduler Must Be Deployed Last

Scheduler triggers background jobs at fixed intervals (for example, every few seconds). If you deploy Scheduler before the required APIs and services are available, it starts executing jobs immediately and generates errors in logs due to missing dependencies.

To avoid unnecessary failures and log alerts, deploy Scheduler only after all other required components are running and healthy.

### Component Dependency Rules

Use these dependency rules during deployment:

* Most application components depend on MDM.
* Notification and SMTP depend on NATS.
* IDAM and Web depend on Redis.
* Deal, Execution, BFF, BPM, and other core components can be interdependent during API processing.\
  Because these components interact in multiple directions, you cannot treat them as strictly one-way dependencies.

{% hint style="info" %}
**Note:**\
The dependency order described above is intended for bringing up the deployment (pods/services) successfully. Runtime API flows may involve multiple components in a cyclic manner.
{% endhint %}

