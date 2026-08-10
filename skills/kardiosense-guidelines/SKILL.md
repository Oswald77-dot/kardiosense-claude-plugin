---
name: kardiosense-guidelines
description: Project-specific guidelines for KardioSense - the cardiovascular risk screening dashboard. Use this whenever working on the kardiosense-fork or kardiosense_landing_page repos, the Patient Risk Dashboard, device/ECG streaming, referral workflow, or the risk-prediction API integration.
---

# KardioSense Project Guidelines

Reference this skill when working on KardioSense: a patient cardiovascular risk
screening application. It complements `coding-standards`, `frontend-patterns`,
`backend-patterns`, `tdd-workflow`, and `security-review` — those are the
general rules; this is what's specific to this codebase.

---

## Architecture Overview

**Tech stack:**
- **Frontend**: Vite + React + TypeScript, shadcn/ui, Radix UI primitives,
  Tailwind CSS, React Query (`@tanstack/react-query`), Recharts
- **Backend**: a separate risk-prediction API (consumed via
  `VITE_API_BASE_URL`); this repo does not host the model
- **Testing**: Vitest + React Testing Library (jsdom environment)

**Repos:**
- `kardiosense-fork` (a.k.a. `kardiosense_landing_page` in some docs) — the
  frontend application
- `kardiosense-claude-plugin` — this plugin, trimmed for this project

**Key data flow:**
```
DeviceProvider (src/contexts.tsx)
   simulated or WebSocket vitals + bounded ECG buffer
        │
        ▼
PatientRiskDashboard (src/pages/PatientRiskDashboard.tsx)
   demographics + lipid form, consent gate, ECG chart
        │
        ▼ (Run prediction)
useCardiovascularRiskAssessment (POST /api/patients/cardiovascular-risk)
        │
        ▼ (riskLevel high/critical)
useReferrals (POST/DELETE /api/patients/referrals)
   optimistic insert → reconciled with backend response → rollback on error
```

---

## File Structure (frontend)

```
src/
├── pages/
│   └── PatientRiskDashboard.tsx   # main screening UI
├── hooks/
│   ├── useCardiovascularRiskAssessment.ts   # risk prediction call + mock fallback
│   └── useReferrals.ts                      # referral CRUD, optimistic + rollback
├── components/
│   ├── ConsentModal.tsx           # gates patientName persistence
│   ├── Navbar.tsx
│   └── ui/                        # shadcn primitives (dialog, checkbox, toast, ...)
├── contexts.tsx                   # DeviceProvider: vitals + ECG buffer + WS/sim
└── test/
    └── setup.ts                   # jsdom polyfills (ResizeObserver, matchMedia)
```

---

## Code Patterns

### Mocked-backend fallback (used by every network hook)

Every hook that talks to `VITE_API_BASE_URL` falls back to a mocked response
(with an artificial delay, so loading/optimistic states are still exercised
locally) when the env var isn't set. Keep this pattern for any new hook:

```typescript
const API_BASE_URL = import.meta.env.VITE_API_BASE_URL || "";

mutationFn: async (input: Input): Promise<Output> => {
  if (!API_BASE_URL) {
    await new Promise((res) => setTimeout(res, 400));
    return mockOutput(input);
  }
  const response = await fetch(`${API_BASE_URL}/api/...`, { ... });
  if (!response.ok) throw new Error((await response.json().catch(() => ({}))).message || "Request failed");
  return response.json();
},
```

### Optimistic insert with rollback

Referrals (and anything similarly consequential — flags a patient for
follow-up) are inserted into local state immediately, then reconciled with
the backend's response as the source of truth. On failure, remove the
optimistic entry and toast the error rather than silently leaving a fake
record in the UI:

```typescript
const optimisticId = `pending-${Date.now()}`;
setQueue((q) => [{ ...draft, id: optimisticId }, ...q]);
try {
  const saved = await mutateAsync(draft);
  setQueue((q) => q.map((r) => (r.id === optimisticId ? saved : r)));
} catch (err) {
  setQueue((q) => q.filter((r) => r.id !== optimisticId));
  toast({ title: "Not saved", description: getErrorMessage(err, "..."), variant: "destructive" });
}
```

### Error messages

Use a shared `getErrorMessage(err: unknown, fallback: string): string` helper
instead of `catch (err: any)` — this is a project convention, not just a
lint rule:

```typescript
const getErrorMessage = (err: unknown, fallback: string): string =>
  err instanceof Error ? err.message : fallback;
```

### Bounded buffers for streaming data

The ECG buffer (`ECG_BUFFER_SIZE = 120` in `contexts.tsx`) is intentionally
bounded — never let a live-streaming buffer grow unbounded across a long
capture session. Slice from the front when the buffer exceeds its cap.

---

## PII & Consent — non-negotiable

KardioSense collects patient names and clinical data. Treat this as a
first-class constraint, not an afterthought:

- **Never** persist, POST, or include a patient name in any payload without
  explicit recorded consent (see `ConsentModal.tsx` — checkbox + ISO
  timestamp). The anonymous path (`patientId: "unknown"`) must always remain
  available.
- Don't log patient-identifiable fields to the console, even in dev.
- Don't invent or scope-creep new PII fields (email, phone, national ID,
  etc.) without the same consent gate applied.
- When adding a new field that flows into a prediction or referral payload,
  ask: does this need the same consent treatment as `patientName`?

---

## Testing Requirements

```bash
npm run test           # vitest run
npx tsc --noEmit -p tsconfig.app.json   # typecheck (filter pre-existing news/ errors if any)
npm run build           # vite build — does NOT typecheck, only transpiles
```

**jsdom gotchas specific to this repo:**
- `recharts`' `<ResponsiveContainer>` needs a `ResizeObserver` polyfill —
  already added in `src/test/setup.ts`. Don't remove it.
- `@testing-library/dom` must be an explicit devDependency (it's a peer dep
  of `@testing-library/react` that isn't always auto-installed) — needed for
  `waitFor` and similar utilities.

**Mocking network hooks in tests:** don't rely on the hook's built-in mocked
fallback for assertions that need a specific outcome (e.g. "referral
appears when risk is critical") — the fallback always returns a fixed low
risk. Instead `vi.mock` the hook module directly and, if the component reads
state derived from the hook (like `riskData`), back the mock with real
`useState` so re-renders propagate:

```typescript
const { mutateAsync } = vi.hoisted(() => ({ mutateAsync: vi.fn() }));
let latestSetRiskData: ((v: RiskScoreResponse | null) => void) | undefined;

vi.mock("@/hooks/useCardiovascularRiskAssessment", () => ({
  useCardiovascularRiskAssessment: () => {
    const [riskData, setRiskData] = useState<RiskScoreResponse | null>(null);
    latestSetRiskData = setRiskData;
    return { assessRisk: { mutateAsync }, riskData, isLoading: false };
  },
}));
```

**Coverage expectations:** match `tdd-workflow` (80%+), with priority on:
new hooks (mocked + real-fetch paths), consent gate branches (consented /
anonymous / declined), and optimistic-rollback paths (success + failure).

---

## Critical Rules

1. Consent-gate any new PII field the same way `patientName` is gated.
2. Optimistic UI updates always need a rollback path — no exceptions for
   referrals, predictions, or anything that could misrepresent patient risk.
3. `catch (err: any)` is not allowed — use `getErrorMessage`.
4. Streaming buffers (ECG or otherwise) must be bounded.
5. Don't silently swallow a failed backend write — toast it.
6. Run `npx tsc --noEmit -p tsconfig.app.json` before considering a change
   done; `npm run build` alone will not catch type errors.
7. No hardcoded secrets or tokens in committed code — this includes GitHub
   PATs pasted during a session; treat them as compromised and rotate.

---

## Related Skills

- `coding-standards` — general TS/React/Node conventions
- `frontend-patterns` — React component and state patterns
- `backend-patterns` — API design once the KardioSense backend lives in-repo
- `tdd-workflow` — test-first methodology and coverage targets
- `security-review` — checklist for auth, input handling, secrets
- `verification-loop` — build/lint/test gate to run before a PR
