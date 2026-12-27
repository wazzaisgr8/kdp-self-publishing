---
name: "kdp-self-publishing"
description: "Guide an Australian author through self-publishing on Amazon KDP end to end: planning, ISBNs, interior, ebook, cover, metadata, pricing, tax, proofing, launch and legal deposit."
---

# KDP self-publishing (Australian author)

Use this skill whenever the user is preparing, formatting, pricing, uploading, launching or updating a book on Amazon Kindle Direct Publishing (KDP), in any format: Kindle eBook, paperback or hardcover. It is written for an author resident in Australia, so it includes Australian ISBN, tax and legal deposit steps.

## Ground rules

1. **KDP rules change. Verify before you state a number.** Every figure in the "Reference facts" section was checked on 27 December 2026, and several changed during 2026 (the 70% eBook price band widened, Kindle Unlimited was renamed Kindle+). Before giving the user a requirement, price threshold or rate, re-check the KDP Help page listed beside it with WebFetch or WebSearch. If the live page differs, use the live page and say so.
2. **Compute, don't estimate.** Spine width, cover size, margins and royalties are formulas. Run them in code with the user's actual page count, trim, paper and price, and show the inputs.
3. **Never invent facts about the book.** Page counts, ISBNs, prices, categories, bios and blurbs come from the user or their files. Mark gaps as [needs input].
4. **Tax and legal are information, not advice.** Explain what KDP asks and what the official sources say, then recommend the user confirms with their accountant. Do not tell them which tax answers to give.
5. **Writing style.** For any copy the user will publish (description, author bio, A+ content, back-cover blurb), follow the author's own style guide or house style skill if they have one. Otherwise default to the spelling of the author's home market (Australian English for an Australian author). Marketing copy may be warmer than the body text, but no hype words.
6. **Deliverables.** Keep the launch checklist as a Tasks or Docs artifact the user can tick off, and the metadata and pricing workings as a Sheets artifact, when those types are available. Files KDP needs (PDF interior, cover PDF, EPUB/DOCX) are delivered as files.

## The workflow

Work through these stages in order. Each ends with a gate: do not start the next stage's irreversible steps (buying ISBNs, ordering covers, publishing) until the gate is met. When the user arrives mid-process, find their stage and check the earlier gates quickly.

### Stage 0. Plan the editions

Decide with the user:
- **Formats:** eBook, paperback, hardcover. Each format is a separate KDP edition and, if using your own ISBNs, needs its own ISBN (the eBook may not need one).
- **Trim size:** 6 x 9 in is the most common US non-fiction size. Confirm page-count limits for the chosen trim, ink and paper in KDP's trim size table.
- **Interior:** black ink on white paper (usual for non-fiction with diagrams) or cream (usual for fiction). Colour interiors cost much more per copy. Choose paper before the cover is designed, because it changes the spine width.
- **Release plan:** publish immediately or set up an eBook pre-order; decide whether to enrol the eBook in KDP Select (see Stage 7).
- **Imprint name:** if the user wants their own imprint (for example a trading name or company), settle it now, because it goes on the ISBN record and the copyright page.

Gate: formats, trim, paper and imprint agreed.

### Stage 1. Finalise the manuscript

- Content edit, copyedit and proofread complete. For non-fiction, check all cross-references, figure and table numbers, citations and that every promised appendix or template exists.
- Front matter: half title (optional), title page, copyright page, dedication (optional), contents, foreword/preface (optional). Back matter: acknowledgements, notes, bibliography, appendices, index (optional for print, usually omitted in eBook), about the author, call to action.
- Permissions: confirm rights for quoted material beyond fair dealing, images, diagrams and epigraphs.
- **AI disclosure:** KDP requires disclosure of AI-generated text, images or translations, but not AI-assisted content (where the author wrote it and AI was used to edit, refine or check). Help the user classify each element honestly, including cover art and interior images. If an AI tool created an image used in the book, that is AI-generated even if edited afterwards.

Gate: locked manuscript, final page count known for print.

### Stage 2. ISBNs, copyright and Australian registrations

- **ISBNs:** in Australia the only official agency is Thorpe-Bowker (myidentifiers.com.au). Buy a block if more than one format or future books are likely. Check current prices on the site. A free KDP-assigned ISBN is available for print, but it lists KDP as the publisher and can only be used on KDP. Recommend the user's own ISBNs if they want an imprint or wider distribution.
- Assign one ISBN per print format; record which ISBN goes with which edition. Do not buy a barcode: KDP adds one to the back cover if the user leaves the barcode area clear.
- **Copyright page:** copyright notice with year and author, moral rights assertion (common in Australia), ISBN per edition, imprint, edition number, disclaimer for professional or business advice books, and a catalogue record line if obtained.
- **Prepublication Data Service (optional):** the National Library of Australia's PDS lets the user register details before publication so libraries can find the book. It does not replace legal deposit.

Gate: ISBNs assigned and copyright page drafted.

### Stage 3. Print interior (paperback and hardcover)

Use the docx skill for Word files, or set up the PDF directly.
- Page size = trim size. If anything bleeds to the edge, page size = trim + 0.125 in wide and + 0.25 in high, and the file must be a PDF.
- Margins: mirror margins, with the inside (gutter) margin set from the final page count (table below). Outside, top and bottom at least 0.25 in (0.375 in with bleed). Minimums are not good design: for a 6 x 9 non-fiction book, about 0.75 in outside and 0.75 to 1 in top and bottom reads better.
- Headers, footers and page numbers must sit inside the margins.
- Chapters start on a right-hand (recto) page; insert blank pages as needed. Front matter page numbers are roman or absent.
- Fonts embedded, minimum 7 pt. Images at least 300 DPI.
- Single pages, not spreads. No crop marks, comments, annotations, bookmarks, placeholder text or hidden objects.
- Recompute the gutter and spine whenever the page count changes. KDP rounds the page count up to an even number.

Gate: print-ready PDF passes KDP's Print Previewer with no errors.

### Stage 4. Kindle eBook

- Reflowable layout for text-heavy books. Accepted manuscript formats include DOCX, EPUB and KPF (made with Kindle Create). EPUB must meet the Kindle Publishing Guidelines.
- Use real heading styles so the navigation contents work; include a linked HTML contents page.
- Remove print-only elements: page numbers, running heads, blank verso pages, "see page X" references (replace with links or chapter references).
- Diagrams: export at a resolution that stays legible on small screens; test tables, because wide tables break on phones (convert to images or simplify).
- Check the file in Kindle Previewer on phone, tablet and e-reader views before upload.

Gate: clean Kindle Previewer pass on all device types.

### Stage 5. Covers

- **eBook cover:** separate image, ideally 2,560 px high x 1,600 px wide (1.6:1), JPEG or TIFF. Must show title and author; no spine, barcode or back cover. Add a thin grey border if the background is very light.
- **Paperback full-wrap cover:** one PDF, back + spine + front, with 0.125 in bleed on all outer edges. Calculate width and height with the formulas below, using the final page count and chosen paper. Leave the barcode area on the back clear if KDP is adding the barcode. Keep text clear of trim and spine fold lines.
- **Spine text:** only if the spine is wide enough. Check KDP's current minimum page count for spine text before designing it.
- **Hardcover:** case laminate cover with a different template and spine width from the paperback. Use KDP's hardcover cover calculator or template; do not reuse the paperback dimensions.
- KDP's cover template generator gives an exact template for a trim, page count and paper. Recommend the designer starts from it.
- If cover art is AI-generated, it must be disclosed (Stage 1).

Gate: covers built to the final page count and paper, previewed in KDP.

### Stage 6. Metadata

Prepare in a sheet, one column per edition:
- Title and subtitle exactly as on the cover; series (if any); edition number.
- Author and contributors (editor, foreword, illustrator).
- Description: lead with the reader's problem and the book's promise, then what the reader will get, then credibility, then who it is for. KDP allows basic HTML formatting. Check the current character limit.
- Keywords: up to seven keyword slots. Use phrases readers search for, not words already in the title or category names.
- Categories: choose the most specific relevant categories KDP offers for the marketplace. Check the current number allowed.
- Audience, language, publication date, primary marketplace (Amazon.com.au or Amazon.com; most sales usually come through .com).
- Plan A+ Content and an Author Central profile for after publication.

Gate: metadata sheet complete and proofread.

### Stage 7. Rights, pricing and KDP Select

- Territories: worldwide rights unless the user has sold some elsewhere.
- Price each format in each main marketplace (US, UK, AU, CA, EU). Use the royalty formulas below to show the user what they earn per copy at several price points, and flag the print royalty step at the 60% threshold.
- **KDP Select (eBook only):** 90-day exclusivity; the eBook cannot be sold digitally anywhere else (including the author's own site) during the term, but print can be. Enrolled books join Kindle+ (formerly Kindle Unlimited) and earn page-read royalties, and qualify for Countdown Deals and free promotions. Enrolment renews automatically unless turned off, and can be cancelled within three days of starting. Lay out the trade-off; let the user decide.
- Expanded Distribution (paperback only) reaches bookshops and libraries at a lower royalty (40% minus printing). Check KDP's current eligibility rules, including any limits for books that use a free KDP ISBN.

Gate: prices set and royalty per copy agreed.

### Stage 8. Account and tax

- KDP account in the author's legal name, Australian bank account for payments in AUD.
- **Tax interview:** non-US individuals complete it to produce a W-8BEN. Without a treaty claim, KDP withholds US tax at the default 30% on affected royalties. The US-Australia treaty rate for copyright royalties in the IRS treaty table is 5%; KDP shows the rate that applies after the interview. A foreign tax identification number (TFN, or ABN if publishing as a business) is usually requested to claim the treaty rate. W-8BEN forms expire, and the rate reverts to 30% if not renewed.
- **GST:** KDP deducts 10% GST from eBook sales to Australian customers before calculating royalties; Amazon.com.au list prices include GST.
- **ABN, income tax and GST registration:** whether royalties are hobby or business income, and whether the user needs to register for GST, are questions for their accountant. Remind them to keep records of royalties, withholding and expenses.

Gate: tax interview complete and the withholding rate shown matches what the user expects.

### Stage 9. Review and proof

- Upload interior and cover; fix every Print Previewer error.
- Order a printed proof before publishing a print edition and check it physically: margins near the spine, image quality, cover alignment and colour, spine text position, page order, blank pages, typos on the cover.
- Submit. KDP's review usually takes up to 72 hours; check the current timeline page.

Gate: proof approved by the user.

### Stage 10. Launch and after

- Link all formats on one product page (KDP usually matches them automatically; ask KDP support if not).
- Set up Author Central, A+ Content and a launch plan (advance readers, email list, LinkedIn or other channels, Amazon Ads if the user wants them). Review requests must follow Amazon's rules: no paying for reviews, no reviews in exchange for free copies conditional on a positive review.
- **Legal deposit (Australia):** an Australian self-publisher must deposit the book with the National Library of Australia, even when published through an overseas platform like KDP. If the book exists in print and electronic form, the NLA prefers the electronic copy through National edeposit (NED), which also satisfies most state and territory library obligations. Check the user's state library for any extra requirement.
- Consider registering for the Australian Lending Rights schemes (PLR and ELR) for library lending payments; check eligibility.
- **Updates:** small corrections can usually be republished without a new ISBN. A substantially revised edition, a new trim size or a format change needs a new ISBN. Check KDP's book update rules first.

## Calculators

Run these in code with the user's values.

```python
# Paperback spine and full-wrap cover (inches)
PER_PAGE = {"white": 0.002252, "cream": 0.0025, "groundwood": 0.00235,
            "standard_colour": 0.002252, "premium_colour": 0.002347}
BLEED = 0.125

def spine(pages, paper):
    return pages * PER_PAGE[paper]

def cover_size(trim_w, trim_h, pages, paper):
    s = spine(pages, paper)
    width = BLEED + trim_w + s + trim_w + BLEED
    height = BLEED + trim_h + BLEED
    return round(s, 3), round(width, 3), round(height, 3)

# Minimum inside (gutter) margin by page count (inches)
def min_gutter(pages):
    for limit, g in [(150, 0.375), (300, 0.5), (500, 0.625), (700, 0.75), (828, 0.875)]:
        if pages <= limit:
            return g
    raise ValueError("Above KDP maximum page count")

# Royalty per copy (check thresholds, rates and delivery fee live first)
def print_royalty(list_price, printing_cost, threshold):
    rate = 0.60 if list_price >= threshold else 0.50
    return round(list_price * rate - printing_cost, 2)

def ebook_royalty_70(list_price_ex_vat, file_mb, delivery_per_mb):
    return round(0.70 * (list_price_ex_vat - file_mb * delivery_per_mb), 2)
```

Example: a 300-page 6 x 9 in paperback on white paper has a spine of 300 x 0.002252 = 0.676 in and a cover of 12.926 x 9.25 in. Convert to pixels at 300 DPI for the designer (multiply inches by 300).

Printing cost depends on marketplace, page count, ink and trim. Get it from KDP's printing cost calculator or the pricing page during setup; never guess it.

## Reference facts (checked 27 December 2026; re-verify before use)

| Topic | Fact | Where to re-check |
| --- | --- | --- |
| Bleed | 0.125 in on top, bottom and outside; bleed interiors must be PDF; page size trim + 0.125 in wide, + 0.25 in high | KDP Help: Set Trim Size, Bleed, and Margins; Paperback Submission Guidelines |
| Gutter | 24 to 150 pages 0.375 in; 151 to 300 0.5 in; 301 to 500 0.625 in; 501 to 700 0.75 in; 701 to 828 0.875 in | Same page |
| Other margins | At least 0.25 in without bleed, 0.375 in with bleed | Same page |
| Page count | Minimum 24 pages for paperback; maximum depends on trim, ink and paper; rounded up to even. Hardcover minimum is higher (75 pages on the trims checked) | KDP trim size table |
| Interior files | No crop marks, comments, bookmarks, annotations, placeholder text or metadata; images 300 DPI; fonts embedded; minimum font 7 pt | Paperback Submission Guidelines |
| Spine per page | White 0.002252 in; cream 0.0025 in; groundwood 0.00235 in; standard colour 0.002252 in; premium colour 0.002347 in | Create a Paperback Cover |
| Cover size | Width = bleed + back + spine + front + bleed; height = bleed + trim height + bleed | Create a Paperback Cover |
| eBook cover | Ideal 2,560 x 1,600 px (height x width), 1.6:1, JPEG or TIFF | eBook cover image criteria |
| eBook files | DOCX, EPUB, KPF (Kindle Create) recommended; validate with Kindle Previewer | Supported eBook formats |
| Print royalty | 60% of list price minus printing cost at or above the threshold (US 9.99 dollars; AU 13.99 dollars), 50% below; Expanded Distribution 40% | KDP Paperback Royalty page |
| eBook royalty | 70% option for US list prices 2.99 to 12.99 dollars (widened in 2026), minus delivery fee per MB; otherwise 35% | KDP eBook Royalties; KDP Help announcements |
| KDP Select | Free 90-day eBook exclusivity; books join Kindle+ (renamed from Kindle Unlimited); auto-renews; cancel within 3 days of start | KDP Select help pages |
| AI disclosure | Disclose AI-generated text, images, translations; AI-assisted editing need not be disclosed | KDP Content Guidelines |
| Tax | Default US withholding 30%; US-Australia treaty rate for copyright royalties 5% per IRS table; W-8BEN expires | KDP Tax Information; IRS tax treaty tables |
| GST | 10% GST deducted from eBook sales to Australian customers before royalty | KDP GST help page |
| ISBN (AU) | Thorpe-Bowker is the only official Australian agency (myidentifiers.com.au) | myidentifiers.com.au; NLA ISBN page |
| Legal deposit | Applies to Australian self-publishers using overseas platforms; electronic deposit via National edeposit preferred | NLA legal deposit pages |

## Common rejection causes to check before every upload

- Spine width built for the wrong paper or an old page count.
- Gutter too small after the page count grew.
- Page numbers or headers outside the margins.
- Text or barcode area too close to trim or spine fold.
- Images under 300 DPI or fonts not embedded.
- Title, subtitle or author name on the cover not matching the metadata exactly.
- Placeholder text, comments or tracked changes left in the file.
- Keywords or description that mention other authors, prices, promotions or claims such as "bestseller".