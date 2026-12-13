# AWS Automated Cost Remediation System

**Status: architecture / design spec.** This repository documents the system design; the
implementation code is not published here yet. It is presented as a design exercise in
event-driven cloud remediation, not as a deployed production system.

## Problem

Cloud cost anomalies (a runaway job, a forgotten resource, a misconfigured autoscaler) are
usually caught by a human reading a billing dashboard days later. The goal of this design is
to detect a cost finding, remediate it automatically where it is safe to do so, and escalate
to a human when it is not.

## System Architecture

An event-driven, serverless pipeline using a producer–consumer pattern:

**Event (EventBridge) → Queue (SQS) → Worker (Lambda) → Orchestrator (Step Functions) →
Execution (Remediation Lambda) → State (DynamoDB) → Alerting (SNS)**

## Key Engineering Principles

- **Idempotency:** a DynamoDB `ConditionExpression` ensures the same cost finding is never
  processed twice.
- **Decoupling:** SQS buffers spikes in cost events so the system scales without hitting
  Step Functions throttling limits.
- **State management:** DynamoDB is the source of truth, tracking `remediation_attempts`
  and incident status independently of workflow execution.
- **Failure handling:** a Dead Letter Queue (DLQ) plus SNS alerting for critical failures
  after maximum retry attempts.

## Tech Stack (design)

- **Cloud:** AWS Lambda, Step Functions, SQS, DynamoDB, SNS, EventBridge
- **Language:** Python (Boto3)

## Failure Flow

1. Remediation Lambda fails.
2. Step Functions executes internal retries (max: 2).
3. If still failing, the Catch block triggers a `MarkFailed` state.
4. DynamoDB is updated; SNS sends a critical alert to the SRE team.

## Roadmap

- [ ] Publish the Lambda handlers and Step Functions definition
- [ ] Infrastructure as code (Terraform or SAM)
- [ ] Dry-run mode: report what would be remediated before acting

## Author

Dhiah Saadi — AI Evaluation Engineer at Handshake AI; B.S. Information Technology
Management, Western Governors University (expected Dec 2027).
[LinkedIn](https://www.linkedin.com/in/dhiah-saadi-556b67226)
