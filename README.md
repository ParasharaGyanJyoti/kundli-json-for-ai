# Kundli JSON for AI

A Vedic birth chart (kundli) as structured JSON that you paste into ChatGPT, Claude or Gemini, so the AI reads real planetary positions instead of guessing them.

**Generate yours free:** [parasharagyanjyoti.com/kundli-ai](https://parasharagyanjyoti.com/kundli-ai)

This repository documents the JSON format and holds a complete example. The calculations happen on the site; nothing here needs to be installed.

## Why

Ask an AI chatbot to "read my birth chart" from a date, time and place and it has to work out the planets itself. Large language models are not ephemerides: they often put the Moon in the wrong nakshatra, mix up tropical and sidereal signs, or invent a dasha period. A reading built on wrong positions is wrong from the first line.

The fix is to hand the AI the calculated chart. With the JSON in the chat, the model only interprets; it no longer computes.

## How to use it

1. Open [parasharagyanjyoti.com/kundli-ai](https://parasharagyanjyoti.com/kundli-ai) and enter the birth date, time and place.
2. Copy the generated JSON (or download it).
3. Paste it into ChatGPT, Claude, Gemini or any other assistant and ask your question.

A prompt that works well after pasting:

```text
Read the kundli JSON above as data. Use only the placements, degrees and dasha dates it contains;
do not recalculate or invent any. First state the Lagna, Moon sign and Moon nakshatra as given.
For every point you make, name the placement or dasha period behind it.
My question: <your question>
```

## What the JSON contains

Calculations: sidereal zodiac, Lahiri ayanamsa, whole-sign houses, Swiss Ephemeris.

| Key | What it holds |
|---|---|
| `instructions` | A short system note telling the AI how to read the data |
| `birth_details` | Date, local time, latitude, longitude, IANA timezone |
| `birth_chart.lagna`, `lagna_str` | Ascendant sign and degree |
| `birth_chart.planets` | Each graha: house, sign, degree, nakshatra and pada, motion, dignity, combustion, aspects, mrityu bhaga |
| `birth_chart.houses` | All 12 houses: sign, lord, occupants, where the lord sits and its dignity |
| `birth_chart.d9_table`, `d10_table`, `divisional_charts` | Navamsa (D9) and Dasamsa (D10) placements, vargottama flags |
| `birth_chart.vimshottari` | Running Mahadasha, Antardasha and Pratyantardasha with exact dates |
| `birth_chart.dasha_tara` | Navtara (tara) of each dasha lord from the Janma Nakshatra |
| `birth_chart.karakas` | Jaimini chara karakas (7 and 8 karaka schemes) |
| `birth_chart.special_lagnas`, `arudha_lagna`, `upapada_lagna` | Arudha, Upapada and other special lagnas |
| `birth_chart.ashtakavarga` | Bhinna, Prastaraka and Sarva Ashtakavarga, with Trikona and Ekadhipatya shodhana |
| `birth_chart.upagrahas` | Dhuma, Gulika and the other upagrahas |
| `birth_chart.panchanga` | Vara, tithi, nakshatra, yoga, karana at birth |
| `birth_chart.outer_planets` | Uranus, Neptune, Pluto (for reference) |
| `current_transits` | Today's planetary positions, by house from the Lagna |

On the page you can also add any of the 16 Shodashvarga charts, Shadbala, transit timings and classical interpretation rules to the JSON before copying.

## Example

[`examples/sample-kundli.json`](examples/sample-kundli.json) is the full output for a made-up birth: 1 January 1990, 12:00, New Delhi (28.6139 N, 77.2090 E, Asia/Kolkata). It is not a real person's chart. An excerpt:

```json
{
  "planet": "Sun",
  "house": 10,
  "sign": "Sagittarius",
  "sign_degree": "16° 51′ 36″",
  "nakshatra_pada": "Purva Ashadha 2",
  "motion": "Direct",
  "dignity": "Neutral",
  "combust": false,
  "aspected_by": "Jupiter"
}
```

## FAQ

**Is it free?** Yes. The kundli JSON is free and needs no account.

**Which ayanamsa and house system?** Lahiri (Chitrapaksha) ayanamsa with whole-sign houses, the standard Parashari setup.

**Does it work with the free tiers of ChatGPT, Claude and Gemini?** Yes. The JSON is plain text, so any chat assistant that accepts a long message can read it.

**What about privacy?** See the site's [privacy policy](https://parasharagyanjyoti.com/privacy).

## Links

- Kundli JSON generator: https://parasharagyanjyoti.com/kundli-ai
- Free AI kundli reading: https://parasharagyanjyoti.com/kundli-reading
- Astro databank, 22,000+ birth charts: https://parasharagyanjyoti.com/databank
- Muhurta finder: https://parasharagyanjyoti.com/muhurta-finder

Made by [ParasharaGyanJyoti](https://parasharagyanjyoti.com).
