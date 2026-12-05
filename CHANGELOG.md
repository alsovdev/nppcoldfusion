# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**На русском: [CHANGELOG.ru.md](CHANGELOG.ru.md)**

---

## [0.9.18] - 2026-12-06

### Fixed (Lexer & SQL Highlighting)

- **SQL `--` comments in cfquery** — added handler for `--` to EOL inside `<cfquery>` (excludes `-->` and `---`)
- **`#` operator precedence** — fixed toggle logic with explicit `inStringOrComment` guard; `#` no longer triggers inside strings/comments
- **Symmetric pushState/popState** — added bounds-checked lambdas for `stateHistory` stack; prevents silent overflow/underflow drift
- **Escaped quote handling** — fixed `''` and `""` in SQL: check `chNext` FIRST before open/close decision; use symmetric stack helpers
- **XML em-dash repair** — added `RepairXmlCommentDelimiters()` to detect/replace U+2014 in generated XML config
- **CFML comment delimiters** — changed XML `commentStart`/`commentEnd` to `<!---`/`--->` for proper Ctrl+Q wrapping

### Added

- CI guard against typographic dashes in `nppColdFusion.xml`
- Regression test `Long complex cfquery keeps markup` for WITH/VALUES/`::text`/`--`/cyrillic/escaped quotes

### Changed

- Bumped version to 0.9.18

---

## [0.9.17] - 2026-12-04

### Fixed (Code Review Issues — Medium Priority)

- **Magic number 24** — replaced with `Constants::NUM_STYLES` in `NamedStyles()`, `NameOfStyle()`, `DescriptionOfStyle()`
- **Uninitialized buffers** — `s[]` and `paddedText[]` now zero-initialized at function scope
- **Negative max calculation** — added `available >= 0` guard before using computed length
- **Duplicate buffer declarations** — removed from if/else branches, single declaration at function scope

## [0.9.16] - 2026-12-04

### Fixed (Code Review Issues)

- **Use-after-free in autocomplete** — fixed `.data()` on temporary `std::string` in `listAttributeValues()` and `listAllKeywords()` (CFMLPlugin.cpp)
- **Buffer overflow in currentCFTag** — added bounds checking before writing at `j` and `j+1` (nppColdFusion.cpp)
- **Null pointer dereference** — added `currentdoc` nullptr check before `LexAccessor` construction (CFMLPlugin.cpp)
- **Recursion protection** — added `thread_local` depth counter (max 10) in `OnSciCharAdded` to prevent stack overflow from nested `Colourise_Doc` calls
- **StyleId uniqueness** — compile-time static_assert prevents duplicate style IDs (Styles.h)

### Removed

- **Mercurial artifacts** — deleted `.flow`, `.hgignore`, `.hgtags` from repository
- **Stale .gitignore entries** — removed `sqlite3.dll`, `nppColdFusion.db3` references

## [0.9.15] - 2026-11-21

### Fixed

- **HTML comments in cfquery** — moved handling to comment handler (lines 646, 655); removed `!inCFQuery` exclusion, added string state guards (`_SINGLESTRING`, `_DOUBLESTRING`) to prevent false positives inside SQL string literals
- **Crash on editing SQL with HTML comments** — proper comment state machine now handles `<!-- ... -->` inside `<cfquery>` without falling through to tag parsing

### Removed

- **Unknown tag skipping for HTML comments** — no longer needed since comment handler processes them directly

## [0.9.14] - 2026-11-21

### Fixed

- **Crash on HTML comments in cfquery** — unknown tag skipping inside `<cfquery>` now properly handles HTML comment end (`-->`) to prevent infinite loop when `<!-- ... -->` appears in SQL
- **HTML comment consumption** — fixed `-->` consumption (3 chars) vs `>` (1 char) in cfquery tag skipping

### Added

- **Test coverage** — existing integration tests verify cfquery highlighting with custom tags

## [0.9.13] - 2026-11-20

### Fixed

- **cfreturn/cfset/cfif expression parsing** — skip attribute parsing for tags with expressions (`inCFSet`); prevents lexer from skipping over string literals in tag content
- **Crash protection** — added bounds checking to `stateHistory` stack (max 32 entries) for all push/pop operations

### Added

- **Integration test coverage** — existing string literal tests now pass with fixed attribute parsing

## [0.9.12] - 2026-11-19

### Fixed

- **CFML string literal handling** — fixed string state management in `cfreturn`, `cfset`, `cfif`, `cfelseif` tags; lexer now correctly maintains `CF_TAG` state after tag name, allowing proper entry/exit of `_SINGLESTRING`/`_DOUBLESTRING` states
- **Highlighting stops after quoted strings** — both single (`'`) and double (`"`) quotes inside CFML expressions no longer break subsequent syntax highlighting

### Added

- **Integration test for CFML string literals** — covers `cfreturn`, `cfset`, `cfif`, `cfelseif` with single and double quoted strings

## [0.9.11] - 2026-11-17

### Fixed

- **PostgreSQL `::cast` operator support in `<cfquery>`** — added recognition of `::type` cast syntax (e.g., `::text`, `::integer`, `::timestamp`) inside cfquery blocks; highlights as operator
- **Unknown tag handling inside `<cfquery>`** — custom tags (e.g., `<m:field_set>`, `<m:field>`) now treated as SQL text; lexer skips tag name and keeps `_DEFAULT`/`SQL_KEYWORD` state for proper SQL highlighting
- **Keyword lists now match source data** — all 4 keyword indices updated from `data/keywords.yaml` and `data/tags.yaml`:
  - Index 1: 151 CF tags (from `tags.yaml`)
  - Index 5: 59 JS keywords
  - Index 6: 571 SQL keywords
  - Index 7: 122 CSS keywords

### Added

- **SQL highlighting tests** (4 new integration tests):
  - Basic SQL in cfquery: `WITH`, `VALUES`, `SELECT`, `UPPER`, `TRIM`, `SUBSTRING`, `LENGTH`, `ORDER BY`, `DESC`
  - SQL functions and PostgreSQL casts: `CAST`, `::text`, `COALESCE`, `CASE`, `BETWEEN`, `GROUP BY`, `HAVING`
  - CTE and advanced SQL: window functions (`ROW_NUMBER() OVER`), `JOIN` types, `UNION ALL`
  - User example: custom tags `<m:field_set>`, `<m:field>`, `::text`, `to_char`, `extract`, `coalesce`, `CURRENT_TIMESTAMP`, `<cfqueryparam>`, CFML comments

### Changed

- **Plugin version** — 0.9.10 → 0.9.11 in `nppColdFusion.h`, `nppColdFusion.rc` (FILEVERSION/PRODUCTVERSION 0,9,11,0)
- **Test count** — 30 → 31 tests passing (7 lexer + 4 functions + 4 autocomplete + 16 integration)

## [0.9.10] - 2026-11-15

### Fixed

- **SQL keyword highlighting in `<cfquery>`** — complete keyword list (571 keywords) synced from `data/keywords.yaml`; includes CTE (`WITH`/`VALUES`), functions (`UPPER`, `TRIM`, `SUBSTRING`, `LENGTH`, `COALESCE`, `CASE`), casts (`CAST`, `::text`), window functions (`ROW_NUMBER() OVER`), joins (`INNER`, `LEFT`, `RIGHT`, `FULL`), set operations (`UNION`, `UNION ALL`)
- **Keyword lists now match source data** — all 4 keyword indices updated from `data/keywords.yaml` and `data/tags.yaml`:
  - Index 1: 151 CF tags (from `tags.yaml`)
  - Index 5: 59 JS keywords
  - Index 6: 571 SQL keywords
  - Index 7: 122 CSS keywords

### Added

- **SQL highlighting tests** (3 new integration tests):
  - Basic SQL in cfquery: `WITH`, `VALUES`, `SELECT`, `UPPER`, `TRIM`, `SUBSTRING`, `LENGTH`, `ORDER BY`, `DESC`
  - SQL functions and PostgreSQL casts: `CAST`, `::text`, `COALESCE`, `CASE`, `BETWEEN`, `GROUP BY`, `HAVING`
  - CTE and advanced SQL: window functions (`ROW_NUMBER() OVER`), `JOIN` types, `UNION ALL`

### Changed

- **Plugin version** — 0.9.9 → 0.9.10 in `nppColdFusion.h`, `nppColdFusion.rc` (FILEVERSION/PRODUCTVERSION 0,9,10,0)
- **Test count** — 27 → 30 tests passing (7 lexer + 4 functions + 4 autocomplete + 15 integration)

## [0.9.9] - 2026-11-15 (internal rebuild)

### Fixed

- **WordListSet Unicode corruption** — replaced `CharLowerA` (ASCII-only) with `SafeMakeLowerCase` loop that passes Unicode/Cyrillic through unchanged while lowercasing ASCII keywords
- **Empty keyword lists in XML** — populated all 4 keyword indices from `data/keywords.yaml` and `data/tags.yaml` (571 SQL, 59 JS, 122 CSS, 151 CF keywords)

### Added

- **CHANGELOG entries** for v0.9.9 (internal) and v0.9.10 (stable)

### Changed

- **Plugin version** — 0.9.8 → 0.9.9 → 0.9.10 in `nppColdFusion.h`, `nppColdFusion.rc` (FILEVERSION/PRODUCTVERSION 0,9,10,0)

## [0.9.8] - 2026-11-09

### Fixed

- **Autocomplete attribute sorting** — `listTagAttributes()` now returns attributes sorted alphabetically (case-insensitive) for proper prefix matching in Notepad++ autocomplete; fixes `cfloop` `collection` attribute not appearing
- **Bounds checks** — added `a > 0` guard for `sc.Forward(a-1)` in `hasReservedWord` branch (line 949) to prevent crashes on single-character input
- **Comment toggle** — XML config uses HTML comment style (`<!-- -->`) for Notepad++ toggle feature compatibility; lexer still highlights both HTML (`<!-- -->`, style 9) and CFML (`<!--- --->`, style 12) comments with different colors

### Changed

- **Plugin version** — 0.9.7 → 0.9.8 in `nppColdFusion.h`, `nppColdFusion.rc` (FILEVERSION/PRODUCTVERSION)
- **Dependencies** — added `<vector>` and `<algorithm>` includes to `nppCFShared.cpp` for attribute sorting

## [0.9.7] - 2026-11-04

### Fixed

- **Cyrillic/Unicode handling in lexer** — `IsAWordChar` now allows Unicode characters (≥0x80) as word characters; added `SafeMakeLowerCase` wrapper that only lowercases ASCII and passes Unicode through unchanged; prevents crashes when typing Cyrillic inside `<cfquery>`
- **SQL keyword highlighting inside `<cfquery>`** — implemented `DescribeWordListSets()` so Notepad++ sends keyword lists; `WordListSet()` stores lists; `Colourise_Doc` populates BlockType keywords from stored lists; `CFQueryBlock::validateforkeyword` now detects keywords in `_DEFAULT` state
- **cfelse/cfelseif autocomplete** — changed `closing_required: false` in `data/tags.yaml`; no longer generates `</cfelse>` or `</cfelseif>`
- **Array bounds** — increased `originallists`/`loweredlists` arrays from 10 to 31 to match `numWordLists = 31` (KEYWORDSET_MAX+1)
- **Syntax errors** — removed extra parentheses in `Colourise_Doc` (lines 1017, 1107)
- **Forward bounds checks** — added `a>0` guards on all `sc.Forward(a-1)` calls (8 locations) to prevent crashes on incomplete words

### Changed

- **Plugin version** — 0.9.6 → 0.9.7 in `nppColdFusion.h`, `nppColdFusion.rc` (FILEVERSION/PRODUCTVERSION)
- **Documentation** — clarified XML config must go to `%APPDATA%\Notepad++\plugins\config\nppColdFusion.xml` (only reliable path); updated README.md and README.ru.md

## [0.9.6] - 2026-11-03

### Added

- **Integration tests with real CFM/CFC files** from open source projects:
  - Taffy framework (atuttle/Taffy): 14 files including Application.cfc, resource CFCs, consumer examples
  - Lucee docs (lucee/lucee-docs): 4 files including build scripts
  - Lexer tokenizes all 18 fixtures without crashing
  - Tests verify CFML constructs: component, function, cfquery, cfargument, cfoutput, cfloop, cfset, cffile

- **Default styles in plugin** (works without XML):
  - Implemented `NamedStyles()`, `NameOfStyle()`, `DescriptionOfStyle()`, `TagsOfStyle()` in lexer
  - **24 style IDs** (0-23) matching nppColdFusion.xml exactly (with gaps at 11, 18, 20)
  - **22 styles** defined in XML with colors
  - If nppColdFusion.xml is missing, default colors from plugin are used

- **XML config file in same folder as DLL**:
  - Release structure changed: XML placed alongside DLL in x64/ and x86/ folders
  - Updated INSTALL.txt with new installation instructions
  - If XML missing, plugin uses built-in default colors

### Changed

- **Merged feature branches**: feat/boost-cleanup, feat/fix-review-issues, feat/v0.9.4-all-fixes
  - Boost completely removed from project
  - x64 crash fixed (TargetMachine=MachineX64 + export fix)
  - Review fixes applied: Instance() ref return, std::array revert, critical issues
  - P9-P11 fixes: naming consistency, string_view cache, BlockType::updateWordList
  - DLL renamed in release for unique asset names (x64, x86 suffixes)
  - db3 removed from release artifacts (legacy, not used)

### Test Coverage

- **27 tests passing** (7 lexer + 4 functions + 4 autocomplete + 12 integration)
- Doctest v2.4.11 (header-only, no external deps)
- Tests run on every push to master

## [0.9.2] - 2026-11-02

### Changed

- **Boost completely removed** from project:
  - Deleted `vs.proj/packages.config` (unused NuGet reference)
  - Removed all commented Boost imports/errors from `.vcxproj`
  - Removed commented `#include <boost/thread/thread.hpp>` from `CFMLPlugin.cpp`
- Build system cleaned: no NuGet dependencies required

## [0.9.1] - 2026-10-26

### Changed

- **Modern C++20 migration**: Removed Boost dependency entirely
  - `boost::shared_ptr` → `std::shared_ptr` with `std::make_shared`
  - `boost::to_lower` → `std::transform` + `std::tolower`
  - Commented out NuGet Boost imports in `.vcxproj`
- **Removed sqlite3.lib link dependencies** — SQLite used runtime-only via pre-generated `nppColdFusion.db3`
- **Fixed build configuration** for `Unicode Release|x64`:
  - Added missing `OutDir`/`IntDir` properties
  - Corrected GitHub Actions artifact paths to `x64/Unicode Release/`
- **Fixed corrupted range-based for loops** in `Colourise_Doc` function (lines 492, 853)
- **Generated missing artifacts**: `AutoCompleteData.h`, `nppColdFusion.db3`, `nppColdFusion.xml`

### Fixed

- GitHub Actions CI/CD now builds successfully on `windows-latest` + MSBuild
- No external NuGet dependencies required for build
- Build outputs to correct directory structure

## [0.8.4] - 2024-10-17 (pre-release / alpha)

### Added

- Rebuild for **x64** and **Notepad++ 8+** (Lexilla API)
- Modern C++20 standard support
- Auto-completion fixes (dropdown, int assertion)

### Known Issues

- No CI/CD — local build only in VSCode
- Missing README.md, CHANGELOG.md, LICENSE
- Marked as pre-release / alpha
- Assets not uploaded to GitHub Releases
- Not in official NPP Plugin List (Plugin Admin)
- Missing `sqlite3.dll` in distribution
- Missing `.def` file for exports

## [0.8.3 and earlier] - Legacy (Ben Bluemel, 2011-201x)

- Original plugin for Notepad++ 32-bit (≤ 7.5.9)
- Scintilla-based lexer (before NPP switched to Lexilla)
- SourceForge: https://sourceforge.net/projects/npp-plugins/files/NppColdFusion/