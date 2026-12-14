# Methodology and provenance

The original course experience report and comparative acceptance matrix (14 October 2026) describe a shared frozen baseline, independent application branches and a common acceptance protocol F01–F14. Later G01–G05 checks were added separately after the first condition began. The three conditions were sequential, not randomized. Source test suites varied in size and content.

```mermaid
flowchart TD
  B[Common frozen starting point] --> A[Condition A: Vibe]
  B --> C[Condition B: God Mode]
  B --> D[Condition C: SDD]
  A --> E[Common behavioral checks]
  C --> E
  D --> E
  E --> F[Descriptive comparison and limitations]
```

The arrows show separate application roots and common checks, not independent human or AI learning. The actual sequence was A, then B, then C.

## Evidence types

- Automated: actual recorded source checks, type checking, builds and selected browser tests.
- Human-reported: owner observations of application behavior, including selected login and data persistence checks.
- Partial or untested: scenarios for which only some requirements were verified, or no behavioral evidence exists.

The original records preserve failures. A successful build, a deployment-ready state and an actual browser assertion are distinct forms of evidence.

## AI provenance

The original report identifies the use of ChatGPT and substantial AI assistance. Historical model-setting identification is retrospective rather than a captured model-picker record for each condition. The SDD condition used the actual Spec Kit CLI scaffold; this does not establish that every Copilot skill was executed independently. Some original user prompts are missing verbatim; they must not be reconstructed and presented as authentic quotations.

This summary references the original report, comparative matrix and prompt provenance ledger by document type and date. The underlying course repository is not linked here because its access and redistribution scope require review. No original data or internal administrative material is reproduced.
