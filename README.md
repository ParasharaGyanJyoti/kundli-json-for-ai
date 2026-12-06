# Kundli JSON for AI

A Vedic birth chart (kundli) as structured JSON that you paste into ChatGPT, Claude or Gemini, so the AI reads real planetary positions instead of guessing them.

**Generate yours free:** [parasharagyanjyoti.com/kundli-ai](https://parasharagyanjyoti.com/kundli-ai)

This repository is a step-by-step guide with screenshots, a field-by-field reference to the JSON, and a complete example. The calculations happen on the site; nothing here needs to be installed.

## Contents

- [Why give an AI a JSON chart](#why-give-an-ai-a-json-chart)
- [Step by step, with screenshots](#step-by-step-with-screenshots)
- [What to include: every option](#what-to-include-every-option)
- [Calculation settings](#calculation-settings)
- [The JSON, section by section](#the-json-section-by-section)
- [Optional sections](#optional-sections)
- [Prompts that work](#prompts-that-work)
- [Checking the AI's answer](#checking-the-ais-answer)
- [Mistakes this prevents](#mistakes-this-prevents)
- [FAQ](#faq)
- [Files in this repository](#files-in-this-repository)

## Why give an AI a JSON chart

Ask an AI chatbot to "read my birth chart" from a date, time and place and it has to work out the planets itself. Large language models are not ephemerides. Common results:

- the Moon lands in the wrong nakshatra, because the model guessed its speed (the Moon moves about 13° a day);
- tropical (Western) signs are mixed with sidereal (Vedic) ones, which shifts most planets by a sign;
- the Lagna is wrong, because the model cannot turn local time and place into a rising sign;
- dasha periods are invented, with dates that do not match the Moon's real position.

A reading built on wrong positions is wrong from the first line, however good the interpretation. The fix is to hand the AI the calculated chart. With the JSON in the chat, the model only interprets; it no longer computes.

## Step by step, with screenshots

Every screenshot uses a made-up birth: **1 January 1990, 12:00 PM, New Delhi**. It is not a real person's chart.

### Step 1. Enter the birth details

Open [parasharagyanjyoti.com/kundli-ai](https://parasharagyanjyoti.com/kundli-ai) and fill in the form.

![Birth details form on the Kundli for AI page](images/1-birth-details.png)

- **Name** is optional. It only labels the JSON; leave it blank if you prefer.
- **Birth Date** as on the birth record, `dd/mm/yyyy`.
- **Birth Time** in local time. Click the field for a clock picker. The small `ss` box takes seconds; add them if you know them, because the D9 and higher charts can change within seconds.
- **Birth Place**: type the town and pick it from the list. The coordinates appear next to the Generate button (`28.621, 77.215` here) and the timezone is filled in for you. The UTC offset for that date comes from the IANA timezone database, so old offsets and daylight saving are applied. If the town is not listed, tick **Enter coordinates manually**.

### Step 2. Choose what to include (optional)

Open **What to include** to decide what goes into the JSON.

![What to include panel with focus chips and section groups](images/2-what-to-include.png)

- **Ask the AI to focus on**: tap Marriage, Career & Wealth, Children, Health or Dasha Timing. Each chip does two things: it switches on the sections that topic needs (Marriage adds D9, the karakas, Bhava Chalit and today's transits, for example), and it adds a line to the prompt asking the AI to focus on that area.
- **Section groups**: Basics, Divisional charts, Ashtakavarga, Strength and Timing. Click a group to expand it and switch items on or off. The counter (`8/14`) shows how many are on. **Default** resets a group.
- AI chats have a limited context window, so the defaults are chosen to stay short (about 15 KB). Add sections only when your question needs them. The full list is in [What to include: every option](#what-to-include-every-option).

Then click **Generate Kundli**.

### Step 3. Copy the result

![Copy buttons and the summary cards after generating](images/3-copy-buttons.png)

The summary cards show the Lagna, Moon sign and nakshatra, the running dasha, and the running age, so you can check the chart at a glance before copying. Then pick a button:

| Button | What it copies | When to use it |
|---|---|---|
| **Copy AI Prompt + Kundli** | An expert-astrologer instruction, then the JSON | Most people. Paste and the AI starts with a structured overview |
| **Copy Kundli** | The JSON only | You want to write your own prompt |
| **Download Kundli** | The JSON as a `.json` file | Upload it as a file, or keep it |
| **Share chart link** | A link that reopens this chart on the site | Send the chart to someone |

The text that **Copy AI Prompt + Kundli** produces is in [`examples/sample-ai-prompt.txt`](examples/sample-ai-prompt.txt).

### Step 4. Paste into ChatGPT

Open ChatGPT and paste with `Ctrl+V` (`Cmd+V` on a Mac). Long text turns into an attachment, as below; that is normal. Press Enter.

![The pasted kundli shown as an attachment in ChatGPT](images/4-paste-in-chatgpt.png)

The same works in Claude, Gemini, Copilot, Perplexity or any assistant that accepts a long message or a file. If a chat refuses the length, use **Download Kundli** and upload the file instead.

### Step 5. Read the overview

With **Copy AI Prompt + Kundli**, the AI first confirms the source, then gives a structured overview of the chart.

![ChatGPT's overview: Lagna Pisces 13° 55′ 54″, Moon in Aquarius, Dhanishta pada 4, and a North Indian chart](images/5-chatgpt-overview.png)

Check the basics against the summary cards from Step 3: here the Lagna is Pisces 13° 55′ 54″, the Moon is in Aquarius in Dhanishta pada 4, and the Atmakaraka is Saturn, all exactly as in the JSON.

### Step 6. Ask follow-up questions

Ask in the same chat, so the AI keeps the JSON in view. Be specific about what it should use.

![A follow-up question about the Saturn-Saturn-Jupiter dasha and ChatGPT's table of the dasha lords](images/6-chatgpt-follow-up.png)

The question in the screenshot was:

```text
Using only the JSON: what does the current Saturn Mahadasha / Saturn Antardasha / Jupiter Pratyantardasha
suggest for my career until 12 February 2027? Name the houses each lord rules and occupies,
and cite every placement you use.
```

Every row in ChatGPT's table (Saturn in the 10th in an enemy sign, combust, aspected by Jupiter; Jupiter retrograde in the 4th, a great enemy, aspected by Sun, Mars and Saturn) matches the JSON. More prompts are in [Prompts that work](#prompts-that-work).

## What to include: every option

Items marked ✓ are on by default.

| Group | Item | JSON key | Default |
|---|---|---|---|
| Basics | Birth details | `birth_details` | ✓ |
| | Lagna | `lagna` | ✓ |
| | Arudha, Badhak, Marak | `arudha_lagna`, `upapada_lagna`, `karak`, `badhak`, `marak`, `dagdha_rashi` | ✓ |
| | Special Lagnas | `special_lagnas` | |
| | Panchanga | `panchanga` | ✓ |
| | Planets | `planets` | ✓ |
| | Planetary wars | `planetary_wars` (only when a war exists) | ✓ |
| | Karakas: 7, without Rahu | `karakas.seven_without_rahu` | |
| | Karakas: 7, with Rahu | `karakas.seven_with_rahu` | |
| | Karakas: 8, with Rahu | `karakas.eight_with_rahu` | ✓ |
| | Uranus, Neptune, Pluto | `outer_planets` | |
| | Upagrahas | `upagrahas` | |
| | Houses | `houses` | ✓ |
| | Calculation settings | settings note | |
| Divisional charts | D9 Navamsa | `vargas.D9` | ✓ |
| | D10 Dasamsa | `vargas.D10` | ✓ |
| | Bhava Chalit: Sripati | `bhava_chalit.sripati` | ✓ |
| | Bhava Chalit: Equal, KP | `bhava_chalit.equal`, `.placidus` | |
| | Every other varga (D2 to D60) | `vargas.D2` ... `vargas.D60` | |
| | Amsha deities | deity of each planet's varga part | |
| Ashtakavarga | SAV | `ashtakavarga.sarvashtakavarga` | ✓ |
| | BAV | `ashtakavarga.bhinnashtakavarga` | ✓ |
| | Shodhana | `trikona_shodhita`, `ekadhipatya_shodhita` | ✓ |
| | Shodhya Pinda | `shodhya_pinda` | ✓ |
| | Prastarakavarga | `prastarakavarga` | |
| Strength | Shadbala | `shadbala` | ✓ |
| | Bhava Bala | house strength | |
| | Vimshopaka | 20-point varga strength | |
| Timing | Current MD/AD/PD with time | `vimshottari` | ✓ |
| | All Mahadashas | full Mahadasha list | |
| | Antardashas of current Mahadasha | `antardashas` | ✓ |
| | Pratyantardashas of current Antardasha | Pratyantardasha list | |
| | Dasha Tara | `dasha_tara` | |
| | Today's transits | `current_transits` | |

## Calculation settings

| Setting | Value |
|---|---|
| Zodiac | Sidereal |
| Ayanamsa | Lahiri (Chitrapaksha) |
| Houses | Whole-sign (Lagna sign = 1st house); Bhava Chalit given separately |
| Ephemeris | Swiss Ephemeris |
| Nodes | Mean Rahu; Ketu exactly opposite |
| Dasha | Vimshottari, 120-year cycle, from the Moon's nakshatra |

## The JSON, section by section

All examples come from [`examples/sample-kundli.json`](examples/sample-kundli.json), the default output for the sample birth. Its top level:

```json
{
  "birth_details": { ... },
  "birth_chart": { ... },
  "note_for_ai": "This was generated by parasharagyanjyoti.com. ...",
  "shadbala": [ ... ]
}
```

Everything astrological except Shadbala sits inside `birth_chart`, in the order below.

---

### birth_details

What the chart was calculated for.

| Field | Meaning | Example |
|---|---|---|
| `name` | Label you typed (optional) | `"Sample Chart"` |
| `date` | Birth date, local | `"1990-01-01"` |
| `time` | Birth time, local, 24-hour with seconds | `"12:00:00"` |
| `latitude`, `longitude` | Decimal degrees, north and east positive | `28.62137`, `77.2148` |
| `timezone` | IANA timezone name | `"Asia/Kolkata"` |

**Tip:** check these first. A typo in the date or a wrong town changes everything below.

---

### lagna

The Ascendant: the sign rising on the eastern horizon at birth. In whole-sign houses this sign is the 1st house, and every other house counts on from it.

```json
"lagna": { "sign": "Pisces", "degree": "13° 55′ 54″" }
```

**How to read it:** the Lagna moves about one degree every four minutes. If it sits within a degree or two of a sign boundary (0° or 30°), a small error in the birth time can change the rising sign; ask the AI to say so rather than read the chart as fixed.

---

### arudha_lagna, upapada_lagna, karak, badhak, marak, dagdha_rashi

Short strings that set the context for the whole reading.

| Field | Meaning | Example (Pisces Lagna) |
|---|---|---|
| `arudha_lagna` | Arudha Lagna (AL): public image and status | `"Gemini"` |
| `upapada_lagna` | Upapada Lagna (UL): marriage and the spouse | `"Libra"` |
| `karak` | Functional benefics for this Lagna | `"Moon, Mars, Jupiter"` |
| `badhak` | The badhaka (obstructing) lord | `"Mercury"` |
| `marak` | Maraka planets for this Lagna | `"Mercury, Venus"` |
| `dagdha_rashi` | The two signs "burnt" by the birth tithi | `"Pisces (Meena), Virgo (Kanya)"` |

`karak`, `badhak` and `marak` come from a fixed per-Lagna table.

**Why they matter:** natural and functional benefics differ. Venus is a natural benefic, but for a Pisces Lagna it rules the 3rd and 8th houses and is listed as maraka. Without this an AI will usually call Venus "good" by default. Planets and houses in a dagdha rashi are said to give weaker results.

---

### panchanga

The five limbs of the day at birth:

```json
"panchanga": { "Karana": "Bava (Movable)", "Nakshatra": "Dhanishta", "Tithi": "Panchami (Shukla)", "Vara": "Monday", "Yoga": "Siddhi" }
```

Vara is the weekday; Tithi the lunar day with its fortnight (Shukla = waxing, Krishna = waning); Nakshatra the Moon's nakshatra; Yoga and Karana the remaining two limbs.

---

### planets

One entry per graha: Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn, Rahu, Ketu, plus **Gulika** (an upagraha many astrologers read alongside the planets).

```json
{
  "planet": "Moon",
  "house": 12,
  "sign": "Aquarius",
  "sign_degree": "6° 27′ 55″",
  "nakshatra_pada": "Dhanishta 4",
  "motion": "Direct",
  "dignity": "Friend",
  "combust": false,
  "aspected_by": "Mars, Jupiter, Saturn"
}
```

| Field | Meaning |
|---|---|
| `house` | House from the Lagna, 1 to 12 (whole-sign) |
| `sign`, `sign_degree` | Sidereal sign and the degree inside it |
| `nakshatra_pada` | Nakshatra and its quarter (pada 1 to 4) |
| `motion` | `Direct` or `Retrograde`. Mean Rahu and Ketu are always retrograde |
| `dignity` | `Exalted`, `Moolatrikona`, `Own`, `Debilitated`, or for any other sign the five-fold (panchadha) relationship with the sign lord: `Great Friend`, `Friend`, `Neutral`, `Enemy`, `Great Enemy` |
| `combust` | `true` when the planet is within its combustion distance of the Sun |
| `aspected_by` | Planets casting a full Parashari aspect (drishti) on this planet, including the special aspects of Mars (4th, 8th), Jupiter (5th, 9th) and Saturn (3rd, 10th) |

**How to read it:** in the sample, Saturn is in Sagittarius in the 10th house, an enemy sign, combust (it sits with the Sun) and aspected by Jupiter. Each field changes the reading: a 10th-house Saturn suggests sustained work and responsibility, combustion weakens it, and Jupiter's aspect softens it.

**Tip:** name the planet and house you want examined: "Read my 10th house and its lord using the `houses` and `planets` data."

---

### karakas

Jaimini chara karakas: the planets ranked by their degree within their sign, each given a role. The default is the 8-karaka scheme:

```json
"eight_with_rahu": {
  "karakas": {
    "Atmakaraka": "Saturn", "Amatyakaraka": "Sun", "Bhratrikaraka": "Mars", "Matrukaraka": "Venus",
    "Pitrukaraka": "Moon", "Putrakaraka": "Jupiter", "Gnatikaraka": "Rahu", "Dharakaraka": "Mercury"
  },
  "karakamsha": { "atmakaraka": "Saturn", "sign": "Libra" },
  "ranking": [["Saturn", 21.91], ["Sun", 16.86], ["Mars", 16.12], ...]
}
```

`ranking` shows the degrees the order comes from; `karakamsha` is the Atmakaraka's sign in D9. The two 7-karaka schemes can be switched on in Basics.

**How to read it:** the Atmakaraka (highest degree) is read as the soul's main lesson, the Amatyakaraka for career, and the Dharakaraka (lowest degree) for the spouse. Tell the AI which scheme you follow so it does not mix them.

---

### houses

All twelve houses, counted from the Lagna.

```json
{
  "house": 1,
  "sign": "Pisces",
  "house_lord": "Jupiter",
  "aspecting_house": ["Ketu"],
  "house_lord_house": 4,
  "house_lord_dignity": "Great Enemy"
}
```

| Field | Meaning |
|---|---|
| `house`, `sign` | House number and the sign occupying it |
| `house_lord` | Ruler of that sign |
| `planets_in_house` | Planets sitting in the house (left out when the house is empty) |
| `aspecting_house` | Planets aspecting the house |
| `house_lord_house` | Where the lord of this house is placed |
| `house_lord_dignity` | Dignity of that lord where it sits |

**How to read it:** the house-lord chain is the core of Parashari reading. In the sample, the 1st-house lord Jupiter sits in the 4th house in a "Great Enemy" sign: the self (1st) is tied to home and mother (4th), but its lord is uncomfortable there. An AI can trace these chains for every house without you listing them.

---

### vargas (divisional charts)

Divisional charts split each sign into smaller parts and are read for specific life areas. The default carries the two most used, D9 and D10:

```json
"D9": {
  "name": "Navamsa",
  "signifies": "marriage, dharma, the fruit of the whole chart",
  "lagna": { "sign": "Scorpio", "degree": "5° 23′ 4″", "lord": "Mars", "lord_dignity": "Own" },
  "planets": [
    { "planet": "Sun",  "sign": "Virgo",   "house": 11, "degree": "1° 44′ 24″",  "dignity": "Friend", "aspected_by": "Jupiter" },
    { "planet": "Moon", "sign": "Scorpio", "house": 1,  "degree": "28° 11′ 15″", "dignity": "Debilitated" }
  ],
  "houses": [ { "house": 1, "sign": "Scorpio", "house_lord": "Mars", "planets_in_house": ["Moon", "Mars"] }, ... ]
}
```

Each varga has its own lagna, planets (sign, house, degree, dignity, aspects) and houses, and a `signifies` line saying what it is read for. `D10` (Dasamsa) is read for "career, action in the world".

**How to read it:** in the sample the Moon is a "Friend" in D1 but debilitated in D9: a planet that looks fine on the surface and is weak underneath. A good reading checks D9 before calling any planet strong. A planet in the same sign in D1 and D9 is **vargottama**, a strong placement; in the sample Mars and Mercury are.

**More charts:** every Shodashvarga chart (D2, D3, D4, D7, D12, D16, D20, D24, D27, D30, D40, D45, D60) can be switched on in Divisional charts. D60 and other high divisions change every few minutes of birth time; only trust them with an exact time.

---

### bhava_chalit

House cusps by the Sripati method, alongside the whole-sign houses:

```json
"sripati": {
  "houses": [
    { "house": 1, "sign": "Pisces", "lord": "Jupiter", "start": "Aquarius 28° 28′", "madhya": "Pisces 13° 55′", "end": "Pisces 28° 28′" },
    ...
  ],
  "planets_changing_house": []
}
```

`madhya` is the house's midpoint (the 1st madhya is the Lagna degree); `start` and `end` are its edges. `planets_changing_house` lists planets that fall in a different house in Chalit than in the whole-sign chart. It is empty in the sample, so the two agree.

**How to read it:** when a planet changes house in Chalit, many astrologers read its results from the Chalit house. Ask the AI to say which house system it uses for each point.

---

### ashtakavarga

The Ashtakavarga point system: how much support each sign gets from the seven planets and the Lagna.

| Field | Meaning |
|---|---|
| `signs` | Sign order used by every array: index 0 = Aries ... 11 = Pisces |
| `sarvashtakavarga` | Total bindus per sign (SAV) |
| `bhinnashtakavarga` | Each contributor's own bindus per sign, 0 to 8 (BAV) |
| `trikona_shodhita`, `ekadhipatya_shodhita` | BAV after the two classical reductions (shodhana) |
| `shodhya_pinda` | Rasi pinda, graha pinda and their total for each planet |

```json
"sarvashtakavarga": [29, 31, 30, 24, 27, 30, 30, 29, 32, 25, 20, 30]
```

**Important:** the arrays run by **sign**, starting from Aries, not by house. To get a house, count from the Lagna. In the sample the Lagna is Pisces (index 11), so the 1st house has 30 bindus, the 2nd house (Aries) 29, the 3rd (Taurus) 31, and the 10th house (Sagittarius, index 8) 32. In the follow-up screenshot above, ChatGPT correctly gave the 10th house 32 points. Ask the AI to do this conversion explicitly; it is the most common slip.

**How to read it:** the average is about 28 bindus per sign. Houses above 28 give smoother results, those below 25 show strain. Transits through high-scoring signs tend to work out better.

---

### vimshottari

The dasha periods running now, three levels deep, with exact start and end times:

```json
{
  "mahadasha":       { "lord": "Saturn",  "start": "09-February-2024 14:54",  "end": "09-February-2043 08:54" },
  "antardasha":      { "lord": "Saturn",  "start": "09-February-2024 14:54",  "end": "12-February-2027 09:57" },
  "pratyantardasha": { "lord": "Jupiter", "start": "18-September-2026 21:49", "end": "12-February-2027 09:57" }
}
```

**How to read it:** the Mahadasha sets the long background, the Antardasha the chapter, and the Pratyantardasha the weeks or months in which events actually show. For an event to happen, the Antardasha and Pratyantardasha lords both need a link to the matter, through house ownership, placement or aspect.

---

### antardashas

Every Antardasha of the running Mahadasha, so the AI can look ahead:

```json
"antardashas": {
  "mahadasha": "Saturn",
  "periods": [
    { "lord": "Saturn",  "start": "2024-02-09", "end": "2027-02-12" },
    { "lord": "Mercury", "start": "2027-02-12", "end": "2029-10-22" },
    { "lord": "Ketu",    "start": "2029-10-22", "end": "2030-12-01" },
    ...
  ]
}
```

**Tip:** ask "Which of the coming Antardashas connects best to my 10th house, and when does it start?" The dates keep the AI from inventing its own.

---

### note_for_ai

A one-line credit the AI is asked to repeat at the start of its reply. It does not change the reading.

---

### shadbala

The six-fold strength of the seven planets (BPHS), one entry per planet:

```json
{
  "planet": "Sun",
  "rank": 1,
  "virupas": 592.6,
  "required": 390,
  "status": "above",
  "balas": {
    "Sthana Bala": 194.79, "Dig Bala": 58.12, "Kala Bala": 221.95,
    "Cheshta Bala": 0.54, "Naisargika Bala": 60, "Drik Bala": 57.21
  },
  "ishta": 11.41,
  "kashta": 48.59
}
```

| Field | Meaning |
|---|---|
| `virupas` | Total strength in virupas (60 virupas = 1 rupa) |
| `required` | The classical minimum for that planet |
| `status` | `above` or `below` the minimum |
| `rank` | Order by strength relative to the minimum (1 = strongest) |
| `balas` | The six components |
| `ishta`, `kashta` | How much good (ishta) or difficult (kashta) result the planet tends to give, out of 60 |

**How to read it:** strength is not goodness. A strong planet gives its results fully, whether its lordship makes them pleasant or not. Read Shadbala together with house lordship, D9 dignity and the dasha, never as a verdict on its own.

## Optional sections

These are off by default; switch them on in **What to include**.

**special_lagnas**: Indu (IL), Hora (HL), Ghati (GL), Bhava (BL), Sree (SL), Varnada (VL), Pranapada (PP), Kunda (KL), Arudha and Upapada lagnas, each with sign, house, lord and what it signifies:

```json
{ "key": "AL", "name": "Arudha Lagna", "abbr": "AL", "signifies": "Public image, status, how the world sees you",
  "sign": "Gemini", "sign_idx": 2, "house": 4, "lord": "Mercury" }
```

**upagrahas**: twelve sensitive points that are not physical planets. Five are derived from the Sun (Dhuma, Vyatipata, Parivesha, Indrachapa, Upaketu) and seven are time-based (Kala, Paridhi, Mrityu, Ardhaprahara, Yamaghantaka, Kodanda, Gulika). Time-based ones rule a stretch of the day or night, so both start and end positions are given; a common convention takes Gulika at the start of Saturn's part and Mandi at its end.

**dasha_tara**: the Navtara of each dasha lord from the Janma Nakshatra, with its meaning:

```json
"Venus": { "number": 9, "name": "Param Mitra", "possibility": "Strong support and major favourable results." }
```

The nine taras are Janma, Sampat, Vipat, Kshema, Pratyak, Sadhaka, Naidhana, Mitra and Param Mitra. Taras 3, 5 and 7 (Vipat, Pratyak, Naidhana) are the difficult ones; Janma is mixed.

**current_transits**: today's planets with houses counted from your natal Lagna, plus today's panchanga and the time the snapshot was taken (`computed_at_utc`). A transit only delivers what the running dasha already promises. The snapshot ages, so generate a fresh JSON for questions about later dates.

**outer_planets**: Uranus, Neptune and Pluto. Classical Parashari astrology does not use them; tell the AI to ignore them for a strictly classical reading.

**Other vargas, Bhava Bala, Vimshopaka, all Mahadashas, Pratyantardashas, Prastarakavarga, other karaka schemes**: same shapes as the related default sections.

## Prompts that work

Use **Copy AI Prompt + Kundli** for the first message, or paste the JSON and add one of these.

**General reading**

```text
Read the kundli JSON above as data. Use only the placements, degrees and dasha dates it contains;
do not recalculate or invent any. First state the Lagna, Moon sign and Moon nakshatra as given.
For every point you make, name the placement or dasha period behind it.
My question: <your question>
```

**Career**

```text
Using the JSON above: examine the 10th house, its lord and their dignity in D1 and D10,
the Amatyakaraka, the 10th house's Sarvashtakavarga (convert from sign to house first),
and the current Antardasha and Pratyantardasha lords' links to houses 2, 6, 10 and 11.
What does this suggest for my work during the current Antardasha? Cite each placement you use.
```

**Marriage and relationships**

```text
Using the JSON above: read the 7th house and its lord in D1 and D9, Venus, the Dharakaraka and the Upapada Lagna.
Then say whether the running dasha lords connect to houses 2, 7 or 11. Cite each placement.
```

**Timing**

```text
From the vimshottari and antardashas sections, list the current Mahadasha, Antardasha and Pratyantardasha with dates,
then the next two Antardashas. For each lord, give the houses it rules and occupies from the Lagna and its D9 dignity.
Which life areas are most active in each period?
```

**Hindi or another language**

```text
Answer in Hindi (or Hinglish), but keep planet, sign and house names as they appear in the JSON.
```

## Checking the AI's answer

The JSON removes calculation errors, but the AI can still misread it. A quick check takes a minute:

1. **The basics.** Does the AI's Lagna, Moon sign and nakshatra match the summary cards on the site?
2. **Every claim names a placement.** "Saturn in the 10th, combust" can be checked in `planets`; "you are destined for..." cannot. Ask "which placement is that based on?" when it does not say.
3. **Ashtakavarga by house.** If it quotes bindus for a house, check the sign-to-house conversion.
4. **Dates.** Dasha dates in the answer must appear in `vimshottari` or `antardashas`.
5. **Long chats.** After many messages an AI can lose track of the JSON. Paste it again, or start a new chat.

## Mistakes this prevents

| Without the JSON, the AI may... | With the JSON |
|---|---|
| Use tropical signs | Signs are sidereal (Lahiri) and stated in the prompt |
| Guess the Moon's nakshatra | `nakshatra_pada` is given for every planet |
| Get the Lagna wrong | `lagna` is calculated from the exact time and place |
| Invent dasha dates | `vimshottari` and `antardashas` give exact dates |
| Call every natural benefic "good" | `karak`, `marak` and the dignities give each planet's functional nature |
| Read Ashtakavarga by sign as if it were by house | The [ashtakavarga](#ashtakavarga) section explains the conversion |
| Call a planet strong from D1 alone | D9 dignity and Shadbala are in the data |

## FAQ

**Is it free?** Yes. The kundli JSON is free and needs no account.

**Which ayanamsa and house system?** Lahiri (Chitrapaksha) ayanamsa with whole-sign houses, the standard Parashari setup. Bhava Chalit is given separately.

**Does it work with the free tiers of ChatGPT, Claude and Gemini?** Yes. The default JSON is about 15 KB of plain text. If a chat refuses it, use **Download Kundli** and upload the file.

**Which AI gives the best reading?** Any recent model reads the data well. Larger "thinking" models are better at long chains such as house lord to D9 to dasha. Whichever you use, check the answer as described above.

**My birth time is approximate. Is the JSON still useful?** Planet signs and nakshatras barely change within an hour, except the Moon, which moves about half a degree an hour. The Lagna, houses and divisional charts do change; check how close the Lagna is to a sign boundary.

**What about privacy?** See the site's [privacy policy](https://parasharagyanjyoti.com/privacy).

## Files in this repository

| File | What it is |
|---|---|
| [`examples/sample-kundli.json`](examples/sample-kundli.json) | The default JSON from **Copy Kundli** for the sample birth |
| [`examples/sample-ai-prompt.txt`](examples/sample-ai-prompt.txt) | The full text from **Copy AI Prompt + Kundli** for the same chart |
| [`images/`](images/) | The screenshots used in this guide |

## Links

- Kundli JSON generator: https://parasharagyanjyoti.com/kundli-ai
- Free AI kundli reading, a worked example: https://parasharagyanjyoti.com/kundli-reading
- Astro databank, 22,000+ birth charts: https://parasharagyanjyoti.com/databank
- Muhurta finder: https://parasharagyanjyoti.com/muhurta-finder
- Transit reports: https://parasharagyanjyoti.com/transit-reports

Made by [ParasharaGyanJyoti](https://parasharagyanjyoti.com).
