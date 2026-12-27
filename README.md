# KDP Self-Publishing Skill for Claude

A Claude skill that guides an author through self-publishing a book on Amazon Kindle Direct Publishing (KDP), from planning the editions to launch and legal deposit. It is written for authors resident in **Australia**, so it covers the steps most KDP guides leave out: Thorpe-Bowker ISBNs, the US tax interview under the US-Australia treaty, GST on eBook sales, and National Library of Australia legal deposit.

## What it does

The skill walks Claude through eleven stages, each ending in a gate so that nothing irreversible (buying ISBNs, ordering a cover, publishing) happens before the earlier work is finished:

0. Plan the editions (formats, trim, paper, imprint, release plan)
1. Finalise the manuscript (front and back matter, permissions, AI disclosure)
2. ISBNs, copyright page and Australian registrations
3. Print interior (trim, bleed, gutter by page count, fonts, images)
4. Kindle eBook (reflowable layout, DOCX, EPUB or KPF, Kindle Previewer)
5. Covers (eBook, paperback full wrap, hardcover)
6. Metadata (title, description, keywords, categories)
7. Rights, pricing and KDP Select
8. Account and tax (W-8BEN, treaty rate, GST)
9. Review and proof
10. Launch, legal deposit and updates

It also includes:

- **Calculators** for spine width, full-wrap cover size, minimum gutter and royalty per copy, which Claude runs in code with your real page count, paper and price instead of estimating.
- **A reference table of KDP requirements**, each with the KDP Help page to re-check it against.
- **A pre-upload checklist** of the most common reasons KDP rejects a file.

## Important: KDP rules change

KDP changed several rules during 2026 (the 70% eBook royalty band widened to US 2.99 to 12.99 dollars, and Kindle Unlimited was renamed Kindle+). The reference facts in this skill were checked on **27 December 2026**, and the skill instructs Claude to re-verify any figure against the live KDP Help pages before relying on it.

This skill provides information, not tax, legal or financial advice. Confirm tax and business registration questions with an accountant.

## Installation

**Claude apps (claude.ai, desktop):** download [kdp-self-publishing.zip](https://github.com/wazzaisgr8/kdp-self-publishing/raw/main/kdp-self-publishing.zip) and upload it under Settings, Capabilities, Skills (or the equivalent in your plan).

**Claude Code:** copy the folder into your skills directory:

```bash
git clone https://github.com/wazzaisgr8/kdp-self-publishing.git
cp -r kdp-self-publishing/kdp-self-publishing ~/.claude/skills/
```

Then ask Claude something like "Help me get my book ready for KDP" or "Work out the cover size for a 280-page 6 x 9 paperback on cream paper".

## Repository structure

```
kdp-self-publishing/
  SKILL.md                The skill itself
kdp-self-publishing.zip   The same skill, packaged for upload to the Claude apps
README.md
LICENSE
```

## Contributing

Corrections are welcome, especially when KDP changes a requirement. Please open an issue or pull request and include a link to the KDP Help page that shows the change. Adaptations for other countries (UK, Canada, New Zealand) would make good additions.

## Licence

[MIT](LICENSE)
