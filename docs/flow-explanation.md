# Workflow Explanation

## 1. Incoming Webhook

The workflow receives external webhook requests containing focus tracking information.

## 2. Validation

The payload is validated to ensure required fields are present.

Invalid payloads:
- Generate operational logs
- Return an error response

## 3. Data Normalization

Incoming data is transformed into a standardized internal structure.

## 4. Signature Generation

The normalized payload is sent to the Signature Service to generate an HMAC signature.

Retries:
- 3 retry attempts for transient failures

## 5. API Communication

The signed request is forwarded to the Focus Tracker API.

## 6. Operational Logging

Successful and failed operations are logged into Notion.

## 7. Error Handling

The workflow uses:
- dedicated error branches
- retry logic
- workflow-level error triggers
