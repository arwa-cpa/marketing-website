---
id: TASK-24
title: Update the partners page and offer the flyer as a download
status: To Do
assignee: []
created_date: '2026-12-09T20:14:00Z'
labels:
  - content
dependencies: []
ordinal: 20000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
The partner flyer now lists 13 services in four groups (TASK-16); the partners page (site/src/partners.njk) still shows the old five. Bring its services in line with the flyer, without prices, and add a link to download the flyer PDF. The PDF is a build output, so the site's deploy (deploy.yml) has to build it with npm run partner-doc and copy it into site/_site. Publishing the flyer puts Arwa's prices on the public site for the first time, which CLAUDE.md and a test (no $ on the partners page) currently rule out; update both.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [ ] #1 Partners page lists the same services and groups as the flyer, with no prices
- [ ] #2 Partners page links to a downloadable copy of the flyer, built by the deploy
- [ ] #3 CLAUDE.md and the partners page test reflect that the prices are now public in the PDF
<!-- AC:END -->
