# Contributing to ARA 2815 · Historian

Thanks for helping this local-first museum Historian grow. Contributions in English, Português (Brasil) and Español are equally welcome.

## Ground rules
- **Local-first, always.** No trackers, no analytics, no network calls, no accounts. The page must work opened straight from disk, offline, in a museum gallery with poor Wi-Fi.
- **i18n parity.** Every user-facing string exists in EN, PT and ES with the same meaning. If you add a label in one language, add it in all three in the same change; never leave a placeholder translation.
- **Evidence over invention.** Historical examples must be sourced or clearly marked as fictional scenarios. Dates need a source or a circa marker; accession numbers and inscriptions are copied exactly.
- **Sensitive histories** — colonial acquisition, human remains, contested ownership — are flagged for curatorial review, never presented as settled or decorative.

## Before you commit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It must finish green. If you changed structure, update the tests in the same commit and explain why.
2. Open `index.html` locally and switch through EN / PT / ES, checking that no string is missing, truncated or left in the wrong language.
3. Check keyboard navigation and contrast for anything you touched; museum kiosks and screen readers are first-class users.
4. Keep commits small and single-purpose, with a message that says what changed and why.

## Style
- Plain HTML/CSS/JS, no build step, no dependencies.
- Prefer semantic elements and visible focus states.
- Documentation changes mirror across `README.md`, `README.pt-BR.md` and `README.es.md`.

## Reporting problems
Open an issue with the language, the exact text you saw, what you expected, and your browser. For historical inaccuracies, cite the source that supports the correction.
