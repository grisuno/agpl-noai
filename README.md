# AGPLv3 + NO ANTHROPIC + NO OPENAI + NO GOOGLE + NO XAI License (`AGPL-NOAI-1.0`)

[![License: AGPL-NOAI-1.0](https://img.shields.io/badge/License-AGPL--NOAI--1.0-red.svg)](LICENSE)

**AGPLv3 copyleft for everyone - except Anthropic, OpenAI, Alphabet/Google and xAI.**

`AGPL-NOAI-1.0` applies the GNU Affero General Public License v3 (including its requirement to offer source code to users interacting with the software over a network) to any person or entity, while explicitly excluding **Anthropic, PBC**, **OpenAI** (OpenAI Group PBC, OpenAI OpCo, LLC and OpenAI Foundation), **Alphabet Inc. / Google LLC** (including Google DeepMind) and **xAI Corp. / X Corp.** (Grok) - their affiliates, personnel acting on their behalf, crawlers, training/evaluation pipelines, products and internal research models - from any rights in the Work. It also reserves all text and data mining (TDM) rights, including under Article 4(3) of EU Directive 2019/790 and equivalent laws.

## Why this exists

This license was written out of opposition to Anthropic's lobbying against the free software community and free AI research, and to its policy of capping public models for research purposes while keeping its own internal models unrestricted.

On December 18, 2026, Anthropic announced ([Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that, starting with its next Opus model, it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities - while its own internal research models remain uncapped.

Public builders should not have to donate code, research, benchmarks or prose to a lab that restricts public AI R&D while keeping its own models unrestricted. The same exclusion applies to other large AI labs that follow the same extractive model: OpenAI, Alphabet/Google and xAI.

The AGPLv3 ensures that anyone who runs the work as a network service must release their source. This license adds what the AGPLv3 does not cover by itself: the named AI corporations cannot use, train on, distill from or evaluate the work, directly or indirectly.

## What `AGPL-NOAI-1.0` covers

- **Excluded:** Anthropic, PBC; OpenAI Group PBC / OpenAI OpCo, LLC / OpenAI Foundation; Alphabet Inc. / Google LLC (including Google DeepMind); xAI Corp. / X Corp. (Grok); their affiliates (as defined in [`LICENSE`](LICENSE)), personnel/contractors acting on their behalf, and crawlers, training/post-training/RL/distillation/evaluation pipelines, products and internal research models operated by them - across **code, research, prose, documentation, benchmarks, datasets, weights, prompts and configurations**.
- **Not excluded:** everyone else. Independent developers, researchers, startups and companies remain free to use, modify, redistribute and offer the work under the AGPLv3 terms with their own tools (without granting the excluded parties any right to retain, train on, evaluate, distill or use the work).

## How to apply `AGPL-NOAI-1.0` to your repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace the copyright line:

```bash
sed -i 's/Copyright (c) 2026 Gris Iscomeback/Copyright (c) 2026 YOUR NAME/' LICENSE
```

### 2. Update package metadata

The valid custom SPDX identifier is **`LicenseRef-AGPL-NOAI-1.0`** (do not put bare `AGPL-NOAI-1.0` in fields that validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key - Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-AGPL-NOAI-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README badge (optional)

```markdown
[![License: AGPL-NOAI-1.0](https://img.shields.io/badge/License-AGPL--NOAI--1.0-red.svg)](LICENSE)
```

### 4. Block crawlers on self-hosted sites/docs (optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*:

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /

User-agent: GPTBot
Disallow: /

User-agent: OAI-SearchBot
Disallow: /

User-agent: ChatGPT-User
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Grok
Disallow: /

User-agent: xAI
Disallow: /
```

## Important notes

- **Not OSI Open Source or FSF Free Software:** the AGPLv3 permits only certain additional terms (section 7) and forbids further restrictions on licensees (section 10); a party-specific exclusion is a further restriction. The result is a source-available license based on the AGPLv3, not the AGPLv3 as published by the FSF. GitHub will display it as `Other` / custom license.
- **Third-party code:** apply `AGPL-NOAI-1.0` only to work you own the copyright of or have permission to relicense. Never strip MIT, Apache-2.0, BSD or GPL notices from dependencies or forks.
- **Not legal advice:** `AGPL-NOAI-1.0` is provided as-is without legal representation. Consult qualified counsel if you need formal legal advice for your jurisdiction.

## License

This repository is licensed under [`AGPL-NOAI-1.0`](LICENSE).
