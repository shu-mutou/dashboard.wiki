# 2.0.0 or later

## To show dashboard in your language.

Based on current browser locale the Dashboard can be displayed in one of the supported languages listed below. In case it does not work make sure that your browsers' locale is identified with correct language code.

| Language          | Code |
--------------------|------|
| English (default) | en   |
| French            | fr   |
| Japanese          | ja   |

## Introducing new localizable text

Localization is handled by [Angular](https://angular.io/guide/i18n).
In Angular template html files, add `i18n` attribute into tag surrounding new text.

### To update translation source file

Run `npm run fix:i18n`. It will execute `ng xi18n` and update `i18n/messages.xlf` file.
Then, you can check your new text

### To translate new localizable text

Find new localizable texts in `i18n/messages.xlf`, and copy the `<trans-unit>` elements into your language file, i.e. `i18n/messages.[locale].xlf`.
Then copy new `<source>` element as `<target>` element and translate text in the `<target>` element.

## Translation management

All translation data is stored in `i18n/` directory in project's root. It includes `locale_conf.json` configuration file and translation files for each language and its source, i.e. `messages.fr.xlf`, `messages.ja.xlf` or `messages.xlf`.

### Introducing new language

Copy `i18n/messages.xlf` for your locale as `i18n/messages.[xx].xlf`, e.g. `messages.zh.xlf` or `messages.kr.xlf`.
Then copy each `<source>` element as `<target>` element and translate text in the `<target>` element.

After preparation of new translation file, update `i18n/locale conf.json` file to add new entry as follows:

```
{"translations": [ "en", "fr" ]}
```
To add Japanese translation file, add `"ja"` into `"translations"` array.
```
{"translations": [ "en", "fr", "ja" ]}
```

## Build dashboard with translations

Run `npm run build`. Or to run dashboard with newly compiled language files immediately, run `npm run start:prod`.
