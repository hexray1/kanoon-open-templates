# Kanoon Open Templates

An open, MIT-licensed library of Indian legal document templates and
language-access components, extracted from the live [KanoonAI](https://kanoonainew.vercel.app)
product (200 document types across 17 categories, 79 languages, guest-only,
no login).

**Maintainer:** Pankach Ray, solo founder of [Infinex](https://infinexai.vercel.app), India.
**Licence:** MIT. **Stage:** new open project, early and honest about it —
the parent product is live and pre-revenue; no user numbers are claimed here.

## Why this exists

Most Indians who need a rent agreement, a legal notice, or an affidavit
cannot afford a lawyer for a first draft, and the templates floating around
the internet are usually in English legalese, copied from foreign formats, or
locked behind paywalls. KanoonAI already drafts these documents in 79
languages. This repository opens the layer underneath it — the templates,
document schemas, and multilingual structure — so anyone can inspect, reuse,
and build legal-help tools for Indian languages on top of it.

## What is open here

- `templates/` — general-purpose Indian legal document templates with
  clearly marked `[PLACEHOLDER]` fields, clause explanations in plain
  language, and a checklist of what to fill in before signing.
- `funding.json` — funding manifest (FOSS United format) describing this
  project and its maintainer.

Planned, as the library grows: document schemas (fields, validation rules),
multilingual prompt/validation layers, and an open evaluation suite for
anti-fabrication checks in generated legal text.

## What stays proprietary

The hosted KanoonAI product — its generation pipeline, hosted infrastructure,
and product experience — remains a commercial product of Infinex. This
repository is the commons layer: templates and language-access components
that anyone may run, fork, and build on under the MIT licence.

## Templates in this release

1. [Rent Agreement Outline](templates/rent-agreement.md)
2. [Non-Disclosure Agreement (NDA) Outline](templates/nda.md)
3. [Freelancer Agreement Outline](templates/freelancer-agreement.md)
4. [Legal Notice Format](templates/legal-notice.md)
5. [Affidavit Format](templates/affidavit.md)

## Important disclaimer

These are **general templates for information and first-draft purposes only.
They are not legal advice.** Laws and stamp-duty/registration requirements
vary by state and by situation. Before signing or relying on any document,
get it reviewed by a qualified advocate in your jurisdiction, and check
current stamp paper and registration requirements locally.

## Contributing

Corrections, state-specific notes, and translations into Indian languages
are welcome via issues and pull requests. Please keep templates general —
never commit anyone's personal details.
