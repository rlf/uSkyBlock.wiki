# OBSOLETE SHOULD BE UPDATED TO REFLECT CHANGES IN i18n SUPPORT

Since translations are done by volunteers, sometimes the language support will be missing certain translations.

Or, perhaps you just want to change the wording of one of the texts.

Starting with v2.4.1 we support messages in .properties files, located in the uSkyBlock data-folder.

Example below:

Changing english sentences (`messages_en.properties`)
```properties
\u00a7a\u00a7lReturn\ Home=\u00a7a\u00a7lGo\ Home

Change\ Island\ Biome=Change \u00a7bBiome 
```
**Note:** The formatting character § must be typed as unicode-code `\u00a7`, also note, that any spaces in the key, have to be escaped using `\`.

For a complete list of supported keys, you can look at https://github.com/rlf/uSkyBlock/blob/master/src/main/po/keys.pot, all `msgid`s are supported as keys to the properties file.

For suggestions on escaping (why doesn't this work), you can take a look inside the jar, under the `us/talabrek/ultimateskyblock/i18n` folder.

**Note:** The default language (`en`) is empty, since those keys are not translated, but all the other language-files also contain the english keys.

The jar can be opened using most sensible zip-programs out there. I suggest `jar` that comes with the Java SDK.

I.e.
```
jar xvf uSkyBlock.jar us/talabrek/ultimateskyblock/i18n/*.properties
```