# Governai-meet

AI-assisted automation that converts Teams meeting transcripts into validated,
governance-checked ticket drafts ready for import into Azure DevOps.

## Overview

The project is an **n8n workflow** (`8jG8QlxWrfvswzLv-Teams_Transcript_to_Ticket_Drafts.json`)
that implements an end-to-end pipeline from a `.docx` meeting transcript to a
copy-ready CSV of proposed work items. No tickets are created automatically —
a project manager reviews the output before importing it into Azure DevOps.

## Pipeline

1. **Upload Transcript** — a form trigger collects the `.docx` transcript plus
   meeting metadata (meeting ID, subject, client name, date).
2. **Docx Handling** — the file is treated as a zip, unzipped, and
   `word/document.xml` is parsed into plain text (the "Prepare Uploaded
   Transcript" node).
3. **Governance Config** — tunables such as `min_confidence` (0.7),
   `max_tickets` (20), and Azure Boards work-item type mappings
   (feature → User Story, action → Task).
4. **Normalize Transcript** — cleans WebVTT timestamps, HTML tags, and other
   transcript noise; applies security redactions (emails, phone numbers,
   Aadhaar/PAN numbers, credit cards, passwords, API keys, JWTs, etc.) and
   detects prompt-injection attempts, which are flagged and stripped.
5. **Valid Transcript** — rejects uploads with insufficient text.
6. **Extract Findings** — an LLM chain (OpenAI `gpt-5.4-mini`, temperature 0.1)
   with a structured output parser extracts candidate items across categories:
   `bug`, `feature`, `decision`, `action_item`. The prompt is hardened against
   untrusted-input manipulation and requires transcript-grounded evidence.
7. **Governance Check** — evaluates every candidate through ALLOW / BLOCK /
   REVIEW decisions: confidence thresholds, type allowlists, priority
   mapping, title/description limits, duplicate detection, owner allowlisting,
   and critical-item thresholds. Rejected items record reasons.
8. **Write Audit Log** — run summaries (extracted/accepted/rejected counts,
   rejection reasons, injection flags, duplicate counts) are persisted to an
   n8n Data Table (`ado_audit_log`) for traceability.
9. **Build CSV File** — produces a CSV (`Work Item Type, Title, Description,
   Assigned To, State, Priority`) with evidence quotes, run IDs, and
   confidence scores appended to each description, plus spreadsheet-formula
   injection guards.
10. **Show Tickets / Show Error / Show Rejection** — form-based completion
    responses that return the CSV to the user or explain failures.

## Key Capabilities

- **AI-powered information extraction** — structured findings for bugs,
  features, decisions, and action items, deduplicated and evidence-grounded.
- **Governance layer** — every candidate passes through ALLOW / BLOCK /
  REVIEW decisioning with configurable thresholds.
- **Evidence-based validation** — each item must cite a transcript quote;
  hallucinated or unsupported items are filtered out.
- **Duplicate detection** — repeated mentions merge into a single item;
  duplicates are counted in the audit log.
- **Sensitive-information handling** — PII and credential patterns are
  redacted before the LLM ever sees the transcript.
- **Prompt-injection defense** — transcript content is treated as untrusted
  data; injection patterns are detected, flagged for review, and logged.
- **Human-in-the-loop approval** — output is a reviewable CSV; nothing is
  pushed to Azure DevOps automatically.
- **Auditability** — full run metadata, decision counts, and rejection
  reasons are written to an audit data table.
- **Azure DevOps-ready output** — CSV format maps to Azure Boards work-item
  import (with a human review step before import).

## Setup

1. Import `8jG8QlxWrfvswzLv-Teams_Transcript_to_Ticket_Drafts.json` into n8n.
2. Configure credentials: an OpenAI credential for the extraction model and
   access to the `ado_audit_log` data table (or recreate it).
3. Adjust `Governance Config` values (confidence thresholds, max tickets,
   work-item types, allowed owners) as needed.
4. Open the workflow's form URL (`/webhook/teams-transcript-upload`) and
   submit a Teams `.docx` transcript.
5. Review the returned CSV and import it via **Azure DevOps → Boards →
   Queries → Import work items**.

## Project Status

Core automation is complete through CSV generation. Azure DevOps access and
permissions are configured; direct API-based work-item creation remains a
possible next step, gated behind the existing human-approval stage.
