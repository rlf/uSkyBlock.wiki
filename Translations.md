The uSkyBlock uses gettext for generating translations for different languages.

This tool helps us to keep track of strings within the source-code, and extracts them for translation.

# Translating to another language

* Copy the keys.pot file, and rename it to `<language-code>.po`
  * The latest `keys.pot` can always be found in [src/main/po/keys.pot](https://github.com/rlf/uSkyBlock/blob/master/src/main/po/keys.pot)
  * The language-code is the [ISO-639-1](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) code.
* Open the newly created .po file in a text-editor or a po-editor
* Edit the headers, to reflect the language and other state of the translation
```
msgid ""
msgstr ""
"Project-Id-Version: v2.3-HF3\n"
"Report-Msgid-Bugs-To: https://github.com/rlf/uSkyBlock/issues\n"
"POT-Creation-Date: 2015-04-17 08:45+0200\n"
"PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
"Last-Translator: Mikey Mouse <Mikey.Mouse@Disney.Com>\n"
"Language-Team: LANGUAGE <LL@li.org>\n"
"Language: nl\n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=UTF-8\n"
"Content-Transfer-Encoding: 8bit\n"
```
Of special concern is the `Language:` and the `Report-Msgid-Bugs-To:`.

Now you can use your favourite po-editor to translate all the `msgstr` entries in the .po file.

**Good Suggestions:**
* [Loco](https://localise.biz/free/poeditor) - Free online po-editor
* [POEdit](http://poedit.net/) - Windows/Mac/Linux client
* [Gted](http://www.gted.org/) - Eclipse Plugin

*Note:* Never touch or translate the `msgid`s.

Once the .po file has been translated, post the .po file back to uSkyBlock, by either:
* create a pull-request to get it added to the official-release.
* paste it to pastebin, and create an issue on GitHub linking to it
* paste it to pastebin, and create a forum post on Spigot linking to it
* create an issue on GitHub, and attach the .po file to it

Once the .po file has been approved and merged to the uSkyBlock master, the translations will be available in the next release.