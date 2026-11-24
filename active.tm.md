# Active Sprints

## Sprint 1.0: Specification 1.0.0 Exit Criteria

`doc/webveld-roadmap.md` sets three exit criteria for 1.0.0: at least one conforming browser, at least two published multi-page sites by people other than the specification authors, and a stability commitment.

- [ ] (A) +browser @engine Implement first conforming WebVeld browser id:v47s7
    > **Created:** 2026-10-31
    > **Context:** Roadmap exit criterion 1 (implementer proof): a browser that meets every browser requirement of spec §2.4, passes the render conformance suite, and enforces spec §8.
    > **Notes:** Must cover every allowed element (spec §4.3), CSS property (spec §6.2), form handling (spec §5), and the privacy and transport rules (spec §§7–8). Candidates are a vendored and hardened Blitz, or a purpose-built engine of about 40,000 lines (spec §3.1).

- [ ] (A) +tools @authoring Implement a WebVeld authoring adapter id:35jxp
    > **Created:** 2026-10-31
    > **Context:** Supports roadmap exit criterion 2 (author proof), which requires at least two published multi-page sites by people other than the specification authors that declare WebVeld conformance and validate as part of publishing. A ready-made pipeline lowers the barrier for those authors.
    > **Notes:** Integrate WebVeld validation into a minimalist static site generator (e.g. luasmith, Hugo, or Zola) so it emits conforming HTML and CSS.

- [ ] (B) +tools @validator Report the narrowest profile a document satisfies id:npve4
    > **Created:** 2026-10-31
    > **Context:** `webveld-profile-check` checks a document against a profile you name. Authors would also benefit from being told which profile (`webveld-pico`, `webveld-nano`, or full `webveld`) a document already satisfies.
    > **Notes:** Auto-detect the narrowest profile and report what stands between the document and the next narrower one.

- [ ] (B) +tools @extension Prototype browser preview extension id:5475g
    > **Created:** 2026-10-31
    > **Context:** Authors benefit from previewing existing documents under WebVeld rules inside standard browsers.
    > **Notes:** Build a lightweight web extension to simulate WebVeld and its profiles by disabling scripts and highlighting non-conforming elements or styles.

- [x] (B) +spec @attributes Consider allowing aria-current in the global attribute allowlist id:35abp
    > **Created:** 2026-11-24
    > **Context:** Spec §5.1 allows `role`, `aria-label`, `aria-labelledby`, `aria-describedby`, `aria-hidden`, `aria-expanded` and `aria-controls`, on the rationale that they cost a renderer nothing. `aria-current` (values `page`, `step`, `location`, `true`, `false`) meets the same test and is the standard way to tell assistive technology which nav item is the current page. Without it, sites built on WebVeld (siteforge, git2html, engenforge.com) can only mark the current page visually or with visually hidden text.
    > **Notes:** Normative change, so ask first. If accepted: update the spec, the conformance suite and `webveld-validate`, and add a changelog row (Appendix B).
    > **Completed:** 2026-11-24 git:231f9a3
