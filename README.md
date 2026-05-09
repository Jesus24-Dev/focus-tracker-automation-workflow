# Secure Focus Tracker Automation

Event-driven automation workflow built with n8n, Express.js and Docker.

The system orchestrates secure communication between external clients, a dedicated HMAC signature service, the Focus Tracker API, and centralized operational logging using Notion.

## Features

- Webhook-driven orchestration
- HMAC request signing
- Retry handling for transient failures
- Centralized operational logging
- Workflow-level error handling
- Payload normalization and validation
- Event-driven architecture
