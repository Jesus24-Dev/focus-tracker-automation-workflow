# Architecture

## Overview

The automation workflow acts as the orchestration layer between external clients and backend services.

## Flow

Client
↓
n8n Workflow
↓
Signature Service
↓
Focus Tracker API
↓
Notion Logging

## Responsibilities

### n8n Workflow
- Receives incoming webhook requests
- Validates payloads
- Normalizes incoming data
- Coordinates communication between services
- Handles retries and failures

### Signature Service
- Generates HMAC signatures for secure communication

### Focus Tracker API
- Stores and processes focus tracking data

### Notion
- Centralized operational logging
