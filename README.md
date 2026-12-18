# World Countries Quiz Data

A clean, **ready-to-use dataset of 194 countries** — name, capital, continent, ISO code and flag emoji — in **JSON and CSV**, plus a tiny capitals & flags quiz you can open in the browser.

Built for teachers, quiz makers, students and developers who need geography data without cleaning it first.

**[Play the demo quiz](https://zhangyu-zjut.github.io/world-countries-quiz-data/quiz.html)** · For a daily world map challenge, country shapes and US states, play **[Geography Games](https://geographygames.io/?utm_source=github&utm_medium=readme)** — free, no sign-up.

## What's inside

| File | Contents |
|---|---|
| [`countries.json`](countries.json) | array of `{ iso2, name, capital, continent, flag }` |
| [`countries.csv`](countries.csv) | same data as CSV |
| [`quiz.html`](quiz.html) | single-file multiple-choice quiz (capitals or flags, filter by continent) |

```json
{ "iso2": "JP", "name": "Japan", "capital": "Tokyo", "continent": "Asia", "flag": "🇯🇵" }
```

Coverage: the 193 UN member states plus Vatican City. Territories with disputed status are not included, and the `capital` field is left empty where the capital itself is disputed (Israel); quizzes skip empty capitals. Counts by continent: Africa 54, Asia 46, Europe 45, North America 23, Oceania 14, South America 12.

## Conventions (read before using in a quiz)

- **One capital per country.** Where a country has several, we use the one most quizzes accept: Bolivia → *Sucre* (constitutional; La Paz is the seat of government), South Africa → *Pretoria* (executive), Netherlands → *Amsterdam*, Sri Lanka → *Sri Jayawardenepura Kotte*, Côte d'Ivoire → *Yamoussoukro*.
- **Continents** use the common 6-continent quiz model. Transcontinental countries are placed by convention: Russia and Cyprus → Europe; Türkiye, Georgia, Armenia, Azerbaijan and Kazakhstan → Asia. Change the `continent` field if your quiz uses a different rule. Central America and the Caribbean are in North America.
- **Names** are short common English names (e.g. "DR Congo", "Czechia", "Türkiye").
- **Flags** are Unicode regional-indicator emoji. Windows does not render them as flags; use an emoji font such as Twemoji there.

Found an error or a change (capitals do move)? Open an issue or pull request.

## Quick examples

```js
const countries = await (await fetch('https://raw.githubusercontent.com/ZhangYu-zjut/world-countries-quiz-data/main/countries.json')).json();
const europe = countries.filter(c => c.continent === 'Europe');
```

```python
import csv
capitals = {r["name"]: r["capital"] for r in csv.DictReader(open("countries.csv"))}
```

## License

Data and code: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) — public domain, no attribution needed.

## About Geography Games

[![Geography Games screenshot](assets/screenshot.png)](https://geographygames.io/?utm_source=github&utm_medium=screenshot)

