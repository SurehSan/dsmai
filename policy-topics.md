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
- **No other code changes:** `map.js` and `scripts/check.js` loop over whatever layers exist, so they don't assume eight.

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
