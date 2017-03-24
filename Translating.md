# Do you want to translate dng4ps-2 into your language?

Do you want to translate dng4ps-2 into your language? There is simple way to translate it.

1.  Search for and download the *.po file for your language (just select "Save link as" in right-click menu):

    * [de.po](https://github.com/crass/dng4ps2/blob/master/src/langs/de.po) - German translation
    * [en.po](https://github.com/crass/dng4ps2/blob/master/src/langs/en.po) - English translation
    * [es.po](https://github.com/crass/dng4ps2/blob/master/src/langs/es.po) - Spanish translation
    * [fi.po](https://github.com/crass/dng4ps2/blob/master/src/langs/fi.po) - Finnish translation
    * [it.po](https://github.com/crass/dng4ps2/blob/master/src/langs/it.po) - Italian translation
    * [nn.po](https://github.com/crass/dng4ps2/blob/master/src/langs/nn.po) - Norvegian translation
    * [pl.po](https://github.com/crass/dng4ps2/blob/master/src/langs/pl.po) - Polish translation
    * [ru.po](https://github.com/crass/dng4ps2/blob/master/src/langs/ru.po) - Russian translation
    * [zh.po](https://github.com/crass/dng4ps2/blob/master/src/langs/zh.po) - Chinese translation

2.  If the file for your language already exists, you have to translate only the untranslated strings. If you don't find your language's file in list, you have to translate all the strings in English translation (en.po).

3.  Structure of *.po file is very simple. It is -a plain text file. It consists of msgid and msgstr pairs:

        msgid "btnCancel" msgstr "Cancel"
        msgid "btnOk" msgstr "OK"
        msgid "btnExit" msgstr "Exit"

    You have to change only 'msgstr' part of pairs like this:

        msgid "btnCancel" msgstr "Отмена"
        msgid "btnOk" msgstr "OK"
        msgid "btnExit" msgstr "Выход"

4.  After translation, save your .po file __with Utf-8 coding__.  Then you can create a fork and make a pull request against your changes.  Alternatively, you can create an [anonymous gist](https://gist.github.com/) and create an issue with a link to the gist.
