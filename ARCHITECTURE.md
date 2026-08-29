# Architecture

## Core components

| Component | Path | Purpose |
|---|---|---|
| Policy Engine | `lib/policies/` | Typed policy definitions + enforcement |
| Trust Scorer | `lib/trust/scorer.ts` | 0-100 trust score computation |
| Audit Logger | `lib/audit/logger.ts` | SHA-256 hashed decision logging |
| Bias Detector | `lib/bias/detector.ts` | Demographic parity + calibration checks |
| Report Generator | `lib/reports/` | PDF-ready compliance JSON |

## Audit log schema
```typescript
interface AIDecision {
  id: string; model: string; provider: string;
  input_hash: string; output_hash: string; // SHA-256
  policy_flags: string[]; trust_score: number;
  timestamp: string; user_id?: string;
}
```

## Trust score factors
Moderation score, policy compliance rate, output consistency, latency SLA adherence — weighted sum, 0-100.
