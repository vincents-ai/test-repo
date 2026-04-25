# vincents-ai/test-repo

Integration test repository for validating agentic-human SSH remote connections.

This repo contains engram schemas and sample entities across all entity types
for validating the git-ref browsing functionality of the agentic-human desktop app.

## Contents

### Schemas (refs/adp/schema/*)

| Schema ID | Namespace | Description |
|---|---|---|
| engram-task | refs/engram/task/* | Task entities with status tracking |
| engram-context | refs/engram/context/* | Context and background information |
| engram-session | refs/engram/session/* | Agent session records |
| engram-adr | refs/engram/adr/* | Architectural Decision Records |
| engram-knowledge | refs/engram/knowledge/* | Durable facts and patterns |
| engram-reasoning | refs/engram/reasoning/* | Reasoning chains and logic |
| webhook-config | refs/webhooks/* | Webhook configurations |
| team-member | refs/team/* | Team member definitions |
| review-checklist | refs/review/* | Code review checklists |
| ci-pipeline | refs/ci/* | CI/CD pipeline definitions |
| deploy-target | refs/deploy/* | Deployment target configs |

### Sample Entities

Sample entities are provided in each namespace with realistic data structures
for testing discovery, listing, and detail views.
