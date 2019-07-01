# 2.0.0 or later

## To show dashboard in your language.

Based on current browser locale the Dashboard can be displayed in one of the supported languages listed below. In case it does not work, make sure that your browser's locale is identified with correct language code.

| Language          | Code |
--------------------|------|
| English (default) | en   |
| French            | fr   |
| Japanese          | ja   |

## Introducing new localizable text

Localization is handled by [Angular](https://angular.io/guide/i18n).
Add `i18n` attribute into tag surrounding new text in Angular template html files.

### To update translation source file and translated files 

Run `npm run fix:i18n`. It will execute `ng xi18n` and `xliffmerge`, they will update `i18n/messages.*` files.
Then, you can check your new localizable text.

### To translate new localizable text

Find new localizable texts in `i18n/messages.*` files. New localizable texts would be copied from `<>`in `<trans-unit>` elements into your language file, i.e. `i18n/messages.[locale].xlf`.
Then copy new `<source>` element as `<target>` element and translate text in the `<target>` element.

## Translation management

All translation data is stored in `i18n/` directory in project's root. It includes `locale_conf.json` configuration file and translation files for each language and its source, i.e. `messages.fr.xlf`, `messages.ja.xlf` or `messages.xlf`.

### Introducing new language

1. Add your language code, e.g. `fr` or `ja`, into `"languages"` array of `"xfillmergeOptions"` in `package.json` file.
2. Run `npm run fix:i18n`. Then translation file for your language, e.g. `i18n/messages.fr.xlf` would be generated.
3. Open your language file and translate texts in `<target>` element into your language.

After preparation of new translation file, update `i18n/locale conf.json` file to add new entry as follows:

```
{"translations": [ "en", "fr" ]}
```
To add Japanese translation file, add `"ja"` into `"translations"` array.
```
{"translations": [ "en", "fr", "ja" ]}
```

At last, please create Pull Request and submit it to `kubernetes/dashboard`.

## Build dashboard with translations

Run `npm run build`. Or to run dashboard with newly compiled language files immediately, run `npm run start:prod`.
