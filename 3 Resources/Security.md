---
tags: [resource, security]
---

# Security

The system runs entirely on one laptop with no inbound network exposure. That is the strongest control it has, and it disappears the moment it moves to cloud.

| Area | Today | Action |
| --- | --- | --- |
| Database access | `rag_reader`, read-only, no write permission | None. This is the design |
| Credentials | `rag_reader` password is in source code | **Must fix before cloud.** Move to a secrets manager |
| API key | Anthropic key in a `.env` file, not committed | Move to a secrets manager at the same time |
| Network | No inbound exposure. Database in a local Docker container, app on localhost | Cloud needs a private network, no public database endpoint, access control on the app |
| Repository | Private. Client PDFs committed, with the client's agreement that the repo is private | Reconsider before wider team access |
| Client data location | One development laptop | Must move to an account CENGRS controls |
| Trace data | Not yet produced | Report page text must never enter traces |
| Redacted content | Removed before storage | None. Verified. See [[Guardrails]] |
| Model training | Only one provider's training restriction clause has been read | Confirm in writing before bulk ingestion |

Related: [[Cloud - AWS vs GCP]], [[Guardrails]]
