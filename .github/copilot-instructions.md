# Copilot Instructions — AI Governance Platform

## Always
- Log every AI decision to `ai_decisions` with hashes, not raw content
- Define policies as typed `Policy` objects in `lib/policies/`
- Compute trust scores through `lib/trust/scorer.ts`
- Run bias detection before any model promotion

## Never
- Log raw input/output content — SHA-256 hashes only
- Hardcode policies in route handlers
- Skip audit logging on any AI call
