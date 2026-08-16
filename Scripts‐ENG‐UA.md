# Scripts

Description of every file in the repository - what it does, when to use it, how to run it.

## `0-translate_rivals.py`

The main auto-translation script. Takes a JSON structured as `namespace -> {key: english_text}` and translates every string into Ukrainian.

**Translator chain:** DeepL (`DEEPL_API_KEYS`, primary - if any keys are configured) -> Gemini (`gemini-flash-lite-latest`, once DeepL keys run out or fail) -> Google Translate (last resort).

**Choosing translators:** DeepL translates much faster than Gemini, at a slight quality cost. Gemini is free but noticeably slower due to rate limits. Google Translate is a true last resort - both quality and speed are worse than the other two. **Recommended combo: DeepL + Gemini** - if you don't have DeepL keys, leave `DEEPL_API_KEYS` empty in `.env` and the script will go straight to Gemini.

**Markup protection:** placeholders (`{PlayerName}`, `{key=Value}`) and UE richtext tags (`<Debuff>...</>`, `<imgtext id="Icon_X">...</>`) are never translated or broken - the script detects matching tag pairs (including attributes like `id="..."`) and passes them separately from the text, then reassembles them afterward.

**Configuration:** `.env` file (`GEMINI_API_KEY`, `DEEPL_API_KEYS` comma-separated). See `.env-example`.

**Usage:**
```
python scripts/0-translate_rivals.py [to_translate.json] [existing_uk.json] [output.json]
```
All three arguments are optional. First is the file with strings to translate, second is your existing translation (kept as-is where already translated), third is where to save the merged result - can be the same file as the second argument to update it in place. Also writes `translated_uk.json` next to the script as a resumable cache of newly translated strings.

## `0-mergeloc.py`

Merges an old translation database with a fresh `Game.json`. The old database can be either a CSV (columns `key, source_uk, ...`, key formatted as `namespace::key`) or a JSON in the same shape as `Game_uk_merged_v2.json` (`namespace -> {key: uk_text}`) - the script detects the format from the file extension. Writes two files: a CSV with columns `full_key, namespace, key, source_en, existing_uk, needs_translation` (full report, `needs_translation=YES` marks rows missing from the old database), and a `to_translate.json` containing only the missing keys, ready to feed straight into `0-translate_rivals.py`.

Used whenever the game updates with new keys, or when merging a translation from another source (e.g. this project's own `Game_uk_merged_v2.json` when updating after a patch).

**Usage:**
```
python scripts/0-mergeloc.py Game.json Game_uk_merged_v2.json merged_for_translation.csv to_translate.json
```

## `0-build_csv.py`

Converts `Game_uk_merged_v2.json` into the CSV format `UnrealLocres.exe import` expects (`key,source,target`, key formatted as `namespace/key`), pulling the English `source` column from `Game.json`. Run this before every `.locres` build (Step 4) - the CSV is a static snapshot, it does not update itself when the JSON changes.

**Usage:**
```
python scripts/0-build_csv.py Game.json Game_uk_merged_v2.json Game_full_translated.csv
```

## `0-Fill_translation.py`

Helper script: takes a CSV (first column is a key formatted as `namespace/key`) and a JSON of translations, fills in the third CSV column by matching keys. Used to sync an existing CSV template (e.g. for `UnrealLocres.exe import`) with fresh data from `Game_uk_merged_v2.json` without manually rebuilding the CSV from scratch.

**Usage:**
```
python scripts/0-Fill_translation.py Game.csv Game_uk_merged_v2.json Game_translated.csv
```

## `0-bruh.py`

CSV filter: keeps only rows where the `source` column is mostly Latin/Cyrillic script (rejects rows with more than 5% "foreign" characters - i.e. Chinese/Korean/Japanese text). Left over from an early stage of the project, when the full game dump was extracted with `UEExtractor --all` without splitting by language culture, mixing text from every language together.

**Usage:**
```
python scripts/0-bruh.py MarvelRivals_full.csv MarvelRivals_english_only.csv
```

## Data files (not scripts)

- **`Game.json`** - original English game text, `namespace -> {key: text}`. Source for translation, never edited manually.
- **`Game.locres`** - the same text, binary UE format. Base file for patching via `UnrealLocres.exe import`.
- **`Game_uk_merged_v2.json`** - the translation, the project's single source of truth. All manual fixes go here.
- **`.env-example`** - template for `.env` (translator API keys).
- **`requirements.txt`** - Python dependencies (`pip install -r requirements.txt`).

For how all these files and scripts fit together into the full pipeline (from extracting the game to a finished `.pak`), see the [Localization Guide](Для-модоробів) page.

---

# Скрипти

Опис кожного файлу в репозиторії - що робить, коли використовувати, як запускати.

## `0-translate_rivals.py`

Головний скрипт автоперекладу. Бере JSON зі структурою `namespace -> {key: англ_текст}` і перекладає кожен рядок на українську.

**Ланцюжок перекладачів:** DeepL (`DEEPL_API_KEYS`, основний - якщо є хоч один ключ) → Gemini (`gemini-flash-lite-latest`, коли DeepL-ключі вичерпались або недоступні) → Google Translate (останній резерв).

**Який перекладач обрати:** DeepL перекладає значно швидше за Gemini, ціною трохи нижчої якості. Gemini безкоштовний, але помітно повільніший через обмеження на кількість запитів. Google Translate - справжній крайняк: і якість, і швидкість гірші за обидва інші. **Рекомендована комбінація: DeepL + Gemini** - якщо DeepL-ключів немає, просто лиши `DEEPL_API_KEYS` порожнім у `.env`, і скрипт одразу піде через Gemini.

**Захист розмітки:** плейсхолдери (`{PlayerName}`, `{key=Value}`) і UE-richtext теги (`<Debuff>...</>`, `<imgtext id="Icon_X">...</>`) не перекладаються і не ламаються - скрипт розпізнає парні теги (включно з атрибутами типу `id="..."`) і передає перекладачу окремо від тексту, а потім збирає назад.

**Налаштування:** `.env` файл (`GEMINI_API_KEY`, `DEEPL_API_KEYS` через кому). Приклад - у `.env-example`.

**Запуск:**
```
python scripts/0-translate_rivals.py [to_translate.json] [наявний_переклад.json] [куди_зберегти.json]
```
Усі три аргументи необов'язкові. Перший - файл з рядками на переклад, другий - твій наявний переклад (те, що вже перекладено, лишається без змін), третій - куди зберегти результат мержу (можна вказати той самий файл, що й другий аргумент, щоб оновити на місці). Також пише `translated_uk.json` поруч зі скриптом - кеш нових перекладів, підтримує resume при перезапуску.

## `0-mergeloc.py`

Мержить стару базу перекладу зі свіжим `Game.json`. Стара база може бути або CSV (колонки `key, source_uk, ...`, ключ у форматі `namespace::key`), або JSON у форматі `Game_uk_merged_v2.json` (`namespace -> {key: переклад}`) - скрипт сам розпізнає формат за розширенням файлу. Зберігає два файли: CSV зі стовпцями `full_key, namespace, key, source_en, existing_uk, needs_translation` (повний звіт, `needs_translation=YES` позначає рядки, яких немає у старій базі) і `to_translate.json` - лише відсутні ключі, готові одразу згодувати `0-translate_rivals.py`.

Використовується щоразу, коли гра оновлюється новими ключами, або при мержі перекладу з іншого джерела (наприклад, власного `Game_uk_merged_v2.json` цього проєкту після виходу патчу).

**Запуск:**
```
python scripts/0-mergeloc.py Game.json Game_uk_merged_v2.json merged_for_translation.csv to_translate.json
```

## `0-build_csv.py`

Конвертує `Game_uk_merged_v2.json` у формат CSV, який очікує `UnrealLocres.exe import` (`key,source,target`, ключ у форматі `namespace/key`), беручи англійський `source` з `Game.json`. Запускай перед кожною збіркою `.locres` (Крок 4) - CSV статичний знімок, він не оновлюється сам, коли міняється JSON.

**Запуск:**
```
python scripts/0-build_csv.py Game.json Game_uk_merged_v2.json Game_full_translated.csv
```

## `0-Fill_translation.py`

Допоміжний скрипт: бере CSV (перший стовпець - ключ у форматі `namespace/key`) і JSON з перекладами, підставляє переклад у третій стовпець CSV за збігом ключа. Використовується, коли потрібно синхронізувати вже існуючий CSV-шаблон (наприклад для `UnrealLocres.exe import`) зі свіжими даними з `Game_uk_merged_v2.json`, не перегенеровуючи CSV з нуля вручну.

**Запуск:**
```
python scripts/0-Fill_translation.py Game.csv Game_uk_merged_v2.json Game_translated.csv
```

## `0-bruh.py`

Фільтр CSV: залишає тільки рядки, де колонка `source` написана переважно латиницею/кирилицею (відкидає рядки з понад 5% "чужих" символів - тобто китайський/корейський/японський текст). Лишився з ранньої стадії роботи, коли повний дамп гри витягувався інструментом `UEExtractor --all` без розбору по мовних культурах і містив упереміш весь текст усіх мов одразу.

**Запуск:**
```
python scripts/0-bruh.py MarvelRivals_full.csv MarvelRivals_english_only.csv
```

## Файли даних (не скрипти)

- **`Game.json`** - оригінальний англійський текст гри, `namespace -> {key: текст}`. Джерело для перекладу, ніколи не редагується вручну.
- **`Game.locres`** - той самий текст, бінарний UE-формат. База для патчингу через `UnrealLocres.exe import`.
- **`Game_uk_merged_v2.json`** - переклад, головне джерело істини всього проєкту. Усі ручні виправлення вносяться сюди.
- **`.env-example`** - шаблон для `.env` (API-ключі перекладачів).
- **`requirements.txt`** - Python-залежності (`pip install -r requirements.txt`).

Детальніше про те, як усі ці файли й скрипти складаються в повний пайплайн (від екстракції гри до готового `.pak`) - на сторінці [Для модоробів](Для-модоробів).
