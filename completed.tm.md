# Specification Milestones

- [x] (B) +spec @attributes Consider allowing aria-current in the global attribute allowlist id:35abp
    > **Created:** 2026-11-24
    > **Context:** Spec §5.1 allows `role`, `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-hidden`, `aria-expanded` and `aria-controls`, on the rationale that they cost a renderer nothing. `aria-current` (values `page`, `step`, `location`, `true`, `false`) meets the same test and is the standard way to tell assistive technology which nav item is the current page. Without it, sites built on WebVeld (siteforge, git2html, engenforge.com) can only mark the current page visually or with visually hidden text.
    > **Notes:** Normative change, so ask first. If accepted: update the spec, the conformance suite and `webveld-validate`, and add a changelog row (Appendix B).
    > **Completed:** 2026-11-24 git:231f9a3

- [x] (A) +spec Establish WebVeld normative specification and cardinal rules
    > **Completed:** 2026-09-12
    > **Context:** Formalized `doc/webveld-spec.md` governed by Parity, Implementability, and Reader Privacy/Safety.

- [x] (A) +spec Formalize Pico and Nano restriction profiles
    > **Completed:** 2026-09-12
    > **Context:** Established the restriction profiles `webveld-pico` (semantic text) and `webveld-nano` (styled document flow).

- [x] (A) +tools Reference conformance validator and profile checker
    > **Completed:** 2026-09-15
    > **Context:** Built reference implementation `tools/validator/webveld-validate.lua` and `tools/validator/webveld-profile-check.lua` parsing allowlists directly from spec text.

- [x] (A) +conformance Render conformance test harness and coverage suite
    > **Completed:** 2026-09-15
    > **Context:** Created section-by-section conformance pages covering every allowed element, attribute, CSS property, selector, unit, and media query, with a coverage audit.
