# Maintaining the living GSP introduction

The introduction is `content/posts/2026-12-08-why-i-am-developing-generative-systems-psychology.md`.
It is currently a draft. Its intended stable route is
`/posts/why-i-am-developing-generative-systems-psychology/`.

## What stays stable

- Keep the article's URL through later version updates.
- On first publication, set the true publication date and final author-approved
  wording. After publication, preserve `date`; use `lastmod` for revisions.
- Preserve the distinction between a project introduction and a glossary or
  release of reserved terminology.
- Author background changes require explicit author-supplied corrections. Never
  infer qualifications, licensure, employment details, or autobiographical events.

## When a source version is updated

1. Establish the actual source release and review date. Distinguish a release
   summary from a research backlog, a proposed mechanism, or software status.
2. Compare purpose, scope, evidence status, source lineage, and development history
   against the previous reviewed baseline. Preserve source provenance internally.
3. Update only the reader-relevant material changes. Use ordinary language; keep
   formal terms, implementation details, private fixtures, and private links out.
4. Preserve documented uncertainty. A higher version number or passing internal
   check does not establish human validity; proposed research is not completed
   evidence. Retrospective history must not become a precise origin chronology.
5. Update `lastmod`, `source_release_reviewed`, and `source_reviewed`. Add a short
   dated note explaining substantive changes. Label corrections as corrections.
6. Obtain the author's approval of substantive first-person or theoretical framing
   before publishing. Do not automatically flip `draft: true` to false.
7. Build Hugo with drafts for review and without drafts to verify publication
   behavior. Check links, reserved terminology, metadata, public source access,
   and the current source/evidence claims before merging the publishing PR.

The introduction should summarize the current reviewed state. A brief dated
revision record should preserve material changes without becoming a technical
release log. Existing essays can later link to it after it is published.

This workflow supports continuing updates when new source material is supplied;
it is not a scheduled monitor or an authorization to publish every new version.
