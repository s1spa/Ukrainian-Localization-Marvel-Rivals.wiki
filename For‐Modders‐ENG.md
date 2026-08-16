# For Modders

A detailed guide to the whole translation pipeline - for anyone who wants to continue this project, or build a localization for another game using the same method.

> If you're preparing a translation for **another** Unreal Engine game - Steps 1-4 will work almost unchanged, Step 5 (packaging/installation) will need to be figured out separately for that specific game (see the note at the end).

> A detailed description of each script separately (what it does, how to run it) - see the [Scripts](Скрипти) page.

> If you use resources from this repository (scripts, method, translation) in your own project - please credit the author and link back to [this repository](../../).

## Tools

Download separately, not included in the repository:

- **[FModel](https://fmodel.app/)** - extracting `Game.locres`/`Game.json` from the game
- **[UnrealLocres](https://github.com/akintos/UnrealLocres)** - patching `.locres` from CSV
- **[repak-rivals](https://github.com/natimerry/repak-rivals)**, specifically **`repak_cli`** (the legacy CLI - `repak-gui`/`retoc-rivals-cli` don't work for the legacy pak format needed here). Later releases no longer include this separate CLI, grab version **v3.2.2** specifically: [repak_cli-x86_64-pc-windows-msvc.zip](https://github.com/natimerry/repak-rivals/releases/download/v3.2.2/repak_cli-x86_64-pc-windows-msvc.zip)
- Python 3 + dependencies from [`requirements.txt`](../blob/main/requirements.txt) (`pip install -r requirements.txt`)
- The game's AES key (public, known by the modding community): `0C263D8C22DCB085894899C3A3796383E9BF9DE0CBFB08C9BF2DEF2E84F29D74`

## Step 1. Extracting the original

Open FModel, point it at the game directory, paste in the AES key. **Make sure to set the load mode to "All"** (not just `pakchunkLocres-Windows.pak`) - that separate pak is outdated and doesn't contain fresh seasonal content. In "All" mode, FModel merges every game archive together and shows the current actual state.

Find `Marvel/Content/Localization/Game/en/Game.locres`, export:
- the `.locres` itself (raw binary) - save as `Game.locres`
- the same content as JSON (namespace → key → text) - save as `Game.json`

Both files are an immutable base - `Game.json` is never edited by hand.

> **Important:** don't use the `Game.json`/`Game.locres` from this repository directly to continue the work - they're frozen at the last commit and may already be outdated (the game updates, keys change). Always extract a fresh pair yourself, as described above. The only file from the repo you actually need to continue translating is `Game_uk_merged_v2.json` (the translation itself), which you then merge with a fresh `Game.json`.

## Updating the translation after a game patch (or forking for another game)

The game shipped a new patch (new keys appeared), or someone forked this project or took this method for another game and wants to continue an existing translation - in either case, **there's no need to translate everything from scratch**. Use `0-mergeloc.py`:

1. Extract a fresh `Game.json` (Step 1 above) - the current, complete list of the game's keys.
2. Open a terminal (PowerShell/cmd), `cd` into the repository root (where your `Game.json`/`Game_uk_merged_v2.json` live), and run:

```
python scripts/0-mergeloc.py Game.json Game_uk_merged_v2.json merged_for_translation.csv
```

The second argument (i.e. the second one after `Game.json` in the command above - in the example that's `Game_uk_merged_v2.json`) can be an existing translation database as either a CSV (`key`/`source_uk`) or directly as JSON in the `Game_uk_merged_v2.json` shape - the script detects the format from the file extension.

The script matches old keys against new ones and saves two files:
   - `merged_for_translation.csv` - a full report for every key, with a `needs_translation` column (`NO` - translation unchanged, `YES` - key is new/missing from the old database)
   - `to_translate.json` - an already-filtered list of **only** the missing keys (`needs_translation=YES`) - exactly the format `0-translate_rivals.py` expects

3. Move on to Step 2 (translation) and feed it `to_translate.json` - `0-translate_rivals.py` will only translate the new lines, save the result to JSON itself, and merge it into `Game_uk_merged_v2.json` itself.

This way only genuinely new lines get translated, not the entire array (60,000+ lines) every time - saving both time and API budget.

## Step 2. Translation

1. Copy `.env-example` to `.env`, fill in your keys (`GEMINI_API_KEY` required, `DEEPL_API_KEYS` optional - comma-separated, no spaces).
2. If you haven't already from the previous step - produce a `to_translate.json` (via `0-mergeloc.py` if you're updating an existing translation).
3. Run the script from the project folder in a terminal, passing your files as arguments:

```
python scripts/0-translate_rivals.py to_translate.json Game_uk_merged_v2.json Game_uk_merged_v2.json
```

Three arguments (all optional), respectively: the file with lines to translate, your existing translation (the source of what's already translated and stays untouched), and where to save the result - you can point it at the same `Game_uk_merged_v2.json` to update it in place.

The script translates via DeepL (if `DEEPL_API_KEYS` is set - faster, slightly higher quality) falling back to Gemini (noticeably slower due to request limits) and then to Google Translate (last resort - worse on both quality and speed). Placeholders (`{Name}`) and UE tags (`<Tag>...</>`, including attributes like `id="..."`) are protected from translation. The result is saved straight to JSON and merged with the existing translation - nothing needs to be converted separately.

**On API limits:**
- **DeepL** gives a free key good for **~1,000,000 characters** per account. Translating Marvel Rivals in full (~2.7 million characters) took **3 keys totaling ~2.5 million characters** - and even that wasn't enough, the remainder had to be finished off via Gemini. Register several free accounts if you're translating a large game.
- **Gemini** isn't fully free either, but its free tier is much more generous than DeepL's - with one caveat: the limit depends heavily on the specific model. `gemini-flash-lite-latest` has a much higher free daily request quota than, say, the regular `gemini-flash-latest` (whose limit can bottleneck at literally ~20 requests/day).

This is exactly why it's **strongly recommended to have both** keys (DeepL + Gemini) on hand, rather than relying on just one.

## Step 3. Manual proofreading

The most important and longest stage. Machine translation systematically mixes up context (e.g. `CLAIM` as a "collect reward" button got translated as "ПРЕТЕНЗІЯ" - the legal sense of "claim"), doesn't know UI length limits (text overflows past its box), and occasionally breaks tags/placeholders. Examples of real bugs found and fixed - see [`CHANGELOG.md`](../blob/main/CHANGELOG.md).

**A practical work cycle** that works better in practice than reading through the whole JSON manually:
1. Pack the current translation into a `.pak` (Steps 4-5) and install it in the game.
2. Play, take screenshots of problem spots - note **which menu/mode/screen** you saw the error on (this makes finding the right key much easier).
3. Find the matching key in `Game_uk_merged_v2.json` (search by the Ukrainian text from the screenshot) and fix it by hand directly in the JSON.
4. If you made changes - **make sure to regenerate the CSV** (Step 4) before the next `.locres` build. The CSV doesn't update itself, it's a static snapshot of the JSON at generation time.
5. Repeat the cycle until you stop finding new issues.

## Step 4. Building the `.locres`

First build the CSV from `Game_uk_merged_v2.json` (needs the `key,source,target` format, key formatted as `namespace/key`):

```
python scripts/0-build_csv.py Game.json Game_uk_merged_v2.json Game_full_translated.csv
```

Then generate the `.locres`:

```
UnrealLocres.exe import "Game.locres" "Game_full_translated.csv" -o "Game_uk_vN.locres"
```

Important: this **patches** the original `Game.locres`, preserving all internal metadata - generating one from scratch caused strange in-game bugs (e.g. Chinese text showing up in the shop where it shouldn't have).

**This takes a while.** On the full file (60,000+ lines) the command can run for **up to 20 minutes**, with no progress indicator whatsoever - the console just sits there with no output. That's normal, not a hang - just wait for the `.locres` file to appear.

## Step 5. Packaging

1. Create the folder structure the game expects, and place two files in it:
```
ModStaging/Marvel/Content/Localization/Game/en/Game.locres   <- your Game_uk_vN.locres, RENAMED to Game.locres
ModStaging/Marvel/Content/Localization/Game/en/Game.json     <- the untouched original Game.json
```
Both files are required together - without `Game.json`, something in the game breaks (the exact reason hasn't been pinned down). The `.locres` file inside this structure must be named exactly `Game.locres`, not `Game_uk_vN.locres`.

2. Package it specifically with `repak_cli` version **v3.2.2** ([direct download link](https://github.com/natimerry/repak-rivals/releases/download/v3.2.2/repak_cli-x86_64-pc-windows-msvc.zip) - later releases no longer include this separate CLI; the GUI version and `retoc-rivals-cli` **don't work** for this task, they produce an empty/broken result). You can try newer versions of the repo - it didn't work out cleanly for me, so I stuck with the old one, but you might have better luck:

```
repak.exe --aes-key 0C263D8C22DCB085894899C3A3796383E9BF9DE0CBFB08C9BF2DEF2E84F29D74 pack "ModStaging" "Ukrainian_lang_9999999_P.pak" --version V11 --compression Oodle
```

This is a **legacy pak**, not IoStore (the original `pakchunkLocres` in the game is legacy too).

**Gotcha:** `repak.exe` writes a `patched_files` housekeeping file back into the `ModStaging` folder after every packaging run. Delete it before the next run - otherwise it'll end up inside the next `.pak` too.

## Common pitfalls

- The filename **must** end in `_P.pak` - without this suffix the game ignores the pak entirely.
- The game blocks unsigned mods - you need the [UTOC Signature Bypass Patch](https://www.nexusmods.com/marvelrivals/mods/2940), otherwise no mod will load at all.
- The game's client language must be set to **English** - the mod overrides that specific locale.
- `retoc-rivals-cli`/IoStore tools **don't work** for this task - `Game.locres` is packaged as a legacy pak, and running it through an IoStore converter produces an empty result (0 assets).

## For other games

Steps 1-4 (extraction via FModel, translation, proofreading, `.locres` build) will work for any Unreal Engine game using the standard `.locres` format. Step 5 (packaging and installation) is game-specific: the AES key, the pak archive format (legacy/IoStore), whether the game has anti-cheat and how to work around it - all of that will need to be figured out again, usually through that specific game's modding Discord community.
