## Walkthrough

All of the localizable messages in Marinara are contained in the [`messages.json`](https://github.com/schmich/marinara/blob/master/src/_locales/en/messages.json) file. See [PR #105](https://github.com/schmich/marinara/pull/105) for a successful translation example.

***------------------------------------- IMPORTANT -------------------------------------***

Only the `message` values in `messages.json` should be translated. The `description` values *should not* be translated.

***------------------------------------- IMPORTANT -------------------------------------***

An example walkthrough of translating to German, assuming you're on macOS:

1. Make sure the translation hasn't already been done. Check [`src/_locales`](https://github.com/schmich/marinara/tree/master/src/_locales) to see if there is an existing translation. Some translations are incomplete and could use attention.

2. [Fork this repository](https://help.github.com/articles/fork-a-repo/) and [clone your fork to your computer](https://help.github.com/articles/cloning-a-repository/).

3. Find your target language ID [in the table below](#language-ids). For German, the ID is `de`.

4. Copy the existing English messages to your new locale under `src/_locales`:
```
cd /path/to/marinara
cp -R src/_locales/en src/_locales/de
```

5. Translate the messages: `$EDITOR src/_locales/de/messages.json`. See the [translation notes](#translation-notes) for details.

6. _(Optional)_ Test your translations:
- If needed, [setup Chrome to run with your locale](https://developer.chrome.com/extensions/i18n#locales-testing)
- Install the Marinara extension from source:
  - Chrome > Extensions
  - Enable "Developer mode"
  - Click "Load unpacked extension..."
  - Browse to /path/to/marinara/src and open it

7. Update [`CONTRIBUTORS.md`](https://github.com/schmich/marinara/blob/master/CONTRIBUTORS.md) and add yourself to the list (real name or GitHub username).

8. [Commit](https://www.atlassian.com/git/tutorials/saving-changes) and [push](https://www.atlassian.com/git/tutorials/syncing#git-push) your changes
```
git add src/_locales/de
git commit -am "Add German translations."
git push
```

9. [Submit a pull request](https://help.github.com/articles/creating-a-pull-request/).

## Translation Notes

Where possible, the capitalization of messages should be preserved since some are used for titles and button text. Newlines (`\n`) should be preserved.

Example message:

```
"start_focusing": {
  "message": "Start Focusing",
  "description": "Menu entry to start a Focus session. Shown in the dropdown menu."
}
```

Only the `message` property needs to be translated. The `description` property just provides context and _does not_ need to be translated.

Some messages are parameterized and have variable placeholders. For example:

```
"pomodoro_count_many": {
  "message": "$count$ Pomodoros",
  "description": "Label for many Pomodoros. Shown on the expiration page.",
  "placeholders": {
    "count": {
      "content": "$1",
      "example": "10"
    }
  }
}
```

Like in the previous example, only the `message` property needs to be localized. `$count$` is a parameter and _should not_ be localized.

## Language IDs

ID | Language
-- | --
ar | Arabic
am | Amharic
bg | Bulgarian
bn | Bengali
ca | Catalan
cs | Czech
da | Danish
de | German
el | Greek
en | English
en_GB | English (Great Britain)
en_US | English (USA)
es | Spanish
es_419 | Spanish (Latin America and Caribbean)
et | Estonian
fa | Persian
fi | Finnish
fil | Filipino
fr | French
gu | Gujarati
he | Hebrew
hi | Hindi
hr | Croatian
hu | Hungarian
id | Indonesian
it | Italian
ja | Japanese
kn | Kannada
ko | Korean
lt | Lithuanian
lv | Latvian
ml | Malayalam
mr | Marathi
ms | Malay
nl | Dutch
nb | Norwegian
pl | Polish
pt_PT | Portuguese (Portugal)
pt_BR | Portuguese (Brazil)
ro | Romanian
ru | Russian
sk | Slovak
sl | Slovenian
sr | Serbian
sv | Swedish
sw | Swahili
ta | Tamil
te | Telugu
th | Thai
tr | Turkish
uk | Ukrainian
vi | Vietnamese
zh_CN | Chinese (China)
zh_TW | Chinese (Taiwan)
