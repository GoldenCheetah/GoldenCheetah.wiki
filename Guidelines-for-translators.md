## Introduction
No programming skills are needed to translate GoldenCheetah and translation testing can be done using the last development builds, there is no need to build by yourself, but  familiarity with GoldenCheetah as a user is very important.

Currently supported languages (* marks the less updated for v3.5):

* French
* Japanese*
* Portuguese (Brazil)*
* Italian
* German
* Russian
* Czech
* Spanish
* Portuguese*
* Chinese (Simplified)    
* Chinese (Traditional)

The corresponding files in the source distribution:

* Resources/translations/gc_fr.ts
* Resources/translations/gc_ja.ts
* Resources/translations/gc_pt-br.ts
* Resources/translations/gc_it.ts
* Resources/translations/gc_de.ts
* Resources/translations/gc_ru.ts
* Resources/translations/gc_cs.ts
* Resources/translations/gc_es.ts
* Resources/translations/gc_pt.ts
* Resources/translations/gc_zh-cn.ts
* Resources/translations/gc_zh-tw.ts

Even when these files are text and could be modified using any text editor there is a tool in QT (linguist) to help in the process which is recommended.

## What do you need?
Install the last development version for your OS from https://github.com/GoldenCheetah/GoldenCheetah/releases to test your work.
Download the source code from the same place to access the translation file (at the location listed above)

Install QT for your OS from: https://www.qt.io/download/ to use the linguist tool, for Windows you can download and install just the linguist tool from: [https://download.qt.io/linguist_releases/](https://download.qt.io/linguist_releases/)


## Translating GoldenCheetah with Qt Linguist

Qt Linguist allows you to translate GoldenCheetah's user interface
and review each string in the context in which it is used.

### How to Create a Translation

1. Open **Qt Linguist**.
2. Open the translation file `File > Open...`(`.ts`) for your preferred language
   from the list above.

    > Example: gc_de.ts

3. Translate the strings, taking into account the context in which
   they are used.
4. Save your changes via `File > Save`.
5. Select `File > Release` or `File > Release As` to generate
   the compiled translation file (`.qm`).

> [!IMPORTANT]
> The compiled translation file (`.qm`) must have the same base name
> as the source translation file (`.ts`).
>
> Example: `gc_de.ts`, `gc_de.qm`

### Additional Resources

For more information on how to use Qt Linguist, refer to the
[Qt Linguist Manual for Translators](https://doc.qt.io/qt-5/linguist-translators.html).

## Testing a Translation in GoldenCheetah

At startup, GoldenCheetah uses the language configured under
`Tools > Options > Language`. Changing the language requires a restart.

GoldenCheetah first looks for a compiled translation file (`.qm`) in its
home directory, following the naming conventions described above.
If no matching file is found, the built-in translation is used.

### How to Test Your Translation

1. Open your translation file (`.ts`) in **Qt Linguist**.
2. Select `File > Release` to generate the compiled translation file (`.qm`).

   > Example: `gc_de.qm`

3. In **GoldenCheetah**, go to `Help > About` to locate the home directory.
4. Copy the generated `.qm` file into the GoldenCheetah home directory,
   alongside your athlete folders.
5. In **GoldenCheetah**, select the language you want to test under
   `Tools > Options > Language`.
6. Restart GoldenCheetah to test your translation.

> [!IMPORTANT]
> Place the `.qm` file directly in the GoldenCheetah home directory,
> **not inside an athlete folder**.

### Restoring the Built-in Translation

To restore the built-in translation, remove the custom `.qm` file
from the GoldenCheetah home directory and restart GoldenCheetah.

## How to contribute your translation?

Once your work is complete and tested you can contribute the .ts file to be incorporated to the source distribution and in the next builds, only that file is needed and you can open a [new issue on github](https://github.com/GoldenCheetah/GoldenCheetah/issues/new) to attach the compressed (zip) file or, 

## How update the translation files to consider new texts?

When new texts are included or modified in the source code existing translation files can be updated to include them preserving existing translations, including obsolete ones to be used as hints:
```
cd src
lupdate src.pro

```
Also you can update the translation file by removing any obsolete texts preserving only currently used strings for a cleaner translation file:
```
cd src
lupdate src.pro -no-obsolete 
```

If some texts cannot be translated even after updating translation files report the issue for developers to fix it.

## How to add a new language?

To add a new language requires to generate a new translation file using lupdate tool from Qt and to make some changes to the source code as shown in this commit: [Added Dutch translation](https://github.com/GoldenCheetah/GoldenCheetah/pull/2093/commits/0f1fd2c11c765d1aef849231b0a22331647e5280), if you want to add a new language but you are not a developer we are willing do that part so you can concentrate on the translation part.