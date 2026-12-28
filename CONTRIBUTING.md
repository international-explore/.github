# Contributing to International Explore

Thank you for contributing to **International Explore** repositories! These organization-wide defaults apply across repositories unless a repository provides its own more specific `CONTRIBUTING.md` (for example, [`china-data-compliance/CONTRIBUTING.md`](https://github.com/international-explore/china-data-compliance/blob/main/CONTRIBUTING.md)).

## Core Principles

1. **Primary Sources Only**: Regulatory records, dates, thresholds, and citations must be backed by verifiable official primary sources (government portals, statutory gazettes, standards bodies, or official repositories). Never submit unsourced claims or unverified AI summaries.
2. **Distinguish Drafts from Enacted Law**: Clearly label public consultations (`draft_for_comment`) and adopted-but-not-yet-effective statutes (`adopted_not_yet_in_force`); never conflate promulgation dates with effective dates.
3. **Verifiable Automation**: Run repository validation gates locally before opening a Pull Request (e.g., `python3 scripts/validate.py` in `china-data-compliance` or `cd compliance && python3 scripts/validate.py` in `awesome-privacy-chinese`).
4. **Privacy First**: Never commit unredacted personal data (PII), credentials, API keys, or proprietary customer information.

## Pull Request Checklist

- Fork the repository and create a focused branch from `main`.
- Keep code, comments, and commit messages in clear English (documentation may follow the repository's Chinese/bilingual convention).
- Verify all links return valid official pages (avoid dead links, search-form URLs, or third-party mirrors when an official source exists).
- Confirm all local validation scripts and GitHub Actions checks pass cleanly.

## Reporting Bugs or Suggesting Additions

- **Broken links / regulatory updates**: Open an issue citing the official URL, document identifier, and exact effective/promulgation dates.
- **New open-source libraries**: Provide the GitHub URL, license, active maintenance status (non-archived), and engineering scope.
- **Security or sensitive-data issues**: Follow [`SECURITY.md`](SECURITY.md) instead of opening a public issue.

## Code of Conduct

Participation in all International Explore repositories is governed by our [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
