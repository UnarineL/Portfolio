# Shared Project Showcase System

This portfolio follows the shared UBI project presentation contract. The canonical presentation rules are maintained in the UBI Technologies website repository at `docs/design/project-showcase-system.md`.

## Portfolio-specific presentation

The personal portfolio can go deeper than the UBI company website:

- Explain the founder's role and contribution accurately.
- Show implementation decisions, architecture, constraints and lessons.
- Link to source repositories where they are public.
- Distinguish client delivery from independent builds, prototypes, research and engineering practice.
- Use additional annotated screenshots and technical diagrams where they add evidence.

## Visual treatment mapping

| Project | Treatment |
| --- | --- |
| KRM Human Capital Solutions | Website |
| Gaegane Group | Website |
| Hydra Engineering Lab | Product UI |
| BDT Booking | Product UI |
| Trading Management Engine | Research UI |
| SupportOps AI | Product UI |
| Identity & Microsoft 365 Automation | Workflow |
| Client Discovery Portal | Product UI |
| SignalCore | Research UI |
| Tshepo Sealetsa Studio | Concept |

## Architecture and workflow diagrams

Every project should have one clear primary visual, but the visual type must fit the project. Use software architecture diagrams for systems with verified component boundaries, workflow diagrams for automation and operational processes, website maps for client websites, and concept journeys for design prototypes.

The editable Mermaid sources are maintained in the UBI website repository under `docs/design/project-diagrams/`. Portfolio visuals should be exported from those reviewed sources, not recreated independently with conflicting labels. The diagram must distinguish implemented, in-progress and planned components. Do not depict a planned integration or conceptual boundary as an operational feature.

## Asset conventions

Use stable, lowercase project directories and descriptive filenames:

- `assets/projects/<project-slug>/cover.webp`
- `assets/projects/<project-slug>/desktop-overview.webp`
- `assets/projects/<project-slug>/mobile-overview.webp`
- `assets/projects/<project-slug>/workflow-diagram.svg`

Only publish approved, optimised assets. Keep source exports out of public asset folders. Never include secrets, real client personal data, tenant identifiers, internal URLs or confidential operational details.

## Publication workflow

1. Verify project status and the claim being made.
2. Capture the real application/site or prepare an accurate diagram.
3. Redact sensitive details and use synthetic data.
4. Obtain client publication permission where required.
5. Optimise the asset and write useful alt text.
6. Review responsive crops and accessibility.
7. Add the asset to the project presentation and verify the deployed preview.

Existing CSS illustrations may remain as temporary fallbacks. They must not be presented as screenshots of a functioning product.
