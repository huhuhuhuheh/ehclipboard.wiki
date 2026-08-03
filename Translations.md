> [!WARNING]
> The program does not auto-detect anything you change to the ini files until you restart the program/script, this is something if i fix it or not on future versions

The program comes with 4 languages, English (US), Español (España), 日本語 and Português (Brasil), however if you are running from either the Microsoft Store Version, The python script, or any version from the desktop app that is v0.1.6 or older then you only have One Language: English (US) after running the program, you are freely able to translate with whatever you want

if you want to collaborate on translating Eh's Clipboard to your language (Or Request One) Go to [Crowdin](https://crowdin.com/project/EhClipboard/)!

# Translating the program

Those are located over at `%APPDATA%\eh\eh's Clipboard\lang`, `%LOCALAPPDATA%\Packages\ehehehuh.EhsClipboard_sej4jkmpyv8hg\LocalCache\Roaming\eh\eh's Clipboard\lang` If with the Microsoft Store Version or by clicking the program icon --> "Edit Program's settings" --> "Open Languages Folder" if you select it to a custom path during installation

Translations are on .ini files, as filenames "`en-US.ini`" (`en` being english, `us` for united states)

![Language Folder](https://github.com/user-attachments/assets/d56b0b6e-1b4e-4cc1-9ea5-9831298be9bd)


Normally, this is what it should like:

![en-us](https://github.com/user-attachments/assets/1d903e86-62ca-4d51-be06-1b4d668bc730)


When Translating, do note of the things:

- If you are translating to your language or other language, please ensure you change `LangNameDisplay` to the exact language you want to translate and save to the exact ini file for that language, for example Japanese, you have to put `LangNameDisplay = English (US)` to `LangNameDisplay = 日本語 (日本)` and save it as `ja-jp.ini` so the program can know that

- When translating `PositionerInstructions` please respect the line break that's on it, this ensures the program can read it correctly, otherwise you may get an "Failed to parse, Source Contains parsing errors" error

<img width="395" height="224" alt="image" src="https://github.com/user-attachments/assets/5bca02a9-3e84-4ffc-af45-cc7085e9c85c" />

- Do not translate the placeholder strings, leave as it is while translating, that's handled by the program