# Personal Vocabulary Format (PVF) v1.0

> 🇷🇺 [Русская версия](README.ru.md)

## Overview

**PVF (Personal Vocabulary Format)** is a universal open format for exchanging personal vocabularies between language-learning platforms.

### Core principles

- ✅ **Platform independence** — the base format contains no platform-specific data
- ✅ **Minimalism** — only 5 required fields per word
- ✅ **Extensibility** — extensions carry any additional data
- ✅ **Deduplication** — lemma-based unique IDs make merging vocabularies possible
- ✅ **Universal progress** — a 0.0–1.0 scale instead of platform-specific metrics
- ✅ **Human-readable** — JSON, easy to read and edit by hand

---

## File structure

```json
{
  "pvf_version": "1.0",
  "metadata": { ... },
  "words": [ ... ],
  "extensions": { ... }
}
```

### Root fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pvf_version` | string | ✅ | Format version (e.g. "1.0") |
| `metadata` | object | ✅ | Vocabulary metadata |
| `words` | array | ✅ | Array of vocabulary entries |
| `extensions` | object | ❌ | Optional extensions |

---

## Metadata

### Required fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `source_language` | string | Source language code (ISO 639-1) | `"en"` |
| `target_language` | string | Target language code (ISO 639-1) | `"ru"` |

### Optional fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `created_at` | string | Creation date (ISO 8601) | `"2026-02-07T22:30:00Z"` |
| `modified_at` | string | Last modification date (ISO 8601) | `"2026-02-08T01:00:00Z"` |
| `total_words` | integer | Number of words | `150` |
| `description` | string | Vocabulary description | `"Business English vocabulary"` |

**Note:** metadata uses `additionalProperties: true`, so arbitrary fields are allowed.

---

## Vocabulary entry (word)

### Required fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `id` | string | Unique identifier | `"en:accomplish:verb:d41d8cd9"` |
| `word` | string | The word form as encountered | `"accomplished"` |
| `lemma` | string | Base form, used for deduplication | `"accomplish"` |
| `translations` | array | Translations with priorities | See below |
| `progress` | number | Learning progress (0.0 – 1.0) | `0.75` |

### Optional fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `pos` | string | Part of speech | `"verb"`, `"noun"`, `"adj"` |
| `sense` | string | Key that disambiguates polysemy | `"берег"`, `"финансовый банк"` |
| `transcription` | string | Phonetic transcription (IPA) | `"/əˈkʌmplɪʃ/"` |
| `word_variants` | array | Spelling variants / word forms | `["run", "runs", "running"]` |
| `first_seen` | string | Date first added (ISO 8601) | `"2026-01-15T10:00:00Z"` |
| `last_reviewed` | string | Date of last review (ISO 8601) | `"2026-02-05T14:30:00Z"` |
| `examples` | array | Usage examples | See below |
| `cefr_level` | string | CEFR difficulty level | `"A1"`, `"B2"`, `"C1"` |
| `notes` | string | Personal notes | `"Formal register"` |

---

## Word ID format

```
language:lemma:pos:hash
```

### Components

- **language** — language code (ISO 639-1): `en`, `ru`, `es`
- **lemma** — base form of the word, NFC-normalized and lowercased: `accomplish`, `читать`, `go ahead`
- **pos** — part of speech, one of the values listed below
- **hash** — first 8 hex characters of the MD5 of `sense` (see below)

The lemma segment may contain **any character**, including spaces and colons.

An ID always has four components, but may hold more than three colons when the lemma
contains one. It is therefore read **from the right**: `language` before the first colon,
`hash` after the last, `pos` between the last two, `lemma` everything in between.
So `en:x:verb:abcdef12:noun:12345678` gives `lemma = "x:verb:abcdef12"`.

### Hash

The hash encodes **`sense` and nothing else** — the key that tells apart different
meanings of one word (see [Polysemy](#polysemy-sense)).

```
hash = md5(utf8(sense))[:8]          # lowercase hex
```

Two rules make it reproducible across implementations:

1. `sense` enters the hash **NFC-normalized and lowercased** — the same value as stored in
   the record. The hash is therefore verifiable from the file itself.
2. When `sense` is absent, the hash is taken over the **empty string**, which always
   gives `d41d8cd9`.

---

## Part of speech (pos)

PVF uses the [Universal Dependencies](https://universaldependencies.org/u/pos/) UPOS tag
set — 17 tags, lowercased — plus one PVF-specific value.

| Value | Description | Class |
|-------|-------------|-------|
| `adj` | Adjective | open |
| `adv` | Adverb | open |
| `intj` | Interjection | open |
| `noun` | Noun | open |
| `propn` | Proper noun | open |
| `verb` | Verb | open |
| `adp` | Adposition (preposition or postposition) | closed |
| `aux` | Auxiliary | closed |
| `cconj` | Coordinating conjunction | closed |
| `det` | Determiner | closed |
| `num` | Numeral | closed |
| `part` | Particle | closed |
| `pron` | Pronoun | closed |
| `sconj` | Subordinating conjunction | closed |
| `punct` | Punctuation | other |
| `sym` | Symbol | other |
| `x` | Cannot be assigned a category | other |
| `unknown` | **PVF-specific.** Part of speech not determined | — |

`x` and `unknown` differ: `x` means the word belongs to no part of speech at all,
`unknown` means it has not been determined.

---

## Translations

Each element of the `translations` array:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `text` | string | ✅ | Translation text |
| `priority` | integer | ✅ | Priority (1 = primary, 2+ = alternatives) |

### Example

```json
"translations": [
  {"text": "выполнить", "priority": 1},
  {"text": "достичь", "priority": 2},
  {"text": "совершить", "priority": 2}
]
```

---

## Usage examples (examples)

Each element of the `examples` array:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `text` | string | ✅ | Sentence in the source language |
| `translation` | string | ❌ | Translation of the example |

### Example

```json
"examples": [
  {
    "text": "We accomplished all our goals this quarter.",
    "translation": "Мы выполнили все наши цели в этом квартале."
  },
  {
    "text": "She accomplished the task in record time."
  }
]
```

---

## Learning progress

A universal **0.0 – 1.0** scale:

| Range | Status | Description |
|-------|--------|-------------|
| `0.0 - 0.3` | 🆕 New | New word, first exposure |
| `0.3 - 0.7` | 📚 Learning | Being learned |
| `0.7 - 1.0` | ✅ Mastered | Mastered |

### Conversion examples

**From LinguaLeo (0–4):**
- `0` → `0.0`
- `1` → `0.25`
- `2` → `0.5`
- `3` → `0.75`
- `4` → `1.0`

**From Anki (interval in days):**
- `< 1 day` → `0.0 - 0.2`
- `1-7 days` → `0.2 - 0.4`
- `7-30 days` → `0.4 - 0.7`
- `> 30 days` → `0.7 - 1.0`

---

## CEFR level (cefr_level)

The international scale of language proficiency:

| Level | Name | Description |
|-------|------|-------------|
| `A1` | Beginner | Breakthrough |
| `A2` | Elementary | Waystage |
| `B1` | Intermediate | Threshold |
| `B2` | Upper-Intermediate | Vantage |
| `C1` | Advanced | Effective operational proficiency |
| `C2` | Proficiency | Mastery |

---

## Polysemy (sense)

The `sense` field distinguishes **homonyms** — words that share a lemma and part of speech but carry different meanings.

### Usage rule

- **First meaning encountered:** `sense` is absent (the field is omitted)
- **Second and subsequent meanings:** `sense` holds a distinguishing key

### Example: the word "bank"

```json
{
  "id": "en:bank:noun:d41d8cd9",
  "word": "bank",
  "lemma": "bank",
  "pos": "noun",
  "translations": [
    {"text": "банк", "priority": 1}
  ],
  "progress": 0.8
}
```

```json
{
  "id": "en:bank:noun:9b4ab941",
  "word": "bank",
  "lemma": "bank",
  "pos": "noun",
  "sense": "берег",
  "translations": [
    {"text": "берег", "priority": 1}
  ],
  "progress": 0.3
}
```

---

## Extensions

The `extensions` field stores **additional data** that is not part of the base format:

- Custom tags
- Platform-specific data (for round-trip conversion)
- SRS metadata
- Learning context
- Anything else

### Structure

```json
"extensions": {
  "extension_name": {
    "extension_type": "...",
    "version": "1.0",
    ...
  }
}
```

Every platform should get its own extension specification (e.g. `lingualeo.pvfe.json`).

---

## Examples

### Minimal example

```json
{
  "pvf_version": "1.0",
  "metadata": {
    "source_language": "en",
    "target_language": "ru"
  },
  "words": [
    {
      "id": "en:run:unknown:d41d8cd9",
      "word": "run",
      "lemma": "run",
      "translations": [
        {"text": "бежать", "priority": 1}
      ],
      "progress": 0.5
    }
  ]
}
```

### Full example

```json
{
  "pvf_version": "1.0",
  "metadata": {
    "created_at": "2026-02-07T22:30:00Z",
    "modified_at": "2026-02-08T01:00:00Z",
    "source_language": "en",
    "target_language": "ru",
    "total_words": 1,
    "description": "Business vocabulary for presentations"
  },
  "words": [
    {
      "id": "en:accomplish:verb:d41d8cd9",
      "word": "accomplish",
      "lemma": "accomplish",
      "pos": "verb",
      "translations": [
        {"text": "выполнить", "priority": 1},
        {"text": "достичь", "priority": 2}
      ],
      "progress": 0.75,
      "transcription": "/əˈkʌmplɪʃ/",
      "word_variants": ["accomplish", "accomplishes", "accomplished", "accomplishing"],
      "first_seen": "2026-01-15T10:00:00Z",
      "last_reviewed": "2026-02-05T14:30:00Z",
      "examples": [
        {
          "text": "We accomplished all our goals this quarter.",
          "translation": "Мы выполнили все наши цели в этом квартале."
        }
      ],
      "cefr_level": "B2",
      "notes": "Formal register, common in business contexts"
    }
  ]
}
```

---

## Validation

JSON Schema for validating the format: [`pvf_scheme_v1.json`](pvf_scheme_v1.json)

### Online validators

- [jsonschemavalidator.net](https://www.jsonschemavalidator.net/)
- [json-schema.org](https://json-schema.org/implementations.html#validators)

---

## Format extensions

### Available extensions

- **LinguaLeo** — [`extensions/lingualeo.pvfe.json`](extensions/lingualeo.pvfe.json)
- **Anki** — (in progress)
- **Custom tags** — (in progress)

### Creating your own extension

1. Write a JSON Schema with `extension_type`, `platform`, `version`
2. Define the per-word data structure, keyed by `word_id`
3. Add the extension to the `extensions` section of the PVF file

---

## Compatibility

### Supported platforms

| Platform | Import | Export | Extension |
|----------|--------|--------|-----------|
| LinguaLeo | ✅ | ✅ | ✅ |
| Anki | 🚧 | 🚧 | 🚧 |
| Duolingo | 🚧 | — | — |
| Memrise | 🚧 | — | — |
| Quizlet | 🚧 | 🚧 | — |

**Legend:** ✅ — ready, 🚧 — in progress, — — not planned

---

## Tooling

### Converters

- `lingualeo2pvf` — converts LinguaLeo JSON to PVF
- `pvf2anki` — exports PVF to an Anki APKG (in progress)
- `pvf-merge` — merges several PVF files (in progress)

### Utilities

- `pvf-validate` — validates a PVF file against the JSON Schema
- `pvf-stats` — vocabulary statistics (word count, distribution by progress, CEFR, etc.)

---

## Contributing

The project is under active development. If you want to take part:

1. Open an issue with your proposal
2. Fork the repository
3. Send a pull request

---

## License

PVF is released under the [ISC License](LICENSE) — an open format you are free to
use, copy, modify, and distribute in any project, commercial ones included, as long
as the copyright notice and the permission notice are preserved.

The license covers everything in this repository: the specification, the JSON Schema,
the extensions, and the examples.

---

## Versioning

The format follows [Semantic Versioning](https://semver.org/):

- **MAJOR** — incompatible structural changes
- **MINOR** — new optional fields added (backwards compatible)
- **PATCH** — documentation fixes

**Current version:** `1.0`

---

## FAQ

### Why JSON and not CSV?

CSV does not support nested structures (translation arrays, examples, metadata). JSON gives you:
- Structured data
- Validation through JSON Schema
- Easy parsing in every programming language
- A human-readable format

### Why not use an existing format (XDXF, TEI)?

Existing formats were designed for **full dictionaries**, not for a **learner's personal vocabulary**. PVF combines:
- Dictionary data (translations, transcriptions)
- Learning metadata (progress, review dates)
- Platform-specific data (through extensions)

### Can I add my own fields to a word?

No — the base format uses `additionalProperties: false` for strict validation. All additional data belongs in the `extensions` section.

### How do I store several vocabularies?

One vocabulary per PVF file. To combine them, use the `pvf-merge` utility (in progress).

### Are images and audio supported?

The base format stores only **links** to media (URLs). The files themselves must be stored separately. ZIP-archive support (similar to Anki APKG) may arrive in the future.
