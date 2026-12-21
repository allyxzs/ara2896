# Contributing to ARA 2896 · Archaeologist

Thank you for improving this Traditions-family, local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** works offline from `index.html`; no account, server, analytics or tracking; user data stays on-device unless exported.
- **Trilingual parity (i18n):** every string, prompt and document section exists in English, Português (pt-BR) and Español with equivalent meaning.
- **Archaeological ethics:** context before objects; no looting, no unprovenanced antiquities, no disturbance of human remains or sensitive sites without authority and community consent; do not publish precise locations of vulnerable sites.
- **Accessibility:** semantic HTML, keyboard navigation, visible focus and contrast.

## Workflow
1. Fork and branch.
2. Edit `index.html`; update `docs/guide.md`, `examples/scenarios.md`, all READMEs and `CHANGELOG.md` when behaviour changes.
3. Run the tests:

   ```bash
   node tests/run.mjs
   ```

   All checks, including EN/PT/ES i18n parity, must pass.
4. Test locally in EN, PT and ES, including offline use and exports.
5. Commit with a clear imperative message and open a pull request noting translation updates.

## Content
Cite sources, state dating ranges and uncertainty, credit descendant and Indigenous communities, and follow heritage protocols for sensitive material.

## Issues
Include browser, language, reproduction steps, expected vs actual behaviour, and sources for content corrections.
