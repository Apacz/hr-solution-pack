# HR Solution Pack

This package is the parent orchestration bundle for `/solution/hr`.

## Minimum module requirements

Required modules:
1. `hr-module`
2. `recruiting-module`

Optional (install-and-choose) modules:
- `workflow`
- `documents`
- `ai`

## CTA direction

Use the package CTA to guide users into an install-and-choose experience:
- start with required modules preselected,
- present optional modules in the same step,
- increase activation by reducing decisions to one guided flow.

## Funnel and readiness assets

The current HR module is suitable for a controlled `/solution/hr` pilot when the offer is framed as workflow automation, not a full ATS/HRIS/payroll replacement. Use these solution-pack artifacts as the source of truth:

- `solution/packs/hr-management.meta.json` — offer metadata, scope boundaries, pricing levers, screenshots, and readiness verdict.
- `solution/packs/hr-management.funnel.json` — five-stage lead-to-paid funnel for internal HR and recruiting agency buyers.
- `solution/packs/hr-management.onboarding.json` — first-run pilot setup steps.
- `solution/packs/hr-management-readiness.md` — module assessment and go/no-go recommendation.
- `schemas/hr/country-compliance-preview.schema.json` — report-only country-pack preview payload for gap-2 compliance discovery.
- `schemas/hr/payroll-benefits-scope.schema.json` — payroll/benefits scope guard payload for gap-3 handoff discovery.
- `solution/packs/hr-management.analytics.json` — client/server analytics parity evidence for gap-4 funnel tracking.
- `solution/packs/hr-management.smoke.json` — route/export/onboarding smoke checklist for gap-5 pilot preflight.
