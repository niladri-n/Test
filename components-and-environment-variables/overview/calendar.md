---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/3T9U791JiNFZcJH5BKIa/components-and-environment-variables/overview/calendar
---

# Calendar

## Overview

The **Calendar** component manages **execution scheduling and date simulation** for instructions.

You use the Calendar component to determine **when executions should occur**, based on:

* Instruction schedules
* Frequency rules (for example, alternate days)
* Holiday calendars and holiday-handling rules

When an instruction includes a schedule, the Calendar component:

1. Evaluates the defined execution dates within the schedule range.
2. Checks whether any execution date falls on a holiday.
3. Applies the configured holiday action to decide whether to:
   * Reschedule the execution, or
   * Skip the execution

For example, if an instruction is scheduled to run every alternate day over a one-week period, the Calendar component simulates the execution dates and adjusts them according to holidays and the configured holiday action.

The Calendar component does not execute transactions itself. It **determines and simulates execution dates**, which are then used by downstream components for processing.

## Environment Variables for the Calendar component

The following environment variables are available for the Calendar component:

<table><thead><tr><th width="423.333251953125">Environment Variable</th><th width="297.7777099609375">Description</th><th>Sample Value</th></tr></thead><tbody><tr><td><code>CUR_BRANCH</code></td><td>The current git branch name (used in CI/CD)</td><td>N/A</td></tr><tr><td><code>HOSTNAME</code></td><td>The hostname of the system or pod</td><td>N/A</td></tr><tr><td><code>IMAGE_TAG</code></td><td>The tag of the Docker image deployed</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_HOST</code></td><td>The IP address of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>KUBERNETES_SERVICE_PORT</code></td><td>The port of the Kubernetes API server</td><td>N/A</td></tr><tr><td><code>LOG_LEVEL</code></td><td>Level of logging verbosity (e.g., trace, debug, info)</td><td>N/A</td></tr><tr><td><code>MAILBOX_SECRET_KEY</code></td><td>Secret key for mailbox encryption/access</td><td>N/A</td></tr><tr><td><code>PREVIOUS_DAY_IMPACTED_EXECUTIONS_BUFFER_MINUTES</code></td><td>Buffer minutes for previous day's impacted executions</td><td>N/A</td></tr><tr><td><code>XCRO_NS</code></td><td>Kubernetes Namespace for XCRO application</td><td>N/A</td></tr></tbody></table>
