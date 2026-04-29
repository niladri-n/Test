# AI Companion

## Overview

The **AI Companion** component enables interactive, query-based generation of Execution Reports within the system.

You use the AI Component to:

* Submit natural-language queries related to executions
* Generate customized Execution Reports based on your input
* Retrieve targeted views of execution data without predefined filters

When you enter a query, the AI Component interprets your request and produces a tailored Execution Report that aligns with the intent of your input. This allows you to analyze execution data in a flexible, conversational way rather than relying solely on fixed report templates.

## Environment Variables for the AI Companion component

The following environment variables are available for the AI Companion component:

<table><thead><tr><th width="167.16668701171875">Companion</th><th width="211.33331298828125">Environment Variable</th><th width="255.33343505859375">Descriptions</th><th>Default value</th></tr></thead><tbody><tr><td>upp-ai-companion</td><td>EXECUTION_DATABASE</td><td>Name of the MongoDB database used for execution data</td><td>xcro6-db</td></tr><tr><td>upp-ai-companion</td><td>MONGO_URL</td><td>MongoDB connection string URL.</td><td>mongodb://localhost:27017/xcro6-db?directConnection=true</td></tr></tbody></table>
