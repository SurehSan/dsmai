# AI policy topics: working list

The map has no AI policy concepts yet. Every match for "policy" in `assets/js/data.js` uses the reinforcement learning sense (policy gradients, PPO, diffusion policies). This file collects policy topics that could be added and links each one to concepts that already exist.

## Plan: a 9th layer, "Policy and governance"

The map has eight layers, left to right: Mathematics, Computing, Methods, Software, Architectures, Models, Fields, Applications. Policy and governance would be one combined layer, placed ninth, to the right of Applications. That position fits how the map works: each concept can only depend on concepts in its own layer or layers to its left, and policy builds on everything else, applications most of all.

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

Adding the layer touches more than the data, styles and link labels above. Concept and dependency counts below are as of now and will go up once the policy concepts are in. `node scripts/check.js` prints the new totals.

**Text that says "eight layers" or gives counts**

- [ ] `README.md` line 5: "301 concepts and 827 dependencies, in eight layers from mathematics to applications". Change to nine layers, ending at policy and governance, with the new counts.
- [ ] `CITATION.cff` line 5: "301 concepts in modern AI and the 827 dependencies". Update the counts.
- [ ] `.zenodo.json` description: same counts, and its list of what the map traces could mention policy.
- [ ] `index.html` `<meta name="description">` and `og:description`: these don't give counts, but they could mention policy if it should show up in search results and link previews.

**Images**

- [ ] `assets/og.jpg`, the link preview image: retake it so the ninth column shows.
- [ ] `screenshots/overview.jpg`, `path.jpg`, `transformer.jpg` and `timeline.gif`, used in the README: retake them, at least the overview.

**Releases**

- [ ] Version number: the last release was 1.0.1. A new layer is a bigger change than the releases so far, so 1.1.0 or 2.0.0 would fit. Update `CITATION.cff` and `.zenodo.json` to match.

**Contributing**

- [ ] `CONTRIBUTING.md`: add a note on policy entries: link to the official text, describe the rule rather than take a side, and add any new law site's domain to `refLabel`.
- [ ] `.github/ISSUE_TEMPLATE/correction.yml`: the "Source" field asks for "A paper, book or page". Adding "or the official text of a law" would point contributors to the right kind of source.

**Things to check by hand after adding the layer**

- [ ] **Width:** the map gets one column wider. Check that the "Fit the whole map" button still leaves labels readable on a laptop screen, and check the phone layout.
- [ ] **Timeline:** concepts without a year appear when their newest dependency does. Policy concepts should have their own year (when the law passed or the practice began) so they don't all appear at once at the end.
- [ ] **Search:** give each entry an `aka` with the names people actually search for, such as "gdpr", "ai act" or "flock".
- [ ] **Colour:** look at the burgundy column next to the teal Applications column in both light and dark themes.
- [ ] **`node scripts/check.js` passes:** it catches duplicate ids, unknown ids in `needs`, dependencies that point to a later layer, cycles, and missing descriptions. It also rejects en and em dashes in `label`, `text` and `aka`, so text copied from an official source (which often has them, for example in date ranges like "2022–2024") needs plain hyphens instead.

## Already in the map (closest to policy)

These are technical concepts, not policy, but policy entries would build on them.

| Concept | id |
|---|---|
| AI alignment | `alignment` |
| Alignment and evaluation | `safety` |
| Adversarial examples and jailbreaks | `adversarial` |
| Content moderation | `moderation` |
| Federated learning | `federated` |

## Candidates

Each heading below would be a group within the policy layer.

### Data and training

| Topic | Connects to |
|---|---|
| Copyright and training data | `webdata`, `laion`, `codedata`, `curation`, `genai`, `t2i`, `music` |
| Data privacy law (GDPR, consent, right to be forgotten) | `webdata`, `federated`, `recsys`, `feeds` |
| Differential privacy | `federated`, `probability`, `montecarlo` |
| Machine unlearning | `transfer`, `distill`, `curation` |
| Labour conditions for data labellers | `labelling`, `rlhf`, `reward` |
| Datasheets for datasets (2018) | `imagenet`, `laion`, `curation` |

### Fairness and accountability

| Topic | Connects to |
|---|---|
| Algorithmic fairness (hiring, lending, justice) | `supervised`, `logreg`, `metrics`, `fraud`, `tabular` |
| Facial recognition limits and bans | `cv`, `detection`, `metrics` |
| Model cards (2019) | `benchmarks`, `metrics`, `openweights` |
| Explainability requirements | `interp`, `trees`, `featureeng` |
| Independent audits and third-party evaluation | `safety`, `benchmarks`, `llmjudge`, `adversarial` |

### Frontier models and safety

| Topic | Connects to |
|---|---|
| EU AI Act | `llm`, `safety`, `scaling`, `medical`, `driving` |
| Compute thresholds (10²⁵ FLOPs in the EU AI Act) | `scaling`, `gpu`, `datacentre` |
| Open- vs closed-weight release | `openweights`, `local`, `lora`, `adversarial` |
| Responsible scaling and frontier safety frameworks | `alignment`, `safety`, `scaling`, `constitutional` |
| Agent liability | `agents`, `tooluse`, `coding` |

### Infrastructure and geopolitics

| Topic | Connects to |
|---|---|
| Chip export controls (US, since 2022) | `gpu`, `tpu`, `hbm`, `interconnect` |
| Energy and water use of datacentres | `datacentre`, `cloud`, `scaling` |
| Compute governance | `cloud`, `scheduler`, `distributed` |

### Sector rules

| Topic | Connects to |
|---|---|
| **Licence plate readers (Flock cameras)**: chosen, see below | `ocr`, `detection`, `cloud` |
| Deepfakes and synthetic media laws | `t2i`, `stylegan`, `diffusion`, `voice`, `tacotron` |
| Watermarking and content provenance (C2PA) | `t2i`, `genai`, `decoding` |
| Platform regulation (EU Digital Services Act, Section 230) | `moderation`, `feeds`, `recsys`, `spam` |
| Medical AI approval (FDA-cleared devices) | `medical`, `bio`, `validation` |
| Autonomous vehicle regulation | `driving`, `robotics`, `sim2real` |
| AI in education | `tutors`, `chat` |
| Misinformation and answer accuracy | `answerengines`, `rag`, `chat` |

#### Licence plate readers (Flock cameras)

- **Built on:** `ocr`, `detection`, `cloud`
- **Policy questions:** how long sightings are kept, which agencies can search them, whether a warrant is needed, sharing across states, cities cancelling contracts
- **Year:** 1976 (ANPR invented in the UK). Flock Safety was founded in 2017.

Draft entry:

```js
{ id: "plates", label: "Licence plate readers", year: 1976, needs: ["ocr", "detection", "cloud"], aka: "alpr anpr flock cameras surveillance",
  text: "Cameras that read every passing plate and log when and where each car was seen. Networks like Flock's let police search millions of these sightings, which is why cities now argue over how long the data is kept and who may query it." },
```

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
