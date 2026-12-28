# Levi Lehto Engineering Portfolio

Version 0.1, static GitHub Pages-compatible website with no dependencies or build tools.

## Local review
Run `python3 -m http.server 8000` in the repository root, then open http://localhost:8000/. Review navigation, responsive layouts and the encoder controls.

## Expansion
- Home: index.html
- Projects: projects/index.html
- Case study: projects/chemical-sensing-vehicle/index.html
- Technical notes: notes/index.html
- Shared styling: assets/site.css
- Interactive example: assets/encoder.js
- Reusable project documentation checklist: docs/project-template.md

To add a project, copy the first case study into projects/<slug>/index.html, update the metadata and content, and add a card to the project directory and home page as appropriate. Add articles under notes/<slug>/index.html. Use relative links so the site is portable.

## Publishing
Review claims, attribution, privacy and permissions first. Configure GitHub Pages under Settings > Pages to deploy from main / root after merging the reviewed release. Repository visibility and GitHub plan determine Pages eligibility. Use the Pages URL shown in Settings. This repository name differs from the GitHub account username, so the default URL may be a project subpath.

## Content
Initial draft reflects the December 2026 status report and consolidated working requirements, with the later >4 Mbps throughput target. No confidential source files included. Performance is marked pending. Review all statements and add approved original images and evidence before publication.
