# AI-assisted software engineering - comparative experience study

**Vibe Coding · God Mode prompting · Specification-Driven Development (SDD)**

> Status: retrospective, coursework-based descriptive experience report. Not a randomized controlled experiment, peer-reviewed paper, or independently reproduced benchmark. Public-safe summary draft; publication requires an owner review of rights and course obligations.

## Research objective

Explore how planning, requirement clarification, hidden assumptions and verification differ when AI-assisted software development follows three different working approaches. The original task was a web-based language-learning prototype. Educational materials and original application source are intentionally not redistributed here.

## Study design

| Condition | Development approach |
| --- | --- |
| A | Vibe Coding: iterative conversational instructions and human UI feedback |
| B | God Mode: broad autonomous agent instruction, with discretion over planning and testing |
| C | SDD: requirements-first workflow using GitHub Spec Kit 1.1.3 and structured specification artifacts |

Each condition used a shared frozen starting point and common educational inputs, with separate application code in distinct branches. Development proceeded A → B → C. Scope expanded after A began, and later conditions could benefit from earlier lessons. These facts preclude a strong causal comparison.

## Recorded results

The original comparative acceptance matrix dated 14 October 2026 records the following outcomes. These are historical project records, not tests rerun for this summary.

| Check | A: Vibe | B: God Mode | C: SDD |
| --- | ---: | ---: | ---: |
| TypeScript check | Pass | Pass | Pass |
| Production build | Pass | Pass | Pass |
| Condition-specific source checks | 7/11 | 3/3 | 4/4 |
| Shared guest-browser checks | 2/3 | 3/3 | 3/3 |

Source-test counts differ by condition and are not comparable quality scores. The common browser suite was narrow; it is not a comprehensive quality, security or usability audit. The workflow container was allowed to continue after individual failures, so an overall green CI status does not establish that every condition passed.

A concrete defect involved two distinct meanings sharing the same written word: A failed the second-meaning selection check, whereas B and C passed. C also experienced initial authentication discoverability and redirect defects; subsequent corrections and limited verification were documented.

## Interpretation

The observed cases motivate explicit data assumptions, testable specifications and shared behavioral checks. The evidence does not establish that SDD is universally superior, faster, more secure or more maintainable. The role of the developer and AI learning across conditions cannot be isolated.

- [Methodology and provenance](docs/methodology.md)
- [Results and limitations](docs/results-and-limitations.md)
- [Reproducibility and next study](docs/reproducibility.md)
- [Methodological foundations and selected reading](docs/research-foundations.md)

## Author and AI disclosure

Ali Khalessi - individual student project. ChatGPT contributed substantially to code, tests, agent instructions and documentation; human direction and review are distinguished from manual code authorship. Original source records are retained by the author, subject to rights and access constraints. No restricted teaching material, original prompts, internal course records or application code is included here.

[Research profile](https://github.com/alikhalessi) · [ORCID](https://orcid.org/0009-0002-3151-4605)
