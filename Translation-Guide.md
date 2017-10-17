For example, if you want to add translations for German:

0. Reply to this issue and let others know that you're working on the translation
1. [Fork this repository](https://help.github.com/articles/fork-a-repo/) and [clone your fork to your computer](https://help.github.com/articles/cloning-a-repository/)
2. Find your target language ID in the table below (for German, the ID is `de`)
3. Copy the existing English messages to your new locale under `src/_locales`:
```
cd /path/to/marinara
cp -R src/_locales/en src/_locales/de
```
4. Edit the translations: `$EDITOR src/_locales/de/messages.json`
5. _(Optional)_ Test your translations:
- If needed, [setup Chrome to run with your locale](https://developer.chrome.com/extensions/i18n#locales-testing)
- Install the local Marinara extension
- ...
6. [Commit](https://www.atlassian.com/git/tutorials/saving-changes) and [push](https://www.atlassian.com/git/tutorials/syncing#git-push) your changes
```
git add src/_locales/de
git commit -am "Add German translations."
git push
```