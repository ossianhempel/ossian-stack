# Swedish text

The main rubric applies to Swedish by function: a tell is the same tell in any
language. This file adds what is specific to Swedish, mostly English calques and
English typography that machine-written Swedish carries over, plus the plain
Swedish (klarspråk) defaults from Myndigheternas skrivregler. Write the fix in
idiomatic Swedish; never translate an English fix word for word.

## Stock phrases

Cut or replace with the plain statement.

| Tell | Plain |
| --- | --- |
| I dagens snabbt föränderliga värld, i en värld där | cut; start with the point |
| Det är viktigt att notera att, Det är värt att nämna att | cut |
| spelar en avgörande/central/nyckelroll | say what it does |
| ett bevis på, ett tydligt tecken på | say what happened |
| banar väg för, lägger grunden för | gör möjligt, or the concrete result |
| dyka ner i, låt oss dyka ner | gå igenom, or cut |
| navigera (utmaningar, regelverk) | hantera, klara |
| landskapet (det digitala, AI-landskapet) | området, marknaden, or cut |
| resa (din resa mot) | name the actual process |
| sömlös, robust, kraftfull, holistisk, banbrytande, skräddarsydd | the concrete property or a number |
| frigöra/låsa upp potential, ta X till nästa nivå | say what gets better and by how much |
| nyckeln till, hjärtat av, kärnan i | cut the figure, name the thing |
| inte bara X utan också Y | state both, or the one that matters |
| Oavsett om du är X eller Y | cut the audience list |
| Sammanfattningsvis, Avslutningsvis, Kort sagt, Med andra ord | cut; end on the point |
| Hoppas detta hjälper!, Bra fråga!, Absolut!, Självklart! | cut |

## English calques

| Calque | Swedish |
| --- | --- |
| när det kommer till | när det gäller, i fråga om, or restructure |
| i termer av | i fråga om, när det gäller |
| adressera (ett problem) | ta itu med, lösa, ta upp |
| applicera (en metod) | tillämpa, använda |
| på daglig basis | varje dag, dagligen |
| det sagt, med det sagt | men, ändå |
| i slutet av dagen | till sist, or cut |
| känn dig fri att | du får gärna, or cut |
| låt mig veta | säg till, hör av dig |
| göra mening | vara begripligt, gå ihop |
| Här är varför, Här är grejen | cut; start with the reason |
| ta ett steg tillbaka | cut, or say what you reconsider |

## Stiff official words

Myndigheternas skrivregler's plain-word list. Prefer the right column in
ordinary prose.

| Stiff | Plain |
| --- | --- |
| erhålla | få |
| tillhandahålla | ge, erbjuda |
| inneha | ha |
| avseende, beträffande, gällande, angående | om |
| i syfte att, i avsikt att | för att |
| huruvida | om |
| samt (in running prose) | och |
| således, emellertid, därtill, vidare | alltså, men, dessutom, or cut |
| i dagsläget | nu |
| med anledning av | på grund av, efter |

## Grammar and style

- **Noun disease (substantivsjuka).** "genomföra en analys av" becomes
  "analysera", "fatta beslut om" becomes "besluta", "det finns ett behov av att"
  becomes "vi behöver". A verb hidden in a noun hides the actor too.
- **s-passive.** "Beslutet fattas av styrelsen" becomes "Styrelsen beslutar".
  Name the actor, as in rule 29.
- **Cleft overuse.** "Det är just detta som gör att..." Use a cleft once to
  stress something; as a default sentence shape it is a tell.
- **Address.** Pick "du" and keep it. Drifting between "du", "ni" and "man" is
  a tell.
- **Word order.** Swedish main clauses put the verb second: "Ofta går han",
  never "Han ofta går". English-style adverb placement is a translation tell.

## Typography and spelling

- **Sentence case.** Swedish never uses title case in headings or headlines:
  "Så får du mer gjort med skills", not "Så Får Du Mer Gjort Med Skills".
- **Lowercase** weekdays, months, languages, and nationalities: måndag, mars,
  svenska, amerikansk.
- **Compounds are one word (särskrivning).** "AI verktyg" becomes "AI-verktyg",
  "kund service" becomes "kundservice". An abbreviation or a digit joins with a
  hyphen: "API-nyckel", "PR-granskning", "5-procentig".
- **Genitive without apostrophe.** "Ossian's" becomes "Ossians". After an
  abbreviation, use a colon: "API:ets", "PR:en".
- **Quotes.** Swedish uses ”…” with the same mark on both sides. Never English
  “…”. Straight quotes are fine in Markdown and chat, per rule 19.
- **Dashes.** Swedish uses a spaced en dash (tankstreck), and machine-written
  Swedish overuses it the way English overuses the em dash. Rule 13 applies
  unchanged.
- **Numbers.** Decimal comma (3,5), a space between thousands (10 000), and
  "procent" or a spaced "%" (50 %).
- **Colons.** Lowercase after a colon unless a full sentence or a proper noun
  follows, matching rule 41.

## Before and after

Before: I dagens snabbt föränderliga digitala landskap spelar AI-agenter en
avgörande roll när det kommer till att effektivisera utvecklingsprocessen.
After: AI-agenter skriver i dag en stor del av koden i många team.

Before: Det är viktigt att notera att genomförandet av en analys av datan
kommer att ske på daglig basis.
After: Vi analyserar datan varje dag.

Before: Med Det Nya Verktyget Kan Du Låsa Upp Din Fulla Potential – Sömlöst
Och Kraftfullt.
After: Med det nya verktyget går en release på tio minuter i stället för en
timme.

Source for the plain-word list and compound and number rules: Myndigheternas
skrivregler (Ds 2009:38),
<https://regeringen.se/contentassets/cf18bfb62e0c4282ab3e8632080c2fb4/myndigheternas-skrivregler-ds-200938>
