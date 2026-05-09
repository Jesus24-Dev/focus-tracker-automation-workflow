# Sequence Diagram

Client
  |
  | POST webhook
  v
n8n Workflow
  |
  | Validate payload
  |
  | Normalize data
  v
Signature Service
  |
  | Generate HMAC signature
  v
n8n Workflow
  |
  | POST signed request
  v
Focus Tracker API
  |
  | Store data
  v
n8n Workflow
  |
  | Log operation
  v
Notion
