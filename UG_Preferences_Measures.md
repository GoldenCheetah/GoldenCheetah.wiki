Preferences: Measures (New in v3.6)
***

_Select:_ `Tools -> Options...` to get to the 'Options' Popup on Windows or Linux, `GoldenCheetah -> Preferences...` on macOS.

GoldenCheetah v3.6 allows to define new time-dependent measures groups, and to add additional fields to builtin ones:

![Measures Config](https://user-images.githubusercontent.com/142876/103671834-5d4b9580-4f73-11eb-8046-c617ec90b83b.png)

Symbols are used in formulas, and Names are the translatable versions to show in the UI.

Units for both, metric and imperial settings, can be used together with the corresponding conversion factor to obtain the imperial units valued from the metric value.

CSV headers are used to identify the corresponding column when importing measures from CSV files, more than one can be included separated by commas.

Each Group is limited to 16 Fields.

This feature is a generalization of GoldenCheetah v3.5 Body/Hrv Measures, so the mechanisms to:
* import the new measures data from CSV
* add, delete and change measures data
* access measures data from formulas charts and APIs

are just the same, and they are documented in this wiki, a search for Measures may help: https://github.com/GoldenCheetah/GoldenCheetah/search?q=Measures&type=wikis

The new User Charts in v3.6 are specially useful to plot custom daily measures, an example available in CloudDB shows macronutrient distribution as % of energy intake and relative to body weight (g/kg) using Nutrition and Body measures groups.

BACK: [Preferences: Overview](https://github.com/GoldenCheetah/GoldenCheetah/wiki/UG_Preferences_Overview)