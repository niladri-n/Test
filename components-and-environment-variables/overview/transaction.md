---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/transaction
---

# Transaction

## Overview

The **Transaction** component manages **transaction-level events and state changes** during execution.

You use the Transaction component to:

* Track transaction status updates
* Handle transaction-related events and notifications
* Manage changes that occur during transaction processing

This component focuses on **transaction state management and event handling**, rather than execution. It ensures that transaction changes are captured consistently and communicated to interested systems when required.

The Transaction component supports reliable tracking and visibility of transactions across the execution lifecycle.

## Environment Variables for the Transaction component

The following environment variables are available for the Transaction component:

<table><thead><tr><th width="389">Environment Variable</th><th width="293">Description</th><th>Sample value</th></tr></thead><tbody><tr><td><code>ENABLE_ECOMM_TRANSACTION_AMENDMENT_WEBHOOK</code></td><td>Boolean to enable webhooks for ecomm transaction amendments.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server.</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server.</td><td>N/A</td></tr></tbody></table>
