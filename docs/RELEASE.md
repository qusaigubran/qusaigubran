# Digital Signal — Release baseline

Date: 2026-12-03
Status: repository cleanup complete; production visual qualification and owner acceptance pending.

## Structure

- assets/branding/: 3 active SVGs
- assets/engineering/: 14 active SVGs
- assets/academic/: 2 active SVGs
- assets/technologies/: 32 active SVGs
- assets/credentials/: 2 active SVGs
- assets/social/: 1 active SVGs

Total: 54 unique SVG assets referenced by README.md.

## Changes

- Removed 189 superseded SVGs not referenced by the current README (commit 229531fc05fdcf316017cab1356457b350d3f31b).
- Moved 54 active assets by function without changing their blob content (commit 9deaebec900f9b786309f9755c4481c26c0bdbac).
- Preserved the eight sections, 32 technology entries, two credential links and LinkedIn link.
- Replaced stale credits with an explicit current provenance inventory and limitations.

## Qualification boundaries

Repository-reference checks are not browser rendering tests. Actual desktop/mobile, theme switching, SVG XML parsing, visual clipping, current official artwork comparison for all technologies and trademark compliance remain pending. No claim of production qualification or owner approval is made. No private project links or personal email are included in README. Public visibility of historical commits or account activity was not audited. No history rewrite or account setting changes.

Rollback: revert the documentation, asset relocation and cleanup commits in reverse order using normal Git reverts. Pre-cleanup baseline: cdbf25e080d49223ce91023142f1cda26547f26b.
