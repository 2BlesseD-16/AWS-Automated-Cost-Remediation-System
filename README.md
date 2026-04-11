# AWS Automated Cost Remediation System
An event-driven, serverless architecture designed to detect, track, and remediate AWS cost anomalies in real-time.

## System Architecture
This project implements a robust SRE workflow using a "Producer-Consumer" pattern:
**Event (EventBridge) → Queue (SQS) → Worker (Lambda) → Orchestrator (Step Functions) → Execution (Remediation Lambda) → State (DynamoDB) → Alerting (SNS)**

## Key Engineering Principles
*   **Idempotency:** Implemented "ConditionExpression" in DynamoDB to ensure the same cost finding is never processed twice.
*   **Decoupling:** Utilized SQS to buffer spikes in cost events, ensuring the system scales without hitting Step Function throttling limits.
*   **State Management:** DynamoDB serves as the "Source of Truth," tracking "remedition_attempts" and incident status independently of the workflow execution.
*   **Failure Handling:** Integrated a Dead Letter Queue (DLQ) and SNS alerting for critical failures after maximum retry attempts.

## Tech Stack
*   **Cloud:** AWS (Lambda, Step Functions, SQS, DynamoDB, SNS, EventBridge)
*   **Language:** Python (Boto3)
*   **Infrastructure:** Logic-based remediation and state tracking.

## Failure Flow
1. Remediation Lambda fails.
2. Step Functions executes internal retries (Max: 2).
3. If still failing, the "Catch" block triggers a "MarkFailed" state.
4. DynamoDB is updated; SNS sends a critical alert to the SRE team.
