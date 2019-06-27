# 2.0.0 or later

Based on current browser locale the Dashboard can be displayed in one of the supported languages listed below. In case it does not work make sure that your browsers' locale is identified with correct language code.

| Language          | Code |
--------------------|------|
| English (default) | en   |
| French            | fr   |
| Japanese          | ja   |

From developer perspective localization is handled by [Angular](https://angular.io/guide/i18n).
The localization process itself is integrated into the build pipeline of Dashboard and happens automatically.
Apart from adding `i18n` attribute into tag for new text in the Angular templates, the developer is not required to do anything else.

## Introducing new localizable text
Copy `i18n/messages.xlf` for your locale as `i18n/messages.[xx].xlf`, e.g. `messages.fr.xlf` or `messages.ja.xlf`.