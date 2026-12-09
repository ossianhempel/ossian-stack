# Swedish

Read this when the text is in Swedish. The pattern rules in `SKILL.md` describe
shapes, not words, so they apply unchanged: mannered prose, "inte bara X utan
också Y", forced groups of three, throat-clearing openers, staccato fragments,
fake-profound kickers, vague "Detta" openers, and the rest. This file covers
what does not carry over from English: the word lists, grammar that the
English checks miss, and typography where Swedish norms differ.

Swedish plain-language practice (klarspråk, as Språkrådet describes it) points
the same way as this skill: the reader, the point first, plain words, active
verbs.

## Swedish AI vocabulary

Replace with the concrete word, or cut:

avgörande, central (roll), betydande, banbrytande, sömlös, robust, holistisk,
helhetsgrepp, innovativ, dynamisk, kraftfull, skräddarsydd, framtidssäkra,
värdeskapande, mervärde, synergier, i framkant, spjutspets, nyckeln till,
landskap (abstrakt), resa (abstrakt), ekosystem (abstrakt), möjliggöra,
effektivisera, optimera, engagerande, spännande, unik

## Calques from English

AI Swedish is often translated English. These read as foreign to a Swedish
reader:

| Calque | Plain Swedish |
| --- | --- |
| adressera ett problem | ta itu med, lösa |
| dyka ner i, låt oss dyka in | gå igenom, titta på, or cut |
| navigera (abstrakt) | hantera, klara |
| i slutet av dagen | till syvende och sist, or cut |
| ta det till nästa nivå | say what improves |
| när det kommer till X | för X, om X |
| spela en avgörande roll | say what it does |
| utnyttja kraften i | använda |
| leverera värde | say what the reader gets |
| det är värt att notera att | cut |
| låt mig veta | säg till |
| ha en bra dag! | cut |

Superficial -ing phrases (rule 3) appear in Swedish as a trailing "vilket"
clause: "..., vilket bidrar till ökad förståelse", "..., vilket understryker
vikten av". Cut it, or make it a sentence with a real claim.

## Chatbot phrases

"Absolut!", "Självklart!", "Bra fråga!", "Hoppas detta hjälper!", "Säg till om
du vill att jag...", "Sammanfattningsvis", "Avslutningsvis", "Med det sagt",
"Kort sagt" as a lead-in to a summary. Cut them.

## Grammar the English checks miss

- **S-passiv.** Rule 29 looks for "is/are + participle". Swedish passive is
  mostly the -s form: "frågorna valideras", "filen läses in". Name the actor:
  "kompilatorn validerar frågorna". "Bli + particip" ("blev godkänd") is passive
  too.
- **Substantivsjuka.** Nouns made from verbs, stacked: "genomförandet av en
  utvärdering av" becomes "utvärdera". Swedish AI text leans on these harder
  than English does.
- **Stiff words.** Rule 31 in Swedish: nyttja or utnyttja → använda, erhålla →
  få, tillhandahålla → ge, inneha → ha, i syfte att → för att, med anledning
  av → på grund av, huruvida → om, avseende → om, samt (in running prose) →
  och.
- **English capitals.** Weekdays, months, languages, and nationalities are
  lower case: måndag, maj, svenska. Headings use sentence case, which Swedish
  already does.
- **English genitive.** "Ossian's" becomes "Ossians". No apostrophe; a colon
  only after abbreviations and digits: "AI:s", "2026:s".
- **Oxford comma.** No comma before "och" in a list.

## Address and register

- Address one reader as "du". Do not mix "du" and "man" in one text, and do
  not use "Ni" for one reader.
- Swedish prose tolerates less hype than English. "Fantastisk", "otroligt",
  exclamation marks, and superlatives sound louder in Swedish than their
  English counterparts. Understate.

## Typography

These override the English rules in `SKILL.md` for Swedish text:

- **Dashes.** The em dash (—) is not Swedish and is always a tell. Swedish uses
  the en dash, spaced, as a tankstreck. It is correct typography, but AI
  overuses it the same way it overuses the em dash, so rule 13 still applies:
  prefer a comma or a period. The unspaced en dash in ranges ("1–3 maj",
  "sidorna 10–12") is correct and stays.
- **Quotes.** Swedish uses ”...” (both marks the same shape) or straight
  quotes. English “...” is a tell. In plain text and Markdown, straight quotes
  are fine.
- **Numbers.** Decimal comma (3,5), a space as thousands separator (12 000),
  and times as "kl. 14.00".

## Before and after

Before: I dagens snabbföränderliga digitala landskap spelar AI en avgörande
roll för företag som vill ligga i framkant.
After: Många företag använder AI för att svara på kundfrågor snabbare.

Before: Lösningen möjliggör en sömlös integration, vilket bidrar till ökad
effektivitet.
After: Integrationen tar en eftermiddag och kräver ingen ny server.

Before: Datan valideras och sparas sedan i databasen.
After: Jobbet validerar datan och sparar den i databasen.

Before: Det är värt att notera att vi kommer att adressera detta problem i
nästa version.
After: Vi rättar felet i nästa version.

Before: Snabbare. Enklare. Smartare.
After: Appen startar på under en sekund och kräver inget konto.
(Use the real number from the source, or ask for it.)
