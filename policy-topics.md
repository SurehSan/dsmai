# AI policy topics: working list

This file collects AI policy topics for the map and links each one to concepts that already exist. Before this work the map had no policy concepts: every match for "policy" in `assets/js/data.js` used the reinforcement learning sense (policy gradients, PPO, diffusion policies).

## Status

Implemented: the ninth layer with all 26 policy concepts, its colour, the "Read the law" link label, Licence plate readers in the Applications layer, and the doc updates marked done in "Other things to update". `node scripts/check.js` passes with 328 concepts, 927 dependencies and 9 layers, and the map renders the new column. Not committed yet. The version number stays at 1.1.0, and the screenshots haven't been retaken.

## Plan: a 9th layer, "Policy and governance"

The map had eight layers, left to right: Mathematics, Computing, Methods, Software, Architectures, Models, Fields, Applications. Policy and governance is one combined layer, placed ninth, to the right of Applications. That position fits how the map works: each concept can only depend on concepts in its own layer or layers to its left, and policy builds on everything else, applications most of all.

Proposed layer entry for the `layers` list in `data.js`:

```js
{ id: "policy", name: "Policy and governance", note: "The laws, rules and norms that decide how AI is built and used." },
```

What adding it involves:

- **`data.js`:** add the layer entry above, then add its concepts with `add("policy", "<group>", [...])`.
- **`map.css`:** add a colour for the new layer, `--l8`, in the three places the other layer colours are defined (light theme and both dark-theme blocks). See "Colour" below.
- **`map.js`:** give `refLabel` a third case so links to laws say "Read the law". See "Link labels" below.
- **Layout and checks need nothing:** the rest of `map.js` and `scripts/check.js` loop over whatever layers exist, so they don't assume eight.

### Colour

The policy layer is a slightly lighter burgundy, so it stands apart from the other eight layers.

| Theme | `--l8` | Contrast with the page background |
|---|---|---|
| Light (page `#faf8f2`) | `#9b2f50` | 6.8:1 |
| Dark (page `#111412`) | `#e0849f` | 7.0:1 |

- **Lighter than classic burgundy:** classic burgundy is `#800020`. `#9b2f50` keeps the same red-purple hue but is lighter and a little softer.
- **Distinct from the nearest layer colours:** the two closest are Fields (`--l6`, plum `#6d3b5e`) and Architectures (`--l4`, rust `#a6402a`). The burgundy is more saturated than the plum and leans toward pink rather than orange, unlike the rust. Its neighbour on the map is Applications (`--l7`, teal `#2b6a73`), which is close to its opposite, so the two columns read clearly apart.
- **Readable:** both values pass WCAG AA for normal text (4.5:1) and sit in the same range as the other layer colours, which run from about 5.4:1 to 8.1:1 in the light theme and 7.2:1 to 9.9:1 in the dark theme. (Models, `#b0820f`, is the exception in the light theme at 3.3:1.)

The lines to add to `map.css`:

```css
/* light theme, in :root after --l7 */
--l8:#9b2f50;

/* dark theme, in both dark blocks after --l7 */
--l8:#e0849f;
```

### Link labels

The link under a concept's title gets its text from `refLabel` in `assets/js/map.js`. Right now there are two cases: "Read the paper" for arXiv, Nature, DOI and PDF links, and "Project site" for everything else. Without a change, every EUR-Lex, US Code and Federal Register link would show as "Project site →", which is wrong for a law.

Current code:

```js
const refLabel = (url) => (/arxiv\.org|nature\.com|doi\.org|\.pdf$/.test(url) ? "Read the paper" : "Project site");
```

With the third case:

```js
const refLabel = (url) =>
  /eur-lex\.europa\.eu|uscode\.house\.gov|federalregister\.gov|govinfo\.gov/.test(url) ? "Read the law"
  : /arxiv\.org|nature\.com|doi\.org|\.pdf$/.test(url) ? "Read the paper"
  : "Project site";
```

- **The law check comes first:** EUR-Lex and GovInfo also serve PDFs, and those would otherwise match `\.pdf$` and say "Read the paper".
- **The sites are named one by one, not every `.gov` site:** the FDA device list is on fda.gov, but it's a list of devices, not a law, so "Project site" fits it better. The C2PA specification is a standard, so it also stays "Project site".
- **The list grows with the layer:** each new source of laws (a state legislature, the UK's legislation.gov.uk) needs its domain added here.

## Concept detail panel

Clicking a concept opens a detail panel, built by `showNode` in `assets/js/map.js`. Every policy concept gets the same panel, filled in from its entry in `data.js` and from the dependency graph. Nothing in the panel needs to change for the new layer.

Template, with what fills each part:

```text
09 Policy and governance · <group>              ← layer number and name, then the entry's group

<label>                                          ← label
<year>   <Read the law | Read the paper | Project site> →    ← year and ref (see "Link labels")

<text>                                           ← text

<n>  concepts beneath it                         ← everything it rests on, at every level
<n>  that depend on it                           ← everything built on it, at every level
<n>  levels in its longest chain                 ← longest run of prerequisites down to Mathematics

The mathematics underneath                       ← one row per Mathematics group it uses
<Linear algebra>   ■■■■□□   <used>/<total>       ← how many of that group's concepts are beneath it

Made directly on                                 ← its needs list
<concept> <concept> ...

Leads directly to                                ← concepts whose needs list includes it
<concept> ...  (or "Nothing yet. This is where the map ends.")

[Study list: <n> concepts in order]              ← all its prerequisites, sorted for learning
[Trace a path from here]                         ← pick a second concept to see how they connect
Or shift-click any concept to see how the two connect.
```

What the panel would look like for policy concepts:

- **The layer header reads "09 Policy and governance":** the number comes from the layer's position, so it appears with no extra work.
- **"Leads directly to" will usually be empty:** the policy layer is the last one, so nothing to its right can depend on it. Only other policy concepts in the same layer can, for example an "EU AI Act" entry that needs "Compute thresholds".
- **"Concepts beneath it" will be large:** policy concepts sit on top of everything, so their study lists will be long. That's expected, and it shows how much technology each rule touches.
- **The paragraph should say what the rule does, not argue for or against it:** existing entries describe and explain, and the Flock draft follows that pattern by stating what the debate is about.

## Other things to update

Adding the layer touches more than the data, styles and link labels above. `node scripts/check.js` prints the current totals if more concepts are added later.

**Text that says "eight layers" or gives counts**

- [x] `README.md` line 5: now "328 concepts and 927 dependencies, in nine layers from mathematics to applications and the policy that governs them".
- [x] `CITATION.cff` line 5: counts updated to 328 and 927.
- [x] `.zenodo.json` description: counts updated to 328 and 927. Its list of what the map traces was left as it is.
- [x] `index.html` `<meta name="description">`: now "...from linear algebra to LLMs and AI policy...". `og:description`: now "Pick any concept in modern AI, from the maths to the laws that govern it, and see everything under it in the order to learn it."

**Images**

- [ ] `assets/og.jpg`, the link preview image: retake it so the ninth column shows.
- [ ] `screenshots/overview.jpg`, `path.jpg`, `transformer.jpg` and `timeline.gif`, used in the README: retake them, at least the overview.

**Releases**

- [x] Version number: decided to leave it at 1.1.0 in `CITATION.cff` and `.zenodo.json`.

**Contributing**

- [x] `CONTRIBUTING.md`: new "Policy and governance entries" section: link to the official text, describe the rule rather than take a side, and add any new law site's domain to `refLabel`.
- [x] `.github/ISSUE_TEMPLATE/correction.yml`: the "Source" field now adds "For a law or rule, the official text."

**Things to check by hand after adding the layer**

- [ ] **Width:** the map gets one column wider. Check that the "Fit the whole map" button still leaves labels readable on a laptop screen, and check the phone layout.
- [x] **Timeline:** 24 of the 26 policy concepts have their own year. Labour conditions for data labellers and Agent liability don't.
- [x] **Search:** every entry has an `aka`, including "gdpr", "ai act", "flock", "dsa", "section 230" and "c2pa".
- [x] **Colour:** checked in headless screenshots of both themes. The burgundy shows in the "09" column number and the panel, next to the teal "08".
- [x] **`node scripts/check.js` passes.** Its per-layer summary was widened so "Policy and governance" lines up. It catches duplicate ids, unknown ids in `needs`, dependencies that point to a later layer, cycles, and missing descriptions. It also rejects en and em dashes in `label`, `text` and `aka`, so text copied from an official source (which often has them, for example in date ranges like "2022–2024") needs plain hyphens instead.

## Already in the map (closest to policy)

These are technical concepts, not policy, but policy entries would build on them.

| Concept | id |
|---|---|
| AI alignment | `alignment` |
| Alignment and evaluation | `safety` |
| Adversarial examples and jailbreaks | `adversarial` |
| Content moderation | `moderation` |
| Federated learning | `federated` |

## Concepts on the map

All 26 candidate topics are now in the policy layer, in five groups. Licence plate readers moved to the Applications layer, and two policy concepts build on it. The tables give each entry's id, year, what it needs, and its source.

### Applications › Physical world

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Licence plate readers (Flock cameras) | `plates` | 1976 | `ocr`, `detection`, `cloud` | none |

Its paragraph now describes the technology only. The policy questions (how long sightings are kept, who may search them, whether a warrant is needed) moved into Facial recognition and surveillance limits.

Built on by: `privacylaw`, `surveillance`.

### Policy › Data and training

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Copyright and training data | `copyright` | 2022 | `webdata`, `laion`, `codedata`, `curation`, `genai`, `t2i`, `music` | none |
| Data privacy law | `privacylaw` | 2016 | `webdata`, `federated`, `recsys`, `feeds`, `plates` | GDPR, EUR-Lex |
| Differential privacy | `diffpriv` | 2006 | `probability`, `montecarlo` | none |
| Machine unlearning | `unlearning` | 2019 | `transfer`, `distill`, `curation` | arXiv 1912.03817 |
| Labour conditions for data labellers | `labelwork` | none | `labelling`, `rlhf`, `reward` | none |
| Datasheets for datasets | `datasheets` | 2018 | `imagenet`, `laion`, `curation` | arXiv 1803.09010 |

### Policy › Fairness and accountability

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Algorithmic fairness | `fairness` | 2016 | `supervised`, `logreg`, `metrics`, `fraud`, `tabular` | arXiv 1609.05807 |
| Facial recognition and surveillance limits | `surveillance` | 2019 | `cv`, `detection`, `metrics`, `plates` | NIST IR 8280 |
| Model cards | `modelcards` | 2019 | `benchmarks`, `metrics`, `openweights` | arXiv 1810.03993 |
| Explainability requirements | `explain` | 2016 | `interp`, `trees`, `featureeng` | arXiv 1606.08813 |
| Independent audits and evaluation | `audits` | 2020 | `safety`, `benchmarks`, `llmjudge`, `adversarial` | arXiv 2001.00973 |

### Policy › Frontier models and safety

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Compute thresholds | `thresholds` | 2023 | `scaling`, `gpu`, `datacentre` | none |
| EU AI Act | `euaiact` | 2024 | `llm`, `safety`, `scaling`, `medical`, `driving`, `thresholds` | EUR-Lex |
| Open- vs closed-weight release | `release` | 2019 | `openweights`, `local`, `lora`, `adversarial` | arXiv 1908.09203 |
| Frontier safety frameworks | `frontiersafety` | 2023 | `alignment`, `safety`, `scaling`, `constitutional` | none |
| Agent liability | `agentliability` | none | `agents`, `tooluse`, `coding` | none |

### Policy › Infrastructure and geopolitics

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Chip export controls | `exportctl` | 2022 | `gpu`, `tpu`, `hbm`, `interconnect` | Federal Register |
| Energy and water use | `energy` | 2019 | `datacentre`, `cloud`, `scaling` | arXiv 1906.02243 |
| Compute governance | `computegov` | 2024 | `cloud`, `scheduler`, `distributed`, `thresholds`, `exportctl` | arXiv 2402.08797 |

### Policy › Sector rules

| Concept | id | Year | Needs | Source |
|---|---|---|---|---|
| Deepfake laws | `deepfakes` | 2019 | `t2i`, `stylegan`, `diffusion`, `voice`, `tacotron` | none |
| Watermarking and content provenance | `provenance` | 2021 | `t2i`, `genai`, `decoding` | C2PA spec |
| Platform regulation | `platforms` | 2022 | `moderation`, `feeds`, `recsys`, `spam` | Digital Services Act, EUR-Lex |
| Medical AI approval | `medapproval` | 2018 | `medical`, `validation`, `metrics` | FDA device list |
| Autonomous vehicle regulation | `avrules` | 2011 | `driving`, `robotics`, `sim2real` | none |
| AI in education | `aiedu` | 2023 | `tutors`, `chat` | none |
| Misinformation and answer accuracy | `misinfo` | 2023 | `answerengines`, `rag`, `chat` | none |

### Changes from the candidate list

- **Facial recognition limits and bans** became **Facial recognition and surveillance limits**, so it also covers plate reader networks.
- **Responsible scaling and frontier safety frameworks** became **Frontier safety frameworks**, a shorter label covering every lab's version.
- **Deepfakes and synthetic media laws** became **Deepfake laws**, and **Independent audits and third-party evaluation** became **Independent audits and evaluation**. Both labels were shortened to fit the column.
- **Differential privacy** no longer needs `federated`. The idea dates from 2006 and doesn't depend on federated learning, which came in 2016.
- **Medical AI approval** needs `metrics` instead of `bio`. Device approval is about proving accuracy, not protein design.
- **Platform regulation** links to the Digital Services Act (2022) rather than Section 230 (1996). Its year is 2022 because the concepts it needs, such as spam filtering and recommender feeds, came after 1996. The paragraph still mentions Section 230.
- **Within-layer links were added:** the EU AI Act needs Compute thresholds, and Compute governance needs Compute thresholds and Chip export controls.
- **No year:** Labour conditions for data labellers and Agent liability have no clear starting year, so they appear on the timeline with their newest prerequisite.

## Official text for laws and standards

Laws and standards have no arXiv papers, so their entries link to the official text instead. In `data.js`, `ref` is just a URL (the `arxiv()` helper only builds one), so these links can go straight in, for example `ref: "https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng"`.

| Topic | Official text | Notes |
|---|---|---|
| EU AI Act | [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj/eng), EUR-Lex | Published 12 July 2024. Most of it applies from 2 August 2026. |
| Compute thresholds | Same act, Article 51 | Article 51 presumes a general-purpose model has systemic risk above 10²⁵ FLOPs of training compute. |
| GDPR | [Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng), EUR-Lex | Published 4 May 2016. Applies from 25 May 2018. |
| EU Digital Services Act | [Regulation (EU) 2022/2065](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex%3A32022R2065), EUR-Lex | Published 27 October 2022. |
| Section 230 | [47 U.S.C. § 230](https://uscode.house.gov/us/usc/t47/s230/), US House Office of the Law Revision Counsel | US law shielding platforms from liability for what users post. |
| US chip export controls | [87 FR 62186](https://www.federalregister.gov/documents/2022/10/13/2022-21658/implementation-of-additional-export-controls-certain-advanced-computing-and-semiconductor), Federal Register | The October 2022 BIS rule. It has been amended several times since, including in 2023 and 2024. |
| Content provenance (C2PA) | [C2PA specifications](https://spec.c2pa.org/specifications/specifications/2.4/specs/ContentCredentials.html) | An industry standard, not a law. Version 2.4 is the newest found. |
| Medical AI approval | [FDA list of AI-enabled medical devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-enabled-medical-devices) | A list of cleared devices rather than a law. |

The EUR-Lex links point to each act as first published. EUR-Lex also keeps consolidated versions that include later amendments, which matters for the AI Act since parts of it are still being phased in.
