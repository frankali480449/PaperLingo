# PaperLingo — Support & Privacy Pages

Legal and support pages for the **PaperLingo: Read Papers** iOS app
(bundle id `com.frankali.Axon`, App Store Connect app id `6758361458`).

## Pages

| File | Purpose | App Store Connect field |
|---|---|---|
| `index.html` | Technical support / FAQ | — |
| `index-zh.html` | Technical support, Simplified Chinese | — |
| `privacy.html` | Privacy Policy (English) | **Privacy Policy URL** |
| `privacy-zh.html` | Privacy Policy (Simplified Chinese) | — |

## Live URLs

```
Support   https://frankali480449.github.io/PaperLingo/
Privacy   https://frankali480449.github.io/PaperLingo/privacy.html
```

Both English pages auto-redirect Chinese-locale browsers to their `*-zh.html`
counterpart, following the same pattern used by the PrintRescue support site.
A language switcher in the top-right of every page lets readers choose manually.

## App Store Connect configuration

Both fields are set for **all 39 localizations**:

- **Privacy Policy URL** (App Information → Privacy Policy URL)
  → `https://frankali480449.github.io/PaperLingo/privacy.html`
- **Support URL** (App Store version → Support URL)
  → `https://frankali480449.github.io/PaperLingo/`

The in-app links in the purchase screen (Support & Feedback / Privacy Policy) point at
the same two URLs.

## Editing

Pages are plain static HTML with no build step — edit the file, commit, and GitHub Pages
rebuilds within a minute or two.

The Privacy Policy is written to match the shipped behaviour of the app. If the app's
data handling changes (new AI provider, new permission, new on-device store), update
`privacy.html` and `privacy-zh.html` in the same commit.

## Contact

frankali@126.com
