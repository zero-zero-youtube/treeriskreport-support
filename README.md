# Tree Risk Report — support site

Support and legal pages for the iOS app "Tree Risk Report", published with GitHub Pages from `docs/`.

Public URL: https://zero-zero-youtube.github.io/treeriskreport-support/

| Page | Path | Referenced from |
| --- | --- | --- |
| Support / FAQ | `docs/index.html` | App Store Connect support URL |
| Privacy Policy | `docs/privacy.html` | Paywall, Settings (`LegalLink.privacy`), App Store Connect |
| Terms of Use (EULA) | `docs/terms.html` | Paywall, Settings (`LegalLink.terms`), **App Store description** |

## Notes specific to this app

Unlike the other apps built from `ios-release-kit`, this one is **not** fully offline:
reverse geocoding sends coordinates to Apple to look up a site address. The privacy
policy says so explicitly. Do not replace it with the "no external communication at all"
boilerplate — the App Privacy declaration in App Store Connect has to match this text.

The claim that reports carry "PRELIMINARY — pending professional review" must stay true
in both directions: if `RiskMethodology.isValidatedByProfessionalReview` is ever set to
`true` in the app, update `terms.html` §2 and the FAQ on `index.html` at the same time.
