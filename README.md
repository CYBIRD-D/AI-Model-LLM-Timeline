# AI Model Timeline

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](./LICENSE)

An interactive release-history explorer for text-generating AI models, hosted on GitHub Pages.

**Live site:** https://cybird-d.github.io/AI-Model-LLM-Timeline/

## Features

- Company swimlanes with **separate Open and Closed subtracks**. Companies with only one matching status do not show an empty subtrack.
- Chronologically positioned release cards, with automatic **vertical collision avoidance** and dynamic track height.
- **Overview** aggregates nearby releases; **Releases** uses concise **Family** cards for compatible same-day variants (e.g. `GPT-4.1 Family`); **All models** displays individual models where appropriate **but preserves those same-day Family cards** (also when zoom is at maximum). Clicking a Family card shows its original model names and release date.
- **Dots** aligns releases on flagship, secondary and other rows within each company's Open and Closed tracks. Each existing release group stays together and uses its highest member tier at launch. Release groups on the same date and row share a marker. Hover or focus a marker to preview its models. Click or tap it to open release details.
- Compact cards omit redundant prefixes such as GPT, Gemini and Claude while preserving distinguishing names such as gpt-oss, Gemma, QwQ, Next, Omni and VL. Hover text, search and Details retain full names. Vertical tracks still avoid collisions.
- Qwen, Gemma and early GLM families are derived from actual model identifiers. Same-day parameter variants remain one Family card at every zoom in the card modes. Qwen Next / Omni / VL / Coder / Math, Gemma / Gemma 3n / PaliGemma / MedGemma, and GLM-4 / GLM-4V / GLM-Z1 / Rumination stay distinct. GLM checkpoint dates and the Chat-1M context variant remain separate.
- Existing dataset labels that cannot be unambiguously split (for example a family label without specific model names) remain intact rather than fabricating IDs.
- Search across companies, titles, model names, dates and capabilities.
- Company, availability, capability, and precise **month-to-month** range controls. Click either date button to open a consistent year / 12-month picker with keyboard support; the selectable range extends to the current month, even if newer releases have not yet been added.
- **Collapsible filters** on the left, a taller timeline window, and optional **Expand** workspace mode.
- Scrollable timeline on desktop, responsive filters and list mode for mobile.
- Details drawer and shareable filter URLs.
- Light/dark themes and keyboard support (press `/` to search; `Escape` closes the drawer).

## Dataset and verification

The timeline "Named models" counter counts expanded display labels derived from explicitly specified variants. Because some legacy source labels are ambiguous, it is not a definitive count of all published models.

The site loads its release records from [`data/releases.json`](./data/releases.json). This file currently contains **376 release entries**. Four duplicate weight-publication events have been merged into their original model launches. Entries migrated from the previous HTML version are **not automatically validated**; newly added entries carry source URLs and verification status.

**Coverage:** Updated December 26, 2026 through [Hy4.1 flash](https://huggingface.co/tencent/Hy4.1-flash) on December 24. The December update also includes Mistral 5 Nano and Flash, Claude Opus and Sonnet 5.6, and Kimi K3.2 Flash. Historical coverage is selective, and entries without primary sources carry an unverified label.

Qwen4-35B-A3B uses the [first documented public weight availability on December 3](https://rits.shanghai.nyu.edu/ai/qwen4-35b-a3b-open-weights-day-one-support). The [Qwen release log](https://github.com/QwenLM/Qwen4#news) dates its announcement to December 4.

A data entry has the following structure:

```json
{
  "id": "unique-event-id",
  "company": "goog",
  "date": "2026-05-07",
  "title": "Gemini 3.1 Flash-Lite",
  "models": ["Gemini 3.1 Flash-Lite"],
  "availability": "closed",
  "capabilities": ["Multimodal"],
  "source": null,
  "verification": "unverified"
}
```

## Release dates and availability

**Dates always use the original public model launch**, including an initial API or public preview release. Later weight publication is stored as `weight_release_date` and `weight_source` in that record, appears in Details, and does not create a second model launch. Distinct checkpoint revisions retain their own dates. The Grok-1 Base checkpoint is separate from the earlier dialogue-tuned Grok product, as xAI's [release announcement](https://x.ai/news/grok-os) explicitly distinguishes them.

**Open includes published models and models with an explicit, sourced commitment to publish weights within a few months.** An unspecified future intention alone is insufficient. `weight_status: "announced"` and `weight_release_window` retain the actual promise; they do not claim the weights were already published. `weight_status: "published"` and `weight_release_date` record confirmed publication. Classification does not move a launch to the weight publication date.

| Model | Timeline date | Weight information in Details |
| --- | --- | --- |
| MiniMax M3 | 2026-06-01 | Published 2026-06-12 |
| Kimi K3 | 2026-07-16 | Published 2026-07-27 |
| DeepSeek-V4-Flash-Vision-Exp | 2026-08-21 | Published 2026-08-31 |
| MiniMax M3.1 Flash | 2026-10-19 | Published 2026-10-23 |
| Kimi K3.1 Pro | 2026-10-23 | Published 2026-11-04 |
| Mistral Large 4 | 2026-10-29 | Published 2026-10-29 |
| Tencent Hy4 | 2026-11-04 | Published 2026-11-20 |
| MiniMax M4 | 2026-12-03 | Publication targeted within a few weeks, pending safety evaluations |
| Kimi K3.2 Flash | [2026-12-21](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html) | [Weights announced for the coming weeks](https://www.kimi.com/en/blog/kimi-k3-2-flash) |

The October 6 Mistral Large 4 API preview is Closed. Mistral released the [separately post-trained production version](https://mistral.ai/news/mistral-large-4-oss/) with weights on October 29.

## November 13, 2026: Carbon, Hydrogen, Ember, and Qwen4-Max Preview

Five official, dated releases have been added to the timeline (four November 13 additions plus the formal Hy4 correction):

| Release date | Model | Availability at release | Official source |
| --- | --- | --- | --- |
| 2026-11-04 | Tencent Hy4 (formal launch) | Open (weights published November 20) | [Tencent](https://www.tencent.com/tencent-launches-hy4-joining-the-ranks-of-the-worlds-leading-open-source-ai-models/) |
| 2026-11-09 | Muse Ember 1.0 (API model ID: `muse-ember-1.0`) | Closed | [Meta AI Research](https://research.meta.ai/blog/muse-ember) |
| 2026-11-10 | Gemini 4 Carbon | Closed | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| 2026-11-11 | Qwen4-Max-Preview (`qwen4-max-preview`) | Closed | [Alibaba Cloud](https://www.alibabacloud.com/help/en/model-studio/qwen4-max-preview) |
| 2026-11-12 | Gemini 4 Hydrogen | Closed | [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |

Qwen4-Max Preview was available on Token Plan from November 11 to 25. The [standard Qwen4-Max release](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max) followed on November 16 under its own model ID. Google's general Carbon release started on November 10 after an earlier restricted rollout.

Tencent's August 28 Hy4 Preview and November 4 Hy4 are distinct releases. The November 20 publication of the [formal Hy4 weights](https://huggingface.co/tencent/Hy4) appears in the latter release's Details.

## October 24, 2026: checkpoint revisions and launches

**Dated DeepSeek variants are separate release events**, even if the model family or stable API alias remains the same. For example `DeepSeek-V4.1-Flash` on **Sep 10** and `DeepSeek-V4.1-Flash-1017` on **Oct 17** are different checkpoints. The suffix `-1017` identifies the checkpoint revision date (MMDD), **not** a price tier, separate model family, or independent API alias. The API name `deepseek-flash` automatically serves the current revision. Other versions added are:

| Date | Checkpoint / event | Availability at event |
| --- | --- | --- |
| 2024-06-28 | DeepSeek-V2-Chat-0628 | Open |
| 2024-07-24 | DeepSeek-Coder-V2-Instruct-0724 | Open |
| 2026-07-31 | DeepSeek-V4-Flash-0731 | Open |
| 2026-08-13 | DeepSeek-V4-Pro-0813 | Open |
| 2026-08-21 | DeepSeek-V4-Flash-Vision-Exp | Open; August 31 weight publication is metadata |
| 2026-10-17 | DeepSeek-V4.1-Flash-1017 | Open |

Also corrected the existing `DeepSeek-V3-0324` release date from March 25 to **March 24, 2025** using DeepSeek's official changelog. The original DeepSeek V4 Preview release on April 24 remains separately recorded.

**Newly released model events:**
- **October 19:** `MiniMax-M3.1-Flash` launched via API. Its Open record keeps this date; the October 23 weight publication under the **MiniMax Community License** appears in Details.
- **October 23** brought `Kimi K3.1 Pro` to Kimi apps, Code, Work and API. Moonshot published the [weights](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) on November 4. Highspeed serves the same model.

Use DeepSeek's [API changelog](https://api-docs.deepseek.com/updates/) and [1017 release announcement](https://api-docs.deepseek.com/news/news261017/), [Moonshot's Kimi Code release history](https://www.kimi.com/code/docs/en/kimi-code/whats-new.html), MiniMax's [October 19 announcement](https://www.minimax.io/blog/minimax-m31f), and the [official October 23 weights](https://huggingface.co/MiniMaxAI/MiniMax-M3.1-Flash) to audit these dates. The model drawer links to first-party weight repositories where applicable.

## 2026 source-backed update

This refresh uses the [companion API pricing repository](https://github.com/CYBIRD-D/LLM-API-Official-Pricing-Tracker) **as a discovery aid**, not as a publication-date authority. Release dates and Open / Closed labels are checked against first-party announcements, model cards, API release notes and officially linked downloadable model weights where possible. If only a dated API snapshot identifier is known (for example Qwen3.7 Flash's July 15 version), the record is explicitly marked `provisional`, not a verified first-public release date. Providers with no pricing record are covered separately.

| Company | Newly added events | Primary sources |
| --- | ---: | --- |
| OpenAI | 5 | OpenAI product announcement pages |
| Anthropic | 8 | Anthropic newsroom |
| Google | 6 | Gemini API changelog |
| Meta | 5 | Meta AI Research and Meta Newsroom |
| Mistral | 2 | Mistral release posts and model documentation |
| DeepSeek | 1 | DeepSeek API update / official model files |
| Qwen | 6 | Alibaba Model Studio release list and Qwen GitHub |
| xAI | 4 | xAI release posts and API changelog |
| GLM / Z.AI | 3 | Z.AI model launch blog |
| Moonshot / Kimi | 4 | Kimi announcements and Kimi Code changelog |
| MiniMax | 2 | MiniMax's model announcement and June 12 downloadable weights |

**One model launch, with separate weight metadata.** The timeline dates Kimi K3 to July 16 and MiniMax M3 to June 1, 2026. Their July 27 and June 12 weight publications appear in Details.

The timeline covers language models that generate text, including multimodal and text translation models. It excludes world models, embedding models, OCR-only systems and models limited to image, video, audio or transcription output. API speed tiers use their underlying model's release entry. The original April 29 Mistral Medium 3.5 entry was also corrected to Open based on Mistral's first-party model lifecycle and licensing documentation.

**Availability is the model's category under this project's policy.** The original launch date stays fixed when weight information is updated. Do not add duplicate model launches for weight publication.

Do not assign availability on a company-wide basis: Google, Mistral, Qwen, GLM, MiniMax and Moonshot may have both kinds of releases. The new code no longer automatically forces every release from certain companies to `open`.

Please supply authoritative announcement/model-card references when updating entries and set `verification` only after the event has been checked against the stated source. The `datasetUpdated` field indicates when dataset contents were edited, not how current the covered releases are; use `coverageThrough` for the most recent actual release date.

## Local development

No build step or dependencies are necessary. Serve the repository through a local HTTP server (because `fetch()` does not work reliably from `file://`):

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

Run the grouping, label and release-date regression checks with Node.js:

```sh
node --test tests/grouping.test.cjs
```

## Files

- `index.html` — semantic page structure.
- `styles.css` — responsive themes, swimlanes, cards, and drawer.
- `app.js` — loading, layout, filtering, grouping, navigation and interactive month selection.
- `data/releases.json` — editable release-history database with per-event source, verification status and optional event type / notes.

The repository uses a static site so the current GitHub Pages publishing configuration can serve it without a build pipeline.

## Contributing

Please [open an issue](https://github.com/CYBIRD-D/AI-Model-LLM-Timeline/issues/new) with the model name, exact date, initial availability, official release announcement, and any follow-up model-weight release date.

Related project: [Official LLM API Pricing Tracker](https://github.com/CYBIRD-D/LLM-API-Official-Pricing-Tracker).

Original work by CYBIRD-D is licensed under [MITNC-1.0](./LICENSE). Third-party materials retain their original terms.
