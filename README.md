# Kazakh Input Data

Language data for Kazakh input methods and NLP across three scripts:

- `kk-Arab` — Arabic script
- `kk-Cyrl` — Cyrillic script
- `kk-Latn` — Latin script

[Қазақша](README.kk.md) · [Русский](README.ru.md)

**[Live interactive demo](https://agisight.github.io/kazakh-input-data/)**

## Dataset

| Script | Lexicon | Bigrams | Trigrams | Word→emoji |
| --- | ---: | ---: | ---: | ---: |
| `kk-Arab` | 58,632 | 60,833 | 73,645 | 25 |
| `kk-Cyrl` | 90,052 | 40,002 | 4,861 | 244 |
| `kk-Latn` | 45,073 | 7,384 | 982 | 244 |

All text exports are UTF-8.

## Structure

```text
data/
├── kk-Arab/
├── kk-Cyrl/
└── kk-Latn/
```

Each script directory contains:

```text
lexicon/
  lexicon.txt
  lexicon.tsv
  lexicon.jsonl

ngrams/
  bigrams.tsv
  trigrams.tsv

emoji/
  word_to_emoji.tsv
  emoji_inventory.tsv

hunspell/
  <language_tag>.dic

metadata/
  metadata.json
```

## Canonical formats

The TSV files are the recommended canonical interchange format.

`lexicon.tsv`

```text
token    weight    state_id
```

`bigrams.tsv`

```text
token1    token2    weight
```

`trigrams.tsv`

```text
token1    token2    token3    weight
```

`word_to_emoji.tsv`

```text
token    emoji    emoji_id    group_id    state_id
```

The integer `weight` values are preserved as source ranking/cost values. They
should not be treated as literal corpus frequencies or probabilities unless the
original weighting formula is recovered.

## Hunspell

A flat `.dic` export is included for each script.

A verified `.aff` file is not included yet. Without `.aff`, these are word-list
dictionaries rather than full Hunspell morphological dictionaries.

## Derived models

ARPA, KenLM and other compiled language-model artifacts are not stored as
canonical repository data. They can be generated later from the canonical data
when an appropriate probability-estimation method is available.

## Interactive preview

A live interactive demo is available at:

**https://agisight.github.io/kazakh-input-data/**

The preview is a reference implementation showing how the datasets in this
repository can work together with keyboard layouts in an input-method UI.

It currently demonstrates:

- script switching between `kk-Arab`, `kk-Cyrl` and `kk-Latn`;
- prefix completion from the lexicon;
- next-word prediction from bigrams;
- contextual prediction from trigrams;
- word-to-emoji suggestions;
- source ranking weights;
- interactive on-screen keyboards;
- Shift, Backspace, Space, number and symbol layers;
- long-press alternatives where the source keyboard layout defines them.

The highest-ranked suggestion is shown in the center. While an unfinished word
is being typed and **Space autocomplete** is turned on (it is off by default),
pressing Space accepts the highlighted completion and inserts a
space. Next-word predictions are not accepted automatically by Space; they must
be selected explicitly.

### Keyboard layouts used by the demo

- **Arabic (`kk-Arab`)** — Kazakh Arabic / Töte jazu layouts from
  [`Agisight/ios-system-keyboard`](https://github.com/Agisight/ios-system-keyboard).
  The selector offers four variants, in recommended order:
  1. **Default** — the recommended default; the layout most widely used,
     unofficially, by Kazakhs in Xinjiang, China (today installed by hand
     through third-party `.exe` / `.dmg` packages). Physical keyboard.
  2. **Default Touch** — a complete touchscreen adaptation of Default for
     phones and tablets.
  3. **International** (the original layout) — QWERTY-based: type by the Latin
     letters printed on an ordinary keyboard. Intended for Kazakh speakers in
     Iran, the Middle East and other regions where QWERTY keyboards are common.
  4. **International Touch** — a complete touchscreen adaptation of
     International with the same character mapping.

  **By letter frequency** is also available as an experimental layout.
  All letters are available on the base or Shift layer.

  [Arabic variant details](https://github.com/Agisight/kazakh-input-data/blob/main/preview/README.md#kazakh-arabic-layout-variants).
- **Cyrillic (`kk-Cyrl`)** — the preview keyboard is adapted from the Keyman
  **Kazakh Basic** touch layout. The selector offers **4 rows** (four rows,
  40 visible letters), **3 rows** (ЙЦУКЕН with Kazakh long-press) and
  **Compact** (our experimental compact layout with 31 visible letters).
  The first two variants are labeled **Apple iOS-style** in the demo;
  implementation provenance and comparison limits are documented below.
  [Cyrillic variant details](preview/README.md#experimental-cyrillic-touch-variants)
  explain their mappings and hypothetical hold counts. The
  [Compact placement rationale](preview/README.md#placement-rationale-for-every-letter)
  covers every primary and long-press letter, modeled shares and deliberate
  familiarity/mnemonic tradeoffs.
- **Latin (`kk-Latn`)** — offers QWERTY4 (an additional Kazakh-letter row),
  QWERTY3 (26 visible letters with long-press alternatives), and experimental
  three-row variants with **29, 30 or 31 visible letters**. These preserve all
  26 QWERTY letters and expose progressively more Kazakh letters. **27 letters**
  is a good compact option: 27 visible letters in 10/10/7 rows, **w → ü, x → ş**,
  plus **ğ** immediately after **g**;
  **c** stays visible. Long-press on ü/ş restores w/x.
- **Desktop macOS (`kk-Latn`)** — uses experimental hardware adaptations from
  `Agisight/ios-system-keyboard`: ISO is the primary experimental geometry and
  ANSI is an optional adaptation for ANSI hardware. The underlying letter order
  is based on a government-published Kazakh Latin keyboard proposal from 2021.

The Latin layout is **not a finalized or standardized Kazakh Latin keyboard**.
Its alphabet, character set, casing and key placement require further research
and validation.

The [preview README](preview/README.md#experimental-latin-touch-variants)
documents the three variants, their row geometry, long-press mappings and
hypothetical frequency comparison. Fewer long-press events must be weighed
against narrower keys, shifted positions and actual typing errors.

The preview is a demo of the language data and keyboard behavior, not a
production input method or a keyboard-layout standard.
