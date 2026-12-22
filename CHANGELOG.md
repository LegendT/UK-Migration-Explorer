# Changelog

Data updates and methodology changes. Every change to a published figure belongs here,
with the reason and the source. This file doubles as the data changelog required before
launch (foundation document, section 17).

Dates are the date of the change to this repository, not the publication date of the
underlying statistics. Each figure carries its own `published_date` and `retrieved_date`.

## Unreleased

### India's share of immigration moved to the Migration Observatory's December edition, 22 December 2026

**A reserve record, on no page.** `migration/largest-nationality-for-immigration-india` moves from
16% (year ending June 2025, edition of 18 December 2025) to 17% (year ending June 2026, edition of
15 December 2026), quoted in `data/evidence/migration-observatory-net-migration-2026-12.json`. The
briefing's sentence names no period. ONS long-term international migration for the year ending
June 2026 gives 123,000 Indian immigrants of 738,000, 16.7%, which confirms both the figure and
the period. The record's study visa clause came from the older edition, was not re-read, and is
dropped.

### UK population moved to mid-2025, 22 December 2026

**A new edition, read 82 days after it was published.** ONS, Population estimates for the UK:
mid-2025, published 1 October 2026. `population/total-uk-population` now holds mid-2025,
69,483,900, quoted from Table 1 in `data/evidence/ons-population-mid-2025.json`.

| Figure | Was | Now |
| --- | --- | --- |
| Total UK population | 69,281,400, mid-2024 first estimate | 69,483,900, mid-2025 |
| Total UK population, mid-2024 (new record) | none | 69,256,300, mid-2024 as revised |

**The born-abroad share keeps a mid-2024 denominator.** The 18.9% for mid-2024 divides a mid-2024
count, so it now divides by the revised mid-2024 population, a new record quoted from the same
release. The share is 18.94% on the revised figure and was 18.93% on the first: 18.9% either way.
The claim check on the born-abroad share shows the revised figure. The share's own edition is
unchanged.

### Five census-based records moved to the Migration Observatory's new overview, 22 December 2026

**A new edition, read 102 days after it was published.** The Migration Observatory re-issued
Migrants in the UK: an overview on 11 September 2026, the date the page prints. Nothing watches
this source, and the five records citing it still named the edition of 9 August 2024. Each now
cites the new edition, every quote in
`data/evidence/migration-observatory-migrants-in-the-uk.json` is taken from it, and all five
describe the same 2021/22 Census measures as before.

| Figure | Was | Now |
| --- | --- | --- |
| Non-British (foreign-citizen) share of UK population | 10% | 9.6% |
| Foreign-born share of total UK population | 16% | 16%, quoted from a different sentence |
| India's share of the foreign-born population | 9% | 9% |
| Share of foreign-born residents in London and the South East | 47% | 47% |
| Share of London residents born abroad | more than 40% | more than 40% |

**The 9.6% is the same measure, more precisely printed.** The earlier edition rounded the share
of foreign citizens at the 2021/22 Census to 10%. It shows in the glossary.

**The 16% is unchanged, and its quote moved.** The new edition leads with 19% for 2024 and no
longer prints the sentence that gave 16% with a total population of 66.9 million. It states 16%
as the national average beside London's share, and the 10.7 million in a sentence of its own, so
the evidence quotes both. The ONS corroboration in the record's notes, 16.03% summed from table
UK05, is unaffected.

**Notes re-read.** India's record said the top five countries made up 32% of the foreign-born
population; the new edition says around a third, and the note says both.

### Asylum appeals moved to July to September 2026, 22 December 2026

**A new edition, read 12 days after it was published and inside this site's one-month
commitment.** Ministry of Justice, Tribunals statistics quarterly, July to September 2026,
published 10 December 2026, the date taken from `first_published_at`. Every value was read from
the accessible main tables published with it, by script, each located by its row and column
label. The five record values are quoted from their cells in
`data/evidence/hmcts-tribunals-july-to-september-2026.json`, each from the row for asylum,
protection and revocation of protection in quarter 2026/27 Q2, or 2025/26 Q2 for the year-earlier
backlog. The other numbers in the notes and prose below, the waiting times and the chamber-wide
rate, were read from the same file and the bulletin, and no check holds them.

| Figure | Was | Now |
| --- | --- | --- |
| Asylum appeals lodged, table FIA_1 | 11,596, April to June 2026 | 8,557, July to September 2026 |
| Asylum appeals disposed of, table FIA_2 | 8,709, April to June 2026 | 9,590, July to September 2026 |
| Asylum appeal success rate, table FIA_3 | 39%, April to June 2026 | 38%, July to September 2026 |
| Asylum appeals backlog, table FIA_4 | 90,341 at 30 June 2026 | 89,273 at 30 September 2026 |
| Asylum appeals backlog a year earlier, table FIA_4 | 59,925 at 30 June 2025 | 69,670 at 30 September 2025 |

**The appeals backlog fell, and it is no longer a record.** 89,273 is below the 90,341 of 30 June
2026, which remains the largest figure in table FIA_4. It is the first quarterly fall in the
asylum and protection column since April to June 2022, read from every quarter the table holds.
More asylum appeals were disposed of in the quarter than were lodged. The backlog is still well
above its level a year earlier.

**The release did not revise the quarter it replaces.** Lodged, disposed of, determined, the 39%
rate and the 30 June 2026 backlog are all as this site held them. In this edition the percentage
cells of FIA_2 and FIA_3 hold unrounded shares for the new quarter and display as whole
percentages; the evidence quotes give both.

**Record notes were re-read against the release.** The backlog note no longer calls the figure a
record high and says when that stopped being true. The mean time to clear an asylum or protection
appeal moved from 72 to 71 weeks, table T_3, and the chamber-wide figure the bulletin headlines
from 65 to 61 weeks. The chamber-wide allowed rate is 37%. The receipts peak, 17,822 in October to
December 2025, was re-checked against all 78 quarters in table FIA_1 and still holds.

**Page prose was edited at every site that named the old period or called the backlog a record**,
on the precedent of the 3 November 2026 update: the asylum page, the glossary, the period table on
`/sources-and-method/`, the home page card, and five claim pages. Where a page said the appeals
queue was at a record high it now says the queue is just below the record it reached three months
earlier. The sentence on the asylum page that said the appeal queue grows now says it fell a little
in the quarter while staying far above its level a year earlier. Both asylum queues are now
counted at 30 September 2026, so the sentences that gave them different dates give one. No verdict
and no short answer was changed. **These wording changes are the owner's to confirm**; each keeps
the sentence true and none was reviewed by a second reader.

**Not established**: that the provisional July to September figures will stand, or that the
sentences on the claim pages still say what the owner wants them to say now that the queue has
turned.

### The adult social care record moves to the 2026 report, 22 December 2026

**35% for 2025-26**, replacing 31% for 2024-25, for non-British nationals as a share of the local
authority and independent sector adult social care workforce in England. Skills for Care published
The state of the adult social care sector and workforce in England 2026 on 14 October 2026, the
date taken from the report's own page, and the record was a release behind. No publisher's route is
watched for this source, so nothing reported it; it was found by a hand check of the sources the
release check does not watch.

The figure is still this site's subtraction. Quoted: "The proportion of workers with a British
nationality in the local authority and independent sectors decreased from 69% in 2024/25 to 65% in
2025/26." 100 minus 65 is 35. The same sentence reprints the 69% the old figure was built on.
Evidence in `data/evidence/skills-for-care-state-of-the-sector-2026.json`. The record is
unpublished reserve, so no page changes.

### One typed share on a claim page, corrected, 22 December 2026

**No record moved.** The claim that everyone in asylum accommodation arrived recently said hotels
held around 17% of everyone supported. That was true at 30 June 2026 and went stale when the
2 December 2026 update moved both figures: 13,185 of 93,453 at 30 September 2026 is around 14%,
which is what the asylum page computes from the same two records. The entry of 3 November 2026
warned that this sentence is typed rather than computed and would need re-reading at the next
Home Office release.

### Both EMP06 employment rates move to the November 2026 edition, 2 December 2026

**75.0% for Jul-Sep 2026**, replacing 74.6% for Apr-Jun 2026, for the UK-born employment rate
aged 16 to 64. And **81.0% for Jul-Sep 2026**, replacing 80.9% for Apr-Jun 2026, for the
EU-born rate on the same base. Both moved because ONS published a new edition of EMP06 on 17
November 2026, and both records were read against it on 2 December 2026. Both stay
`calculated`, because each is the published figure rounded to one decimal place.

Source: ONS, EMP06: Employment by country of birth and nationality, November 2026 edition,
taken from the dataset page's Current edition link, sheet "Country of birth rates", read by row
and column label with xlrd. Evidence in `data/evidence/ons-emp06-2026-11.json`, generated from
the workbook by script rather than typed.

- **The UK-born rate.** Quoted: "Table EMP06: Employment rates by country of birth: People aged
  16 to 64 (not seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "UK"
  (dataset identifier code LFM6), row "Jul-Sep 2026": 75.03827915221302."
- **The EU-born rate.** Quoted: "Table EMP06: Employment rates by country of birth: People aged
  16 to 64 (not seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "Total
  EU (EU27)2" (dataset identifier code EQ4Y), row "Jul-Sep 2026": 81.01965193797929. The sheet
  prints this column 2 times, under different groupings and the one dataset identifier code,
  each carrying the same value."
- **The non-EU rate the UK-born note states as a comparison**, not an input to the rounding.
  Quoted: "Table EMP06: Employment rates by country of birth: People aged 16 to 64 (not
  seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "Total non-EU"
  (dataset identifier code EQ52), row "Jul-Sep 2026": 75.5505488213813."

**The definitions did not change.** The text of the November workbook's Note sheet,
Introduction sheet and every label and footnote on the rates sheet was diffed against the
August edition, and the only difference is the publication dates. The Apr-Jun 2026 values the
records previously held are printed unrevised in the new edition.

**The record notes were re-read and five claims moved with the edition.** The quoted values and
quarter; the edition named as stating "These are official statistics"; the UK-born note's comparison with the non-EU rate, which still sits above the UK-born
rate; the EU-born note's count of quarters, now 119, with the EU-born rate above both others in
every quarter from Jan-Mar 2006, recomputed over the new sheet; and the list of edition files
that answer at their /current/ address, now November, August, May and February 2026, each
probed with a 200, against a month with no edition that returns 404.

**One catalogue line was stale and is corrected.** The EMP06 entry in `data/sources.json` still
said "official statistics in development" after the August update had found the workbook
stating "These are official statistics". It now reads "Quarterly (latest: July to September
2026; official statistics)", in the form the other quarterly entries use. It renders in the
Sources table on `/sources-and-method/`, so that page's text changes.

**Nothing else a reader sees changed.** Neither record reaches a page, so no page prose, footer
or card moved. `fiscal.json`'s `lastUpdated` moves to 2 December 2026.

### ONS long-term international migration moved to the November 2026 edition, 2 December 2026

**A new edition, read six days after it was published.** ONS, Long-term international migration,
provisional: year ending June 2026, published 26 November 2026. Every value was read from the
publication spreadsheet that accompanies it, Tables 1 and 4b, by a script that asserts the row
and column label of each cell it reads, and each is quoted in
`data/evidence/ons-ltim-year-ending-june-2026.json`.

**The periods did not move.** The edition leads with the year ending June 2026. The two ONS series
this site charts are calendar-year, and nine records are tied to points on them, so every ONS flow
record stays on the year ending December it already covered and takes this edition's estimate for
that period. The year ending June 2026 estimates are not held here.

**ONS revised the year ending December 2025, and eleven records moved with it.** Table 5 of the
spreadsheet states the revision: the first estimates, published in May 2026 with no travel data,
were replaced by estimates using six months of it. ONS marks the period provisional and revised.

| Figure, year ending December 2025 | Was, May 2026 edition | Now, November 2026 edition |
| --- | --- | --- |
| Net migration, Table 1 | 171,000 | 167,000 |
| Total long-term immigration, Table 1 | 813,000 | 839,000 |
| Total long-term emigration, Table 1 | 642,000 | 672,000 |
| Non-EU+ long-term immigration, Table 1 | 627,000 | 636,000 |
| Study-related immigration, Table 4b | 294,000 | 299,000 |
| Study-related, main applicants, Table 4b | 277,000 | 281,000 |
| Study-related, dependants, Table 4b | 17,000 | 18,000 |
| Work-related immigration, Table 4b | 146,000 | 159,000 |
| Work-related, main applicants, Table 4b | 71,000 | 72,000 |
| Work-related, dependants, Table 4b | 74,000 | 87,000 |
| Asylum applicants as a share of all long-term immigration, calculated | 10.8% | 10.5% |

The share is this site's own division, 88,000 over 839,000, which is 10.49%. Its numerator did not
move; the fall is the revision to total immigration. Across the rounding of both inputs it runs
from 10.42% to 10.55%, so the last digit is less secure than it was.

**Ten records were re-read against the new edition and held their values.** Net migration,
immigration and emigration for the years ending December 2023 and 2024; the two highest
twelve-month estimates, both in the year ending March 2023; work-related immigration for the year
ending December 2024; and asylum-related immigration for the year ending December 2025, at 88,000.
Each now cites the new edition and has an evidence entry quoting its cell. The two maxima were
re-derived rather than carried forward: each is the largest of the 57 year-ending periods in
Table 1 and no other period equals it.

**Both series were replaced whole, not appended to.** Net migration, immigration and emigration,
fourteen year-ending-December points each, every point read from this edition. Only the 2025 point
of each differs from the May 2026 edition. The 2024 points no longer carry ONS's revised marker.
The 2025 points are marked both provisional and revised by ONS and are recorded here as
provisional, because the field that holds the marker takes one value. The discontinued series
frozen at its 2020 vintage was not touched.

**Records that cited the bulletin now cite the spreadsheet.** The bulletin for this edition prints
no year-ending-December estimate, so a record pointing at it would cite a page that does not
contain its figure. The two maxima cite the spreadsheet too, as the other nineteen records do, and
the bulletin sentence that calls each one a peak is quoted beside its cell in the evidence file.

**What the notes assert beyond a record's own value is quoted as well**, under
`supporting_quotes` in the same file: the Table 5 rows giving the May 2026 estimate, the November
2026 estimate and the revision; every net migration estimate in Table 1 from the year ending
March 2021 onwards, which is what "lowest since" rests on; and the emigration maximum, 691,000 in
the year ending March 2025. No check reads those quotes. They were lifted by the same script, with
the comparisons asserted.

**`data/sources.json` was opened and held.** Its entry for this publisher names no edition, so
nothing in it moved.

**Record notes were re-read against the release, and these stopped being true.** Total immigration
is down 17% on the year before, not 20%, and non-EU+ nationals are about 76% of it, not 77%.
Work-related immigration is 25% of non-EU+ immigration, not 23%, and humanitarian routes about 5%,
not 6%. The three nationality groups no longer sum exactly to the immigration total: they come to
838,000 against a published 839,000, which is rounding. The work main applicant and dependant
figures now do sum exactly to their total, where they fell one thousand short before. Notes that
said a year ending December 2024 figure was revised "in this release" now say which release.

**The fall in work-related immigration is no longer a figure ONS states.** The May 2026 bulletin
gave it as 47%, computed on unrounded figures. The later end has since been revised from 146,000
to 159,000, and the bulletin for this edition compares years ending June. On the two rounded
records, 159,000 against 272,000, the fall is 41.5%. `/migration/` and the home page card now say
about two-fifths, and `/migration/` says it is this site's arithmetic from the two rounded figures.
The May 2026 bulletin also called that fall "the main reason for the continued fall in net
migration". `/migration/` used to attribute that view to ONS in the present tense, as the largest
single contributor; it now dates the sentence to the May 2026 bulletin and uses ONS's words.

**Page prose was edited in this update, which the procedure does not normally allow.** The
owner's brief for this update overrode step 6 of `docs/UPDATING-DATA.md`, which leaves every page
alone, for sentences where a number or an edition name had become wrong. On `/migration/`, the
source lines of all three charts, the humanitarian share and the fall in work-related immigration.
On the claim that most immigration is asylum seekers, the non-EU+ share, the work share and the
humanitarian share. The source notes of three claim pages, and the source line of the reasons
chart, now say the figures come from the year ending June 2026 edition and are its estimates for
the year ending December 2025. The period table on `/sources-and-method/` was read and not
changed, because the period it gives for these measures is still the one the site holds.

**The home page card changed in three places.** It says work-related immigration fell by about
two-fifths, where it said nearly half. It no longer says "ONS says this level was last seen when
the new immigration system was introduced in early 2021", which was the May 2026 bulletin speaking
of 171,000; it says the estimate is the lowest in Table 1 since the year ending March 2021,
counting the periods up to December 2025. And it no longer calls the year ending December 2024
figure revised, because this edition does not mark that period as revised. The record's period
label lost "(updated estimate)" for the same reason.

**The calculated share stays at one decimal place**, on the owner's decision. Its note records
that the last digit is not secure and that the displayed precision is his to revisit.

**Three foreign-born population records were not updated.** The spreadsheet for this edition has
no Table 9, the table their figures were read from, and its bulletin does not give them. They
still cite the May 2026 edition, and the release check will go on reporting them as behind.

**Not established**: the points between the two ends of each series, which no check reads, though
the script wrote each from its own cell; that the provisional estimates will stand; and that the
sentences around these figures are still true where they state a cause or attribute a view to
ONS, which is the limit this site publishes.

### The data layer moves onto immigration system statistics, year ending September 2026, 2 December 2026

**The Home Office published the year ending September 2026 release at 09:30 on 26 November 2026**,
taken from `first_published_at`. It is one of the three cadenced releases the site promises to
update within one month of. 34 published figures move, 5 unpublished reserve records move with them,
6 were re-read and hold, 1 is held on the previous edition and described below, and both Home Office
series are replaced whole under the single-vintage rule with no point revised.

**Source and evidence.** Every value was read from the publisher's own tables or release pages by
script, located by row and column label or by a sentence that occurs exactly once, so a shifted
table throws rather than agreeing. The quotes are in
`data/evidence/ho-immigration-stats-year-ending-september-2026.json`, one entry per figure plus
three series blocks. Where a chapter states a figure and a table prints it, the two were compared
and agree in every case.

**Reconciliations that hold rather than being assumed**: grants plus refusals equals the decisions
total; the four quarters of the Asy_D02 pivot reproduce the year's refusals, withdrawals and grants;
enforced plus voluntary returns equals the stated returns total, and the three voluntary sub-rows
sum to voluntary; the asylum-related enforced and voluntary sub-rows sum to the asylum-related
total; the four family rows sum to family visas; and the four quarters of EUSS_QTR plus the stated
automated grants equal the stated settled status total exactly, which they did not in the edition
before.

| Figure | Was | Now |
| --- | --- | --- |
| `asylum/asylum-applications` | 85,891 | 73,589 |
| `asylum/asylum-claims-from-unaccompanied-children` | 4,275 | 3,921 |
| `asylum/asylum-applications-main-applicants` | 69,848 | 59,828 |
| `asylum/people-granted-protection-or-other-leave-at-initial-decision` | 42,394 | 34,891 |
| `asylum/asylum-backlog-people-awaiting-an-initial-decision` | 40,168 | 40,887 |
| `asylum/asylum-backlog-cases-awaiting-an-initial-decision` | 32,401 | 32,669 |
| `asylum/small-boat-arrivals-latest-year` | 33,374 | 26,581 |
| `asylum/detected-unauthorised-arrivals-latest-year` | 38,086 | 31,077 |
| `asylum/people-in-receipt-of-asylum-support` | 93,293 | 93,453 |
| `asylum/people-in-asylum-hotel-accommodation` | 16,021 | 13,185 |
| `asylum/people-in-asylum-accommodation` | 89,089 | 89,132 |
| `asylum/largest-nationality-claiming-asylum-pakistan` | 10% | 9% |
| `asylum/ukraine-schemes-cumulative-out-of-country-visas-granted` | 290,044 | 294,269 |
| `asylum/hong-kong-bn-visas-cumulative-grants-since-january-2021` | 187,552 | 189,347 |
| `asylum/afghan-resettlement-programme-cumulative-arrivals` | 39,058 | 40,319 |
| `asylum/total-people-resettled-latest-year` | 3,840 | 3,519 |
| `asylum/returns-enforced-plus-voluntary` | 40,605 | 41,121 |
| `asylum/returns-enforced` | 9,669 | 9,464 |
| `asylum/returns-voluntary` | 30,936 | 31,657 |
| `asylum/returns-refused-entry-at-port` | 18,646 | 18,409 |
| `asylum/returns-asylum-related` | 12,568 | 13,039 |
| `asylum/asylum-initial-decisions-total` | 115,872 | 95,927 |
| `asylum/asylum-refusals` | 73,478 | 61,036 |
| `asylum/asylum-withdrawals` | 16,265 | 13,272 |
| `asylum/asylum-administrative-outcomes` | 2,347 | 1,934 |
| `migration/sponsored-study-visas-granted` | 383,455 | 335,801 |
| `migration/work-visas-granted` | 234,841 | 229,637 |
| `migration/health-and-care-worker-visas-granted` | 7,228 | 6,725 |
| `migration/family-visas-granted` | 57,590 | 55,687 |
| `migration/visitor-visas-granted` | 2,185,158 | 2,240,271 |
| `population/british-citizenship-grants` | 245,520 | 265,052 |
| `population/british-citizenship-applications` | 315,224 | 319,759 |
| `population/british-citizenship-applications-previous-year` | 270,254 | 273,505 |
| `population/british-citizenship-grants-previous-year` | 257,070 | 240,239 |
| `population/british-citizenship-grants-by-naturalisation` | 171,435 | 185,536 |
| `population/british-citizenship-grants-by-registration` | 74,085 | 79,516 |
| `population/settlement-grants` | 199,628 | 240,921 |
| `population/eu-settlement-scheme-settled-status-grants` | 336,229 | 302,076 |
| `migration/total-entry-clearance-visas-granted` | 727,487 (non-visitor or transit) | 691,583 (non-visit, a different definition) |

**Re-read and unchanged**, with their citations moved to the new edition:
`asylum/asylum-applications-2025` (101,911), `asylum/asylum-initial-decision-grant-rate` (38%),
`asylum/asylum-backlog-2019` (51,228), `asylum/total-asylum-cases-in-the-casework-system` (224,742),
`asylum/small-boat-arrivals-calendar-year-2025` (41,472), `asylum/small-boat-arrivals-peak`
(45,774). All 48 series points were compared with the new table Asy_00a and none was revised.

**The total of entry clearance visas changed definition, and the record follows the publisher.** The
June edition stated 727,487 non-Visitor or Transit visas; this one states 691,583 non-visit visas,
which leaves out visitor visas only. The record takes the new stated figure, its name and note say
what changed, and the claim page that cites it says so in its text. That transit visas are now
inside the total is read from table Vis_01, whose total less visitor visas alone equals the stated
figure exactly; the Home Office does not say it in words. The two figures are on different
definitions and the fall between them is not a change.

**One record is held on the year ending June 2026 edition.** `asylum/asylum-backlog-peak` (175,457,
June 2023) keeps its value and its citation, because that edition is the last whose release page
states the figure; this edition's chapter says only that the queue is 77% below the peak level in
June 2023. The figure still stands in this edition's data: the rows of the detailed dataset Asy_D03
for 30 June 2023 sum to 175,457, the highest of its 66 quarter-ends. It shows as behind in `npm run
check-releases`, which has no way to mark a record as deliberately held.

**Things that changed shape, not only value.** The Pakistan share rounds to 9% from 10%: 6,737 of
73,589 is 9.15%. The detected-arrivals total stays graded calculated, summed from the four IER_01
cells, although the chapter states the same 31,077 in prose. The June chapter stated its 38,086 in
prose too, so the record's old note, which called the total calculated and not published, was
already wrong about that edition; the note is corrected, and on the owner's word the total stays graded calculated, this site's own sum.
Settlement grants now declare tables Se_01 and Se_02: the total and the refugee row were read from
Se_01, and Se_02 prints the same total. Citizenship grants and applications both rose, where in the
June edition they moved in opposite directions, so the home page card no longer says they do. The
cohort grant-rate range the Home Office states is now 17 to 29 percentage points for claims made
from 2007 to 2020 and 8 to 9 points for 2021 or 2022, and table Asy_04's notes were renumbered. The
work visas note no longer carries a main-applicant and dependant split, which neither the summary
table nor the chapter prints.

**Prose in the data layer that the release falsified, corrected with it**: four home page cards
(asylum claims, asylum support, small boats, citizenship grants), three key caveats in `meta.json`,
the source catalogue's latest-edition line, the envelope notes of the three theme files and the
notes of both series files. The reference-periods table in `content/sources-and-method.md` moves to
year ending September 2026 and 30 September 2026; its appeals row stays at 30 June 2026 because
HMCTS publishes on its own cycle.

**The period pass, on the owner's word the same day.** The build refused the update as first
written: its period check found 20 sentences stating June 2026 beside a figure that now covers
September. Each now names the period its figures cover, on `/asylum/`, `/migration/`, `/returns/`,
`/sources-and-method/`, `/what-the-words-mean/` and five claim pages, and only the period words
changed. Three sentences on `/asylum/` that the build cannot judge were recomputed from the Year
ending September 2025 and 2026 columns of table Asy_00a: refusals are down 19% on the previous year
where the page said up 23%, grants are down 40% where it said down 21%, and the first-decision queue
is down 49% at 30 September 2026 where it said down 56% at 30 June. The three chart source links on
`/asylum/` point at the September table, which the build also requires.

**A second pass, for what the build cannot read.** The period check reads only sentences that say
"year ending", "year to", "quarter to" or a lower-case "as at" with a day. Page prose naming the
June period in any other form was found by search and moved the same way, period words only: claim
front matter, stock dates written "at 30 June 2026", and the hand-written source paragraphs at the
foot of claim pages, which now name the year ending September 2026 edition and its publication date,
26 November 2026.

**Some lines needed more than a period word and were reworded.** Sentences that gave the
first-decision queue and the appeals queue one shared date now give each its own, 30 September 2026
and 30 June 2026, as does the period field of the backlog claim. The hotels claim counted fifteen
months between the end of the spending year and the accommodation count; at 30 September 2026 it is
eighteen. The source paragraphs on two claim pages that also cover the backlog peak now name the
September edition for the current figures and the June edition for the peak.

**One claim page said asylum had not fallen, and claims have been falling since the June edition.**
`/common-claims/falling-net-migration-means-asylum-is-shrinking/` argued that net migration fell while
asylum claims stayed near their record. That holds through calendar year 2025, the second highest
year in the series, and stopped being the whole picture with this edition: 73,589 claims in the year
ending September 2026 is a third fewer than the 109,662 of the year before. Six sentences now say
so: the short answer, the two that introduce the claims figures, the one on why the first-decision
queue fell (most of that fall, not all of it, came while claims were near their record), the closing
line of the section on what shrank, and the sentence on which periods the argument rests on. The
verdict is unchanged: the fall in claims came later than the fall in net migration, the appeals
queue grew, and one series still cannot be read off the other.

**Eight attributed comparisons now carry the publisher's words; the rest do not yet.** For these,
the evidence file holds the sentence or table
cell under a `supporting` key on that figure's entry: the citizenship applications record high, the
first-decision queue's 49% and 77%, the main applicants' fall of 33%, the work visa and settlement
comparisons, the top six nationalities and the two that rose, the detected-arrivals total in prose,
and the Vis_01 total of 2,931,854, visitor visas of 2,240,271 and transit visas of 19,415 behind the
reading that transit visas are now inside the visa total. `npm run check-evidence` does not read
`supporting`; each quote was lifted by script from the fetched table or chapter. The visa claim page
now says the transit reading is this site's, as the record's note does.

### Asylum appeals moved to April to June 2026, 3 November 2026

**A new edition, read 54 days after it was published and 24 days after this site's own one-month
commitment fell due.** Ministry of Justice, Tribunals statistics quarterly, April to June 2026,
published 10 September 2026. Every value was read from the accessible main tables, published on
20 October 2026. The five record values are quoted from their cells in
`data/evidence/hmcts-tribunals-april-to-june-2026.json`, each from the row for asylum, protection
and revocation of protection in quarter 2026/27 Q1, or 2025/26 Q1 for the year-earlier backlog.
The other numbers in the notes and prose below, the revision, the waiting times and the
chamber-wide rate, were read from the same file and the bulletin, and no check holds them.

| Figure | Was | Now |
| --- | --- | --- |
| Asylum appeals lodged, table FIA_1 | 14,748, January to March 2026 | 11,596, April to June 2026 |
| Asylum appeals disposed of, table FIA_2 | 7,799, January to March 2026 | 8,709, April to June 2026 |
| Asylum appeal success rate, table FIA_3 | 40%, January to March 2026 | 39%, April to June 2026 |
| Asylum appeals backlog, table FIA_4 | 87,450 at 31 March 2026 | 90,341 at 30 June 2026 |
| Asylum appeals backlog a year earlier, table FIA_4 | 50,976 at 31 March 2025 | 59,925 at 30 June 2025 |

**The release revised the quarter it replaces**, and the site no longer shows that quarter, so
nothing published moves because of it: lodged went from 14,748 to 14,749 and disposed of from
7,799 to 7,789. The 40% rate and both 31 March backlogs are unchanged.

**Record notes were re-read against the release, and one claim in them had stopped being true.**
The notes said appeals lodged ran at roughly twice disposals. That held for the three quarters to
March 2026 and does not for April to June 2026, at 11,596 against 8,709. The mean time to clear an
asylum or protection appeal moved from 67 to 72 weeks, and the chamber-wide figure the bulletin
headlines from 61 to 65 weeks. The record high and the receipts peak were re-checked against every
quarter in the tables and both still hold.

**Page prose was edited at every site that named the old period**, which the backlog's item 48 set
out in advance: the asylum page, the glossary, the period table on `/sources-and-method/`, and five
claim pages. The sentences that said the two asylum queues are counted at different dates now say
both are at 30 June 2026, from different publishers. The home page card now dates both ends of the
appeals comparison. Because that sentence names two periods, the period check does not read it,
so the next tribunals update has to move both dates by hand.

**Not established**: that the provisional April to June figures will stand. The next edition, due
10 December 2026, will revise them.

### Five sentences that disagreed with the figures beside them, 3 November 2026

**No figure moved.** Each sentence below stated a share, a comparison or a source relationship
that the records it sits beside did not support. Found by a two-model critique of the built site,
each one recomputed from the records or checked against the publisher's table before it changed.

- **The hotel share on `/asylum/` and on the claim that everyone in accommodation arrived
  recently.** It said around 21% of everyone supported. That was true at 31 March 2026, when
  20,885 of 97,519 were in hotels, and went stale when the 27 August 2026 update moved both
  figures: 16,021 of 93,293 is around 17%. The asylum page now computes it from the two records.
  The claim page still types it, because Markdown pages here have no template engine, so it
  goes stale at the next Home Office release unless that update re-reads it.
- **The net migration card on the home page.** It said 171,000 was the lowest annual figure since
  2021, but the calendar-year series on `/migration/` has 2021 at 467,000. It now gives ONS's own
  wording, from the year ending December 2025 bulletin: this level was last seen when the new
  immigration system was introduced in early 2021.
- **The claim that the asylum backlog is one number.** It said the people and cases counts of the
  first-decision queue differ by more than a third, and in one place by about a third. At 30 June
  2026 they are 40,168 and 32,401, which is about a quarter. The conclusion is unchanged, so no
  correction note is carried.
- **The cohort range on `/asylum/`.** It still gave claims made between 2007 and 2020, and a gap
  of 17 to 29 percentage points, from the year ending March 2026 edition. The 27 August 2026 fix
  moved both claim pages to 2007 to 2022 and 8 to 29 and missed this page.
- **The claim that small boat arrivals are the whole asylum system.** It said this site sums the
  year-ending small boat figure. That record was regraded official on 27 August 2026, when table
  IER_01 began printing it, so only the detected unauthorised arrivals total is still summed.
- **The Commons Library entry in the source catalogue.** `/sources-and-method/` listed it as a
  source and, further down, said it sources nothing a reader meets. The entry now says it is
  listed because one figure from it is held in reserve.

### The markup conventions, and the checks that hold five of them, 22 September 2026

**No figure moved and no page's figures changed by this entry.** What a reader sees changed in
shape, not in value: a headline card on the home page is now an `article` with a description
list for its source, published, checked and confidence lines; the period list on the home page,
the short answer and the reviewed, period and source row on a claim page, the claim pills and
the claims-index metadata line are description lists; a correction note is a `div` with
`role="note"` and a heading, so it sits in the page outline; `/returns/` carries the provenance
block the other theme pages carry. The conventions are listed in `README.md` under *Markup
conventions*, swept against the checklist ukpublicfinances.org uses.

**Two changes to the checking apparatus.** `check-build.mjs` now asks five of those conventions
of every built page and probes itself on every run, with the strings it must catch and the ones
it must not: a `.card` is an `article`, a `role="note"` is a `div` opening with a heading, no
`aside`, no list item opening with a bold label and a colon, and the converted label-value blocks
stay description lists. Planted in a built page, an `aside`, a card that is a list item and a
metadata row that is a paragraph were each refused. Its period-sentence check also now reads a
`data-metric` on any element, having matched `span` alone and dropped a card's headline value
from its sentence the moment that value became a paragraph, which failed three cards and would
have passed had the card cited nothing else.

**One change to what a date on a page means to the build.** Every date a template prints now
goes through a `timeTag` filter and carries `datetime`. The three "Checked by us" traces carry
`class="checked"` as well, and the `figure-currency` transform, which dates each page's footer
from the earliest trace on it, reads only those. Before this it read every `<time datetime>`,
which was safe only because the checked traces were the only `time` elements a page carried;
wrapping the home page's review date under that rule would have pulled its footer back from
11 August to 23 July. Probed by the footer date of every built page, unchanged by the change:
nineteen at 11 August 2026 and two at 27 August 2026 before and after. PR #246.

### Four changes to the checking apparatus that went unrecorded, 13 to 19 August 2026

**No figure moved and no page a reader sees changed by this entry.** Backlog item 46. Recorded on
5 September 2026, weeks after the fact, which is the point of the entry: this file records a
check's removal and had not been recording the additions beside it.

**Which of these belong here was the question the item asked, and the answer is not all of them.**
This file's stated scope is data updates and methodology changes. A check that changes what a
figure must carry, or what this site can tell a reader it has verified, is a methodology change. A
change to how a script talks to a network, or to the identity of an issue it opens, is not. Two
were left out on that reasoning and are named at the end so the decision is visible rather than
silent.

**Every series point must carry a `retrieved_date`, 19 August 2026.** `validate-data.mjs` now
refuses a series block whose points do not. The date a figure was last checked against its source
is what `/sources-and-method/` promises a reader for every figure, and a series point could be
published without one.

**The one-month update commitment is measured rather than asserted, 13 August 2026.**
`check-releases.mjs` now reports how long a behind source has been outstanding, measured against
the one calendar month `/sources-and-method/` promises. The same change made
`validate-content.mjs` refuse that page where the publishers its prose names are not exactly those
its derived count is about, because a typed list beside a derived count is two homes for one fact.

**A chart's Source line is compared against the data the chart draws, 19 August 2026.**
`lib/charts.mjs` now throws at build time unless the publication linked under a chart is one the
chart's own data cites. On 11 August 2026 both line charts on `/migration/` linked a page their
plotted series is not in, one of them carrying no figure at all, while the citation block beneath
named the spreadsheet: the two were built from different things and nothing compared them. It
checks rather than derives, on the owner's decision, because a chart may draw from more than one
publication and its line may name any one of them.

**A dashboard card and a chart bar now name the record they draw, 18 August 2026.** Those two
routes rendered a value with no `data-metric` attribute, so the transform that derives each page's
"checked on" date could not see them, and a page whose only figures arrived that way would have
printed no currency line at all.

**Two changes were considered and deliberately not recorded**, and this sentence is the record of
that: `scripts/check-fetch-retry.mjs` gating the retry helper's logic, and keeping a failed fetch
out of the release issue's identity. Neither alters how a figure is derived or verified. Deciding
they differ is a legitimate outcome; deciding it by writing nothing, which is what happened until
now, is not.

### The reader-facing prose, reworked and then corrected, 5 September 2026

**No figure moved. No source, period, date or confidence grade moved. No claim changed direction
or conclusion.** PRs #235, #236, #237 and #238. What changed is voice, then what the change to
voice broke, then three things the pass turned up on its way past. One entry, because it is one
piece of work.

**Twenty-six of the `unslop` skill's thirty-one rules found nothing**, which is what the same pass
found on the UK Public Finances Explorer. There are no em-dashes, no literal curly quotes, no
emoji, no title-case headings and no AI vocabulary in `content/`. The thirty-two curly quotes are
in `data/evidence/` and `data/population.json`, inside verbatim quoted source material in
provenance records that render to no page, so the straight-quotes rule does not reach them.
Fifty-five edits were put to the owner as a numbered list and applied only after he picked them.
PR #235, three commits, 22 files, 139 insertions against 140 deletions.

**A critique found the pass had invented three claims about this project's own machinery or its
sources**, which is the failure worth recording rather than the pass itself. Each was probed, not
argued, and each was fixed inside PR #235.

- `/sources-and-method/` was made to say "the build enforces these rules" of checks
  `npm run build` does not run. Setting a record's `date` outside its own `period_label` leaves
  the build at exit 0 and is caught by `npm test` alone. It now says "Checks enforce these rules".
- `/costs/` was made to say "Neither is printed there as a single number" of the visa fee income
  and the health surcharge. The accounts print the fee income as 3,574,088 thousand and this site
  only rounds it. The old wording's disjunction, rounded **or** summed, was accurate and is back.
- `data/meta.json` lost the sentence "The older framing is out of date", which marks everything
  after it as the superseded description of ONS's series. Without it the caveat told a reader on
  `/sources-and-method/` that ONS publishes one continuous series *including 2020* and, in the next
  sentence, that it "treated 2020 as unpublishable". Restored, reversing an approved edit.

A fourth defect broke a reference rather than inventing a claim: `/returns/` was left opening a
paragraph with "And they do not measure enforcement effort against any total, for the same reason"
after the sentence that reason referred to had been cut.

**And the rule about adverbs had been over-applied, which is the general lesson.** The skill's rule
targets an adverb propping up a weak verb. Applied as a sweep it also removed **heavily**,
**constantly** twice, **routinely**, **regularly**, **materially** and **significant**, which are
claims about how much and how often, on a pass whose one hard rule was that meaning must not
change. All six were put back. Four further edits had removed an actor while claiming to add one:
"Corrections happen in public" is agentless where "are handled" was not, and "We publish this pair"
gave a page carrying "this site" three times its only "we".

**Of the fifty-five approved edits, thirty-five stand as first applied, seven are fully reverted
and thirteen were reworded** keeping the change from passive to active that was the point.

**THREE MORE THINGS THE PASS TURNED UP, CORRECTED SEPARATELY.** Two published pages told
readers the BUILD refuses what only the checks refuse. PR #236, three sentences.
`/sources-and-method/` said a figure missing its source, a date outside its period and four
other defects "will each stop the site being built", and that "the build refuses" an undeclared
frozen figure; `/common-claims/` said a set correcting only one side "would fail the build".
Probed each way, with the break confirmed to fire first: a record `date` outside its own
`period_label`, an undeclared longhand figure in a page, and the claim-direction floor below
its minimum all leave `npm run build` at exit 0 and are caught by `npm test`. **Only the
mechanism was wrong.** `main` requires the `validate` status check with `enforce_admins` on,
and Netlify's build command is `npm test && npm run build`, so every rule those sentences list
does block a merge and a merge is what publishes. They now say the change is stopped from being
published. Three other sentences naming the build are correct and were left: the build does
insert a figure from its record, does confirm that the figures a reader meets are the figures
this site counts as published, and would build a chart summary that describes its data wrongly.

**A claim page named the wrong publication cycle, twice.** PR #237. The visa-grants claim check
said "The Home Office publishes visas on a year ending March" while every visa record it cites is
year ending June 2026. The Home Office publishes quarterly, on a rolling year-ending basis, so the
sentence was wrong about the shape of the cycle as well as the date, and the caution that followed
it pointed at the wrong pair of windows. It now names no period at all, because both windows move
at the next release. Nothing here could have caught it: `check-build.mjs` prints on every run that
a sentence naming two periods is skipped as ordinary, and that one named two.

**And `/sources-and-method/` stopped promising a review the launch had spent.** PR #237. "Before
this site publishes, a human reviews the figures and the claims" was a forward commitment about a
process completed on 11 August 2026, on the page whose subject is how far this site can be trusted.
Cut rather than reworded: the paragraph above it already says a person reads every source and that
merging is a person's decision.

**`/about/`'s strapline no longer reaches for a metaphor it never defined.** PR #238. "astroturf"
appeared exactly once on the site, in the string a reader meets in a search result before opening
the page, and was defined nowhere. It now reads "There is no good reason to trust a site that
corrects other people's figures and will not say who runs it", which borrows the construction
`/style-guide/` opens with. At 145 characters against 156 it also stops truncating part-way through
"what we are not", which could leave a search snippet ending on "what we are".

**What checked it.** `npm test`, `npm run validate`, `npm run build`, `npm run check-build`,
`npm run check-evidence` and `npm run a11y` all pass, the last on 25 of 25 URLs in both
palettes, which is the page count the build printed. Every phrase removed by PR #235's first
commit was grepped out of the built site, the published JSON copies, all 50 title, meta, og and
twitter descriptions and both JSON-LD blocks, each sweep with a control that had to hit and one
that had to miss. The four merges were then read back off `ukmigrationexplorer.org` rather than
off the build, eleven assertions each in the direction that could fail. Nothing here was
established by reading the source.

### Cloudflare Web Analytics, and a claim in this file it falsified, 1 September 2026

**No figure moved and no page a reader sees changed by this entry**, beyond one script element
added to every page's markup.

**The site now carries analytics, which it did not before.** Cloudflare Web Analytics sits in
`content/_includes/base.njk` and renders on all 25 built pages, counted by name rather than by
total. It is cookieless: Cloudflare states that it "does not use any client-side state, such as
cookies or localStorage, to collect usage metrics" and does not fingerprint individuals by IP
address or User Agent string (cloudflare.com/web-analytics/, fetched 1 September 2026). Every
page still works with scripting off, which is what the build-time SVG charts exist to keep true.

**It needed two Content-Security-Policy exceptions and would have failed silently without them.**
The policy in `netlify.toml` was `default-src 'self'` with `script-src 'self'`, so the browser
would have refused the beacon with no error an author or a reader would ever see, the first
symptom being an empty dashboard weeks later. `script-src` now admits
`static.cloudflareinsights.com`, which serves the script, and `connect-src` now admits
`cloudflareinsights.com`, which receives the measurement. `connect-src` had been falling through
to `default-src` and so had to be named before it would allow anything.

**AN OLDER ENTRY IN THIS FILE IS NOW WRONG AND IS DELIBERATELY NOT BEING EDITED.** The `Added,
Eleventy site` entry under `1.0.0, 12 August 2026` ends "Also sets a strict content security
policy; the site loads no external resources at all". That was true on the day it was written and
is false of the site from this change onward. It stays as written, because an entry in a dated log
records what shipped that day, and correcting it in place would leave the log unable to say when
this changed. This entry is where that correction lives. `README.md` was the opposite case and was
edited: it describes the site as it stands rather than as it was, and it said "no client-side
JavaScript anywhere".

**What this does not measure.** Nothing recognises the same reader twice, so candidate 3 of the
foundation document's section 4.2, return visits in the week after a major data release, is still
unreadable. It is unreadable for a new reason, which is the part worth recording: the site now has
measurement, and this measurement cannot answer that question. Reading the dashboard as though it
could would be reading a page-view count as a count of people.

**Not established here.** That the beacon reports anything at all once deployed. That is a claim
about Cloudflare and about the host rather than about this build, and it wants checking in the
dashboard after the first real traffic.

### Two checks on period labels and the periods pages state, 27 August 2026

**No figure moved and no page a reader sees changed by this entry.** Both checks were written
after a critique of the year ending June 2026 update found defects that every existing check had
passed.

**`validate-data.mjs` now asks whether a period label names a real day.** The rule beside it asks
only that the date's YEAR appears in the label, so `"as at 31 June 2026"` satisfied it on five
published records: the substitution that rewrote the month ran before the one that would have
rewritten the day, and nothing looked at the day. It now refuses a label naming a date that does
not exist, and refuses an `as at` label whose day disagrees with the record's own `date`. Probed
in both directions: three impossible or mismatched labels caught, and four legitimate shapes
ignored, including a day range that is not a point in time and an `as at` label with trailing
prose.

**`check-build.mjs` now compares the period a sentence STATES against the periods its cited
figures cover.** Two live sentences stated the year ending March 2026 beside a June 2026 figure,
and both had survived a sweep of `content/` because the phrase wrapped across source lines: one
ended "year ending March" and the next began "2026.". This reads the built page, where the wrap
is gone. It is deliberately narrow, judging only a sentence that states exactly one period, and
it excludes citation blocks, because the edition a citation names is not the period the figure
covers.

**THE SECOND CHECK DID NOT WORK WHEN FIRST WRITTEN, TWICE, AND ONLY PROBING SHOWED IT.** It was
inserted below the line that reports errors and exits, so every problem it found was pushed into
an array nobody read and the build stayed green. Moved above the verdict, it then skipped the
defect it was written for, because it required a sentence to cite exactly one figure and the
sentence carrying that defect cited two. Reading the code said it was correct both times.

**What neither establishes.** Nothing about the verb around a figure, which stays the published
limit: a sentence can name the right period and still describe the data wrongly. And a sentence
naming two periods is skipped as ordinary rather than judged.
### The data layer moves onto immigration system statistics, year ending June 2026, 27 August 2026

**The Home Office published the year ending June 2026 release at 09:30 on 27 August 2026**, taken
from `first_published_at` rather than `public_updated_at`, which is when a page last changed and
has been believed here before. It is one of the three cadenced releases the site promises to
update within one month of. 36 published figures move, 4 unpublished reserve records move with them, 6 hold, and both Home Office series are
replaced whole under the single-vintage rule.

**Source and evidence.** Every value was read from the publisher's own tables or release pages,
located by row AND column label and asserted against the expected figure before anything was
written, so a shifted table throws rather than agreeing. The quotes are in
`data/evidence/ho-immigration-stats-year-ending-june-2026.json`, one entry per figure plus three
series blocks.

**Four reconciliations hold rather than being assumed**: grants plus refusals equals the decisions
total; naturalisation plus registration equals total citizenship grants; the visa total equals the
published total less visitor and transit, and separately equals the four route rows summed; and the
asylum-related enforced and voluntary sub-rows sum to the asylum-related total across two different
workbooks. The two cumulative figures were summed independently from the year columns and each
equals what the publisher states in prose.

| Figure | Was | Now |
| --- | --- | --- |
| `asylum/asylum-applications` | 93,525 | 85,891 |
| `asylum/asylum-initial-decisions-total` | 128,300 | 115,872 |
| `asylum/people-granted-protection-or-other-leave-at-initial-decision` | 48,581 | 42,394 |
| `asylum/asylum-refusals` | 79,719 | 73,478 |
| `asylum/asylum-withdrawals` | 16,901 | 16,265 |
| `asylum/asylum-backlog-people-awaiting-an-initial-decision` | 48,758 | 40,168 |
| `asylum/asylum-backlog-cases-awaiting-an-initial-decision` | 35,744 | 32,401 |
| `asylum/people-in-receipt-of-asylum-support` | 97,519 | 93,293 |
| `asylum/people-in-asylum-hotel-accommodation` | 20,885 | 16,021 |
| `asylum/returns-asylum-related` | 11,918 | 12,568 |
| `asylum/asylum-applications-main-applicants` | 76,714 | 69,848 |
| `asylum/small-boat-arrivals-latest-year` | 39,271 (renamed) | 33,374 |
| `asylum/detected-unauthorised-arrivals-latest-year` | 43,806 (renamed) | 38,086 |
| `asylum/returns-enforced` | 9,723 | 9,669 |
| `asylum/returns-voluntary` | 29,284 | 30,936 |
| `asylum/returns-refused-entry-at-port` | 17,623 | 18,646 |
| `asylum/returns-enforced-plus-voluntary` | 39,007 | 40,605 |
| `population/british-citizenship-grants` | 236,512 | 245,520 |
| `population/british-citizenship-applications` | 312,063 | 315,224 |
| `population/british-citizenship-grants-by-naturalisation` | 165,429 | 171,435 |
| `population/british-citizenship-grants-by-registration` | 71,083 | 74,085 |
| `population/british-citizenship-grants-previous-year` | 269,178 | 257,070 |
| `population/british-citizenship-applications-previous-year` | 263,440 | 270,254 |
| `population/settlement-grants` | 152,306 | 199,628 |
| `migration/work-visas-granted` | 252,775 | 234,841 |
| `migration/sponsored-study-visas-granted` | 409,954 | 383,455 |
| `migration/family-visas-granted` | 62,470 | 57,590 |
| `migration/visitor-visas-granted` | 2,241,997 | 2,185,158 |
| `migration/total-entry-clearance-visas-granted` | 778,625 | 727,487 |
| `asylum/asylum-administrative-outcomes` | 5,931 | 2,347 |
| `asylum/asylum-claims-from-unaccompanied-children` | 3,627 | 4,275 |
| `asylum/ukraine-schemes-cumulative-out-of-country-visas-granted` | 286,143 | 290,044 |
| `asylum/hong-kong-bn-visas-cumulative-grants-since-january-2021` | 186,319 | 187,552 |
| `asylum/afghan-resettlement-programme-cumulative-arrivals` | 38,617 | 39,058 |
| `asylum/total-people-resettled-latest-year` | 4,894 | 3,840 |
| `population/eu-settlement-scheme-settled-status-grants` | 370,535 | 336,229 |
| `migration/health-and-care-worker-visas-granted` | 10,509 | 7,228 |
| `asylum/asylum-initial-decision-grant-rate` | 39 | 38 |
| `asylum/people-in-asylum-accommodation` | 93,653 | 89,089 |
| `asylum/asylum-applications-2025` | 100,625 | 101,911 |

**Six figures were re-read and held**: the June 2023 backlog peak of 175,457, which the Home Office
restates in its own words; the casework-system total of 224,742, which the release still calls the
latest available; the 2022 small boats peak of 45,774, re-derived as the unique maximum across the
whole row rather than carried forward; the calendar-2025 small boats total; the 2019 backlog point;
and Pakistan's 10% share, where the underlying arithmetic moved from 9,438 of 93,525 to 8,305 of
85,891 and still rounds to 10. Their citations moved to this edition even though their values did
not, because a record left on the old edition reads as behind for ever.

**Two record ids were renamed.** `small-boat-arrivals-year-ending-march-2026` and
`detected-unauthorised-arrivals-year-ending-march-2026` carried a period this release made false.
They are now `-latest-year`; the period lives in `period_label` and `date`, where the contract puts
it. Their March evidence entries keep the old refs as history.

**One grade changed, because the source changed shape.** `small-boat-arrivals` was `calculated`
only because table IER_01 had no year-ending column and the figure had to be summed from IER_02a's
monthly cells. This edition prints a Year ending June 2026 column, so the Home Office states the
figure and the derivation is retired. Nothing was wrong before.

**Three things a reader should not misread.** Administrative outcomes fall from 5,931 to 2,347
because a 2025 Q2 spike of 3,807, mostly 3,131 voided cases, leaves the twelve-month window: that
is the window and not a trend. The publisher has revised the older quarters, so the four that
produced 5,931 now print 5,807. And the EU Settlement Scheme settled-status figure no longer
reconciles exactly against table EUSS_QTR as it did last edition: settled conclusions of 258,205
plus the 78,210 automated grants the release states give 336,415, which is 186 more than the
published 336,229.

**Page prose moved with the figures**, 60 asserted edits across 16 files, wherever a sentence named
a period beside a token that now renders a June 2026 figure. Six references to HMCTS appeals
figures are deliberately untouched, because that publisher is on a different cycle and did not move.

**What this release splits, and the three sentences it corrects.** It splits what used to be a
single date: asylum support and the first-decision queue are now at 30 June 2026, while the appeals
queue is still at 31 March 2026 because HMCTS publishes on its own cycle. Three sentences treated
them as one date, on `/sources-and-method/` and on two claim pages. No substitution reached them,
which is why they were left when the other 60 period edits were applied: each needed a sentence
rather than a date. All three are corrected here.

**That correction has a known expiry, and it is stated rather than left to be discovered.** The
Ministry of Justice publishes tribunals statistics for April to June 2026 on 10 September 2026,
taken from GOV.UK's own statistics announcement. That release moves the appeals figures to
30 June 2026 and puts the two queues back on one date, so all three sentences go false again in the
opposite direction on the day it lands. The period check added the same day catches the figures
beside them; it cannot catch the prose, which stays a published limit.

### The release check waits when a publisher says later, 21 August 2026

**No figure moved and no page a reader sees changed by this entry.** It records what
`scripts/check-releases.mjs` now does when a publisher refuses it, and when that refusal becomes
a job for a person.

**Every ONS refusal this project has had is a rate limit on the runner's address, and the release
check pays for the step before it.** `check-sources.mjs` asks ONS for 55 URLs six at a time and
the release check runs one second later asking for two more. Measured on run 32461238890, which
opened issue #221: the source check logged a 429 from ONS at 08:03:39 and both of the release
check's ONS fetches were refused at 08:03:40. **The limit is marginal rather than absolute**, which
is why waiting works at all: on 19 August the source check took two 429s and the release check
passed two seconds later, same runner, same host.

**A browser user-agent is not the fix and was measured not to be.** `check-sources.mjs` already
sends the full header set and is the step that drew the first 429, and its own comment records
obr.uk answering a laptop and refusing the runner. An address-reputation limit is not something a
header reaches, so the fetch waits instead of dressing up as a browser.

The fetch moved to `lib/fetch-retry.mjs` and retries 429 and 503 on a 2s, 5s, 12s backoff,
honouring a delta-seconds `Retry-After` and giving up rather than sleeping through one longer than
the run should wait. A 404 is an answer and is never retried.

**And a refused fetch no longer opens an issue on a push.** The script had said in a comment since
19 August that a source which could not be reached is not a job, while the workflow opened one
anyway. Six of the seven issues this check has ever opened were exactly that, #107, #182, #207,
#211, #218 and #221, against #210, which named real work. It still raises on the crons, which is
what keeps a refusal that PERSISTS visible: the promise is one month from a release, and a refusal
outliving it is how a missed promise would go unseen.

**Not established: that the retry clears a real ONS 429.** That refusal is address-based and cannot
be reproduced off the runner, which is why the issue guard exists rather than the wait being
trusted alone. Neither half has met a live refusal since.

PR #222.

### Two guards on the checking apparatus, 21 August 2026

**No figure moved and no page a reader sees changed by this entry.** Both are checks on the
checking, added because the day produced two defects that nothing would have caught.

**The retry above is now held by a check rather than by a comment.**
`scripts/check-fetch-retry.mjs` asserts `lib/fetch-retry.mjs` in both directions with no network
and no waiting: that 429 and 503 are retried on the declared backoff and give up saying how many
times they were refused, and **that a 404, a 500 and a thrown error are answered once and never
waited on**. That second half is the one no reading establishes, and getting it wrong would spend
four requests learning what one already said, on the budget the next source needs. Probed rather
than trusted: adding 404 to the retried set turns four of its assertions red and reversing that
edit returns them to green. PR #225.

**And `README.md`'s two lists are now held against the directories they describe.**
`check-pipeline.mjs` already stopped a check script running nowhere; nothing stopped the README
describing a set of checks that is not the set that exists. On 21 August that happened twice, a
ninth check script added with no row in the checking-apparatus table and `lib/fetch-retry.mjs`
added with no line in the layout block, both found by reading rather than by anything failing. Both
lists are now compared in both directions, so a file with no entry and an entry with no file each
fail. Probed in five directions, the fifth being the block renamed away, because a pattern matching
nothing passes forever and reads as green. PR #226.

**What neither covers.** `docs/HANDOFF.md` holds a second copy of the checking-apparatus table and
is deliberately not read, because `docs/` is outside this repository so that nothing in it reads
them. That copy stays hand-maintained.

### The backlog check was removed, 12 August 2026, recorded 21 August 2026

**No figure moved and no page a reader sees changed by this entry.** It records a methodology
change nine days after it happened, and the delay is why it is worth writing at all: until now
this file's only word on `scripts/check-backlog.mjs` was the entry of 3 August below, which says
it "now reads `docs/BACKLOG.md` on every run of `npm run validate` and as its own CI step".
That stopped being true on 12 August. **So the newest thing this file said about that script was
a false thing**, and it said it for nine days.

`docs/` was taken out of the repository on 12 August 2026 (PR #198): it is ignored and untracked
and lives in the working copy alone. `scripts/check-backlog.mjs` went with it, along with its
npm script, its CI step and its entry in the pipeline manifest, and the planning-document rules
came out of `scripts/validate-content.mjs` in the same change.

**What is no longer checked.** Nothing reads `docs/BACKLOG.md` now: not that its backticked paths
exist, not that its cross-references resolve, not that The order is contiguously numbered, not
that every item carries a tag or opens by citing the pull request that closed it, and not that no
item writes a count of this project's own state. Guarding those rules with a directory-exists test
was the alternative and was refused, because a check that passes quietly when its input is absent
is worse than no check.

**Found by reading the documents against the repository on 21 August 2026, not by anything
failing**, which is the shape of it. The check that would have caught a stale reference to
`check-backlog.mjs` was `check-backlog.mjs`. Two things read this file and neither would notice:
`check-build.mjs` reads one sentence of it, the review sign-off's page count, and
`validate-content.mjs` scans it for house style rather than for truth.

### Both EMP06 employment rates move to the August 2026 edition, 18 August 2026

**74.6% for Apr-Jun 2026**, replacing 74.7% for Oct-Dec 2025, for the UK-born employment rate
aged 16 to 64. And **80.9% for Apr-Jun 2026**, replacing 80.4% for Oct-Dec 2025, for the
EU-born rate on the same base. Both moved because ONS published a new edition of EMP06 on
18 August 2026, and both records were read against it the same day. Both stay `calculated`
rather than `official`, because each is the published figure rounded to one decimal place and
a record holds a value and not a precision, so the number ONS prints and the number recorded
here are not the same string.

Source: ONS, EMP06: Employment by country of birth and nationality, August 2026 edition, sheet
"Country of birth rates". Evidence in `data/evidence/ons-emp06-2026-08.json`, which carries the
derivation and the quoted component or components behind each.

- **The UK-born rate.** Quoted: "Table EMP06: Employment rates by country of birth: People aged
  16 to 64 (not seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "UK"
  (dataset identifier code LFM6), row "Apr-Jun 2026": 74.59831093304143."
- **The EU-born rate.** Quoted: "Table EMP06: Employment rates by country of birth: People aged
  16 to 64 (not seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "Total
  EU (EU27)2" (dataset identifier code EQ4Y), row "Apr-Jun 2026": 80.87340649377246. The sheet
  prints this column 2 times, under different groupings and the one dataset identifier code,
  each carrying the same value."
- **The non-EU rate the UK-born note states as a comparison.** It is not an input to the
  rounding, and is carried as a quoted component so that a figure this site states is checkable
  rather than asserted. Quoted: "Table EMP06: Employment rates by country of birth: People aged
  16 to 64 (not seasonally adjusted). United Kingdom (%) not seasonally adjusted. Column "Total
  non-EU" (dataset identifier code EQ52), row "Apr-Jun 2026": 74.79424013005602."

**It is two quarters rather than one, and the entry that scheduled this move named a moving
target.** It said the records were a quarter behind their own source, which was true when it
was written: the re-read of 11 August 2026 recorded that the May 2026 edition already printed
Jan-Mar 2026 beside the Oct-Dec 2025 figures this site held, and nobody opened that edition
here. It named the destination as the quarter the sheet already prints and deferred the move
rather than forecasting its size. The August edition adds Apr-Jun 2026, so moving to the newest
quarter moves them two.

**The citation moved with the figures, from the dataset landing page to the workbook.** The
landing page holds no figure at all, only links, which is the state this project's far-end
trace refuses, and the same reasoning re-pointed the long-term migration records on 11 August
2026. ONS keeps each edition's file at a /current/ address named for its publication month, so
the citation does not rot at the next edition: the August, May and February 2026 files all
answer there today. The paragraph below says what that changed for a reader, which is nothing.

**The Oct-Dec 2025 figures were not revised.** This edition still prints 74.68465773259211 and
80.39374408928576 for that quarter, the values the superseded records held, so nothing here is
a correction to what was published before.

**No reader sees either figure.** Neither record is rendered on any page, by any of the five
routes, so nothing a reader meets changed. That was checked by building the site before and
after and comparing the two directory trees: the only differences are the two data files
themselves and the `dateModified` in the `Dataset` structured-data block on
`/sources-and-method/`, which moves from 2026-08-11 to 2026-08-18. **No page footer moved**, and
none changed its wording: all 21 pages that carry a currency sentence still say the figures were
all checked on 11 August 2026, because the footer takes the earliest date of the records a page
renders and these two reach none.

**The record notes were re-read against the release and one claim was corrected.** They said
ONS labels EMP06 official statistics in development. The August edition states
"These are official statistics", on the workbook's own Note sheet and on the dataset page, and
the notes now say that. Whether ONS relabelled between editions was not established: the archive
lookup for the May page returned 429, which is a refusal rather than an absence.

**One note claim was sharpened from approximate to checked.** The EU-born note said the EU-born
rate has exceeded the UK-born and non-EU rates "since about 2006". Computed over all 118
quarters the sheet publishes, from Jan-Mar 1997, the last quarter in which it did not was
Oct-Dec 2005, so it holds in every quarter from Jan-Mar 2006 and the note now says so.

**Two sentences on `/sources-and-method/` changed with this update, and page prose normally
does not.** The first is required by the runbook rather than optional: that page told a reader
the whole path from notification to a merged update had never been run against a real release,
and merging this is what makes that untrue, so it is retired here rather than left for a later
sweep to find. It is replaced by what actually happened, including the part that was not
exercised: the release check was run by hand on the morning of the release rather than raising
its own issue. The second is a correction found by the monthly check of 18 August 2026: the
same page said the evidence quotations did "not yet cover every figure here", which stopped
being true on 6 August 2026 when the backfill closed. Both sit under a review date moved to 19
August, because changing them is a review of those passages.

**What the checks did not establish.** The arithmetic is a rounding and nothing recomputes it;
`check-evidence` matched the digits in each quote and says in terms that it catches an invented
figure and not a misread one. The sentence in the UK-born note about the gender split is not a
claim this sheet can settle and was not re-checked against any source here.

## 1.0.0, 12 August 2026

Everything below this heading. The site went live on 11 August 2026 and this is the first
version the repository names, so 1.0.0 covers the whole of the work up to it rather than a
release cut from an earlier one. **A later entry belongs under *Unreleased* above, not here**,
because this heading is a claim about what was published on a date and nothing checks it.

### Two Home Office income figures move to the 2025-26 accounts, 10 August 2026

**£2.3 billion for the financial year 2025-26**, replacing £2.6 billion for the financial year
2024-25, for Immigration Health Surcharge revenue. And **£3.6 billion for the financial year
2025-26**, replacing £3 billion for the financial year 2024-25, for Home Office visa and
immigration fee income. Both moved because the department published a new edition of its
accounts, HC 440, and both records were read against it on 10 August 2026. Both are
`calculated` rather than `official`, because each is rounded or summed by this site rather
than printed in the accounts as one number, which is what `/costs/` tells a reader in terms.

Source: Home Office, Annual Report and Accounts 2025-26, HC 440, Note 3 (Income), pages
278-279. Evidence in `data/evidence/ho-ara-2025-26.json`, which carries the derivation and the
quoted component behind each.

- **The surcharge figure fell because one half of it went to nil, not because less was collected.**
  The 2025-26 accounts print the surcharge in the same two places as the year before, and the
  Consolidated Fund half is now nil: 2,318,923 thousand retained by the department and
  nothing payable to the Consolidated Fund, so the total is 2,318,923 thousand, £2.32
  billion, published here as £2.3 billion. In 2024-25 the two halves were 2,420,109 and
  200,769, summing to 2,620,878, which is the £2.6 billion this record carried until 10
  August 2026. The Consolidated Fund half is printed as a dash rather than a zero and so is
  stated here rather than carried as a component, a component being something that can quote
  its own value: "Home Office Annual Report and Accounts 2025-26, HC 440, printed page 279,
  Note 3 Income. Other operating income - payable to Consolidated Fund. Immigration Health
  Surcharge – – 200,769 200,769".
  Quoted: "Home Office Annual Report and Accounts 2025-26, HC 440, printed page 278, Note 3
  Income. Other operating income. Immigration Health Surcharge 2,318,923 2,318,923 2,420,109
  2,420,109"

- **The fee income figure rose, and the whole of its derivation is a rounding.**
  The 2025-26 accounts print 3,574,088 thousand, £3.57 billion, and this site rounds it to
  £3.6 billion. Nothing is summed; the rounding is the whole of the derivation, and it is
  recorded here because a rounded figure appears in no source exactly and so cannot be
  quoted. The Fees and Charges disclosure in the same document prints 3,574,081 for the same
  stream, seven thousand lower; Note 3 is the audited financial statement and is what this
  record and its predecessor both read.
  Quoted: "Home Office Annual Report and Accounts 2025-26, HC 440, printed page 278, Note 3
  Income. Revenue from contracts with customers. Visa and immigration income 3,574,088
  3,574,088 2,978,355 2,978,355"

- **A reader saw both.** Each is rendered on `/costs/`, on `/what-the-words-mean/` and on the
  lifetime contribution claim page, checked by grepping the built site rather than by reading
  the change. The prose around them carries the period, so the sentences moved with the
  figures.

- **The same edition did not move the hotel figures, so `/costs/` now dates its two sides a
  year apart, and the page says so rather than leaving a reader to notice.** Asylum hotel
  accommodation stays at £2.1 billion for the financial year 2024-25, from HC 1133, because
  the 2025-26 edition prints no hotel spending total, no per-day rate and no unit cost. **Not
  that it names no hotel money**, which is the over-broad version of this sentence the
  record's own notes exist to refuse: HC 440 gives hotel headcounts, and a £22.9m constructive
  loss on a single contract at page 218. The page states that the income is
  2025-26 and the spending 2024-25 and that the two must not be subtracted, which is the
  wording that moved with the figures. The reading of the edition itself is recorded in the
  `/sources-and-method/` catalogue entry for this publication, not established again here.


### Asylum claims from unaccompanied children become a record, 10 August 2026

**3,627 for the year ending March 2026**, a figure this site had not published in any form. It
is new rather than moved, and it is recorded here on the reasoning that a reader meeting a
figure for the first time has the same question about where it came from as a reader meeting
one that changed. **Four pages already named these children and none of them counted any**:
`/asylum/`, `/costs/`, `/what-the-words-mean/` and the claim page on who is in asylum
accommodation each said the support total excludes them, which states an absence and leaves
its size unsaid.

Source: Home Office, Immigration system statistics, year ending March 2026, How many people
claim asylum in the UK?. "In the YE March 2026, 4% of claims (3,627) were from unaccompanied
asylum-seeking children (UASC)." Evidence in
`data/evidence/ho-immigration-stats-year-ending-march-2026.json`.

- **It answers a question the asylum support total cannot**, that total excluding
  unaccompanied children, who are supported by local authorities. It is a flow, claims made
  in a year, and not a count of children being supported on a date. **No UK-wide count of the
  second thing is published at all**: the Home Office support tables exclude them by
  definition and the looked-after-children statistics that do count them are published for
  England alone, so the record says so rather than leaving the absence to be inferred.


### The pre-publication review is recorded as passed, 6 August 2026

**No figure moved and no page a reader sees changed by this entry.** It records a signature, which
is the last thing `/sources-and-method/` promises and had not been given: "Before this site
publishes, a human reviews the figures and the claims."

**The signature covers 23 of the 24 pages the build produces other than the 404, and the routes
are not the same route.** Saying so is the point, because a single "reviewed" would imply
one process covered everything and it did not:

- **Ten pages went through the review of 27 July 2026**, whose evidence is `verification.txt` at
  the repository root: the three theme pages and the seven claim pages that existed then.
- **Six pages went through the same method afterwards** in `docs/PRE-PUBLICATION-REVIEW-SIX-PAGES.md`,
  because the review never opened them. That evidence was regenerated on 6 August against the live
  site, seven of its twenty quoted passages having stopped matching the pages they quoted, two of
  them because the glossary launch gates closed after it was written.
- **Six claim pages were drafted, evidenced and given a verdict individually**, in PRs #131, #132,
  #133, #145, #148 and #152, each set against the data layer at drafting and each carrying an
  owner's verdict before or at merge. That is a different method from the review's, applied per
  page rather than as a pass, and it is recorded separately here rather than folded in.

**A fourth route, one page.** `content/returns.njk` went through `docs/PRE-PUBLICATION-REVIEW.md`'s
method on 10 August 2026, recorded in `docs/PRE-PUBLICATION-REVIEW-RETURNS.md`. Its literals were
already empty, every figure being a citation, so the review read the prose against the data and
against the publication. It found two things: a sentence about who the remaining returns involve
that was sound and evidenced by nothing, now carrying the publisher's definition in the record;
and an absence claimed across every publisher and checked in one. That second one was first
"fixed" by narrowing the claim to the Home Office, which made it true by shrinking it; checking
the other sources this site accepts overturned it instead. The Migration Observatory publishes
the estimates the page said nobody published, and the page now says what is actually true: the
Home Office declines to estimate, the independent figures carry large margins of error, and the
most quoted was retracted in 2025.

**One page is outside the signature and is named rather than absorbed**: the lifetime
contribution claim, `content/claims/average-migrant-contributes-341000-over-a-lifetime.md`,
drafted after the last of the six above and so in none of the routes. It is named here on the same reasoning the rest of this entry runs on,
that a signature which quietly rounds up to "every page" is the scope silence this site objects
to in others. **Corrected twice**: on 6 August 2026, this entry having read "all 22 pages the
build produces" from the day it was written; and on 10 August 2026, when a new page made the
count short again and nothing was watching. `scripts/check-build.mjs` now compares the number in
this sentence against the pages the build actually produced, so a third recurrence fails the
build instead of waiting to be noticed.

**The scope was decided as sixteen pages on 2 August 2026 and is signed at 22.** Six claim pages
were published after that decision and none of them was in the ten or the six. Signing at sixteen
would have left six live pages outside the signature, on a site whose stated objection to others
is scope silence.

**What signing backs, stated because it is a judgement rather than a formality.** The review's own
selection criteria failed claims 2.6 and 2.7, and both were kept, on this site's published policy
of not attributing claims to named people. The signature therefore prefers that policy to the
reviewer's criterion. Whoever reads this later should know the disagreement was real and was
decided, not overlooked.

### Two declarations that nothing re-read, 5 August 2026

**No figure moved and no page a reader sees changed.** Both are checks that could not see what they
guard, which is all they have in common: one is a declaration nothing re-read, the other a matcher
too specific to match. What they share is the consequence, that a check unable to see a thing
reports nothing about it and the silence reads as a pass.

**Series evidence is re-read on every run** (PR #147). `check-evidence.mjs` asked only a block
whose data had MOVED, and that skip happens before any entry is matched, so an entry written for a
block sitting still was declared once and never looked at a second time. Three entries on file had
been written exactly that way, as backfills, which is why their quotes had to be generated from the
fetched table with a per-point assertion: nothing else was ever going to read them. The run audited
none of them and now audits all three. Two passes, both mirroring what PR #100 and its successor
did for records: every entry naming a block that still holds its declared vintage is re-read, and
`previous_vintage` is asked of every series claim a branch adds rather than only of a block that
moved. Four things stop an entry being read at all and are refused only on the branch that writes
them, so a rename in `lib/series.mjs` cannot orphan every entry naming the old name and leave
rewriting the audit trail as the only green run.

**A scroll region may carry a second class** (PR #149). Four patterns, two in the
`scrollable-regions` transform and two in the `check-build.mjs` assertions that exist to verify its
output independently, matched `class="scroll-x"` up to the closing quote. A region carrying any
extra class was invisible to all four, and on 5 August a table was wrapped twice and shipped a
scrolling region nested inside a scrolling region with the build check and pa11y both green.
**The two failures were not one failure**, and the entry that first recorded this said they were:
the three attribute checks never saw such a region and said nothing, while the wrapper check
reported a correctly wrapped table as *unwrapped*, and stayed quiet only because the transform had
already added a second plain wrapper for it to find. **The prescribed remedy was refused**, a
character class reading `class="scroll-xy"` as a region; the token is matched as a whole member of
the space-separated list instead. The naming pass now writes the class attribute back rather than
rebuilding it, which it had to, or a region finally seen would have lost the class that put it
there.

### Six reserve records answer to their sources, 5 August 2026

**No published figure moved and no page a reader sees changed, apart from one row appearing in the
sources catalogue.** These are A1's last six calls, all on records that reach no reader, and each
was decided on 4 August 2026 because the fix cost more than a re-source.

**Two employment rates left a briefing that never contained them.** `employment-rate-eu-born-residents`
and `employment-rate-uk-born-population` cited a Migration Observatory briefing that prints no
decimal percentage anywhere, while holding 80.4 and 74.7. They now cite ONS table EMP06, whose
Country of birth rates sheet gives 80.39374408928576 and 74.68465773259211 for Oct-Dec 2025. **Both
are `calculated` rather than `provisional` now**, because this site records a value and not a
precision, so a record holding the rounded number is not copying a published one. EMP06 is
catalogued as a source, which is the one visible change: the sources table on `/sources-and-method/`
gains a row. The counts on that page did not move, because they count figures that reach a reader
and these two do not.

**The India immigration share cites the edition that contains it.** `largest-nationality-for-immigration-india`
holds 16% for the year ending June 2025 and named the edition of 27 May 2026, which states 17% for a
later period. The 18 December 2025 edition is the one carrying 16%. Its `published_date` is now that
date and its evidence quotes the archived December page. **The URL cannot carry the edition**: it is
a living page, `source_url` must resolve to the publisher's own host, and the archive is a different
host, so the record says in its notes that a reader following the link today meets a different
figure.

**Two records were named for a base their source does not use.** The migrant share of UK employees
was named as a foreign-born share; the briefing's 19% counts people who held a non-UK nationality
when they first registered for a National Insurance number, which is a different population. The
Skills for Care record was named for the adult social care workforce; its 31% is the local authority
and independent sector workforce, and the whole workforce including direct payment recipients is
29%. Both names now say which base they hold.

**The London share says it is a floor.** The briefing gives 'More than 40%', and the record holds
40 as though it were a point estimate. Nothing written from it may say 40% of Londoners were born
abroad.

**One record was dropped.** `small-boat-arrivals-2026-year-to-date` was a part-year operational
figure from a daily-updated page, and its own notes said not to publish it without re-checking.
Re-checking it would have bought a record nothing renders.

### Charts fit the phone they are read on, 3 August 2026

**Forty-five per cent of every chart on this site was off the right-hand edge at 320 pixels, and
what sat in the hidden strip was the data the sentence above the chart was about.** On the
migration page the visible years were 2012 to 2018 while the summary named the 2022 peak and the
2025 fall. On the costs page the hotel bar ran off the edge carrying its own £158 label, under a
sentence comparing it to the £20 rate beside it, so a reader got one of the two numbers and a bar
whose length meant nothing. PR #113.

**Each chart is now drawn twice and the page shows one.** A single drawing cannot serve both
widths: text inside an SVG is measured in the drawing's own units, so squeezing the wide chart into
a phone column would have rendered its labels at about six pixels. The narrow drawing spends its
width differently instead of shrinking: the lines are named in a legend above the chart rather than
at their right-hand ends, and each bar's category name sits above the bar rather than to its left.
**One part of that was tried, shipped and withdrawn within the day.** The narrow chart first put
its value labels inside the plot to save the width of a gutter. The lines ran through them, and the
opaque panel needed to keep the labels readable then hid three years of data behind one of them.
Hiding data to rescue a label is the wrong trade on this site, so the labels are back outside the
plot, where no label and no data point can overlap at all. PR #114.

**Nothing is hidden at any size now**, measured on all seven charts at five phone and tablet
widths, and no chart's text falls below the size the stylesheet sets as its floor. **Charts on wide
screens are unchanged**, and that is checked rather than asserted: the wide drawing in the built
page is byte-for-byte what it was before, apart from the class and the identifiers that tell the
two drawings apart. The four rules charts are held to are all intact: the axis
still starts at zero, every chart still carries its figures as a real table, no series is told
apart by colour alone, and the gridlines still fall on intervals a reader counts in.

### The last three reserve figures are traced, and one was graded wrongly, 3 August 2026

**The three remaining unevidenced records now carry evidence, and all three cited a page that is
not where their figure lives.** None reaches a reader, and no published figure moves. PR #116.

**One grade changes.** The non-British share of the adult social care workforce was recorded as
official-but-provisional, and Skills for Care publishes no non-British share at all. It publishes
the British share, 69% of the local authority and independent sector workforce in 2024/25, so the
31% held here is this site's own subtraction, and the two components the same report prints for the
same group, 25% from outside the EU and 6% from inside it, come to the same 31%. The record is now
marked as calculated by this site, with both the subtraction and the source sentence written down.
**The figure is on a narrower group than the record's own name suggests**: counting the whole
workforce, including staff paid through direct payments, the report gives 71% British, so 29%.
Whether the name or the figure moves is not decided here.

**One record's notes were sourced to a document containing none of them.** The Migration Advisory
Committee record quotes the committee's costings of a higher salary threshold. Those figures are in
its review of salary requirements; the covering letter the record cited announces that review and
carries none of them, and neither does the annual report. The record now cites the review, which
states the £41,700 threshold as well.

**And one note was corrected twice, the second time because the first correction was wrong.** The
NHS record's note gives the shares for doctors and nurses beside the overall 21%. This work first
changed it to say those two shares are stated against a different figure, 19%, and that is not what
the briefing says: its full report gives 21.3% overall with doctors at 36.3% and nurses at 30.0% in
the same sentence, on the same basis. The 19% is a real figure from a different dataset. The
original note was right, and the note now records why the alternative reading is wrong so that
nobody re-derives it.

### Three reserve figures are not in the source they cite, 3 August 2026

**Tracing the Migration Observatory reserve records found five that check out and three that do
not.** None reaches a reader, and no published figure moves. PR #112.

**Two employment rates cite a briefing that states neither.** The record for the EU-born employment
rate holds 80.4% and the UK-born rate holds 74.7%; the briefing they cite prints no decimal
percentage anywhere and gives employment rates only by gender. **Both values are right.** ONS table
EMP06, Country of birth rates, October to December 2025, gives 80.3937% for the EU-born and 74.6847%
for the UK-born, which round to exactly what the records hold, along with the 75.1% non-EU rate one
of the notes carries. Correcting the citation means adding an ONS labour-market source to the
published catalogue, which is a decision about what this site declares rather than a repair, so it
is recorded and not yet made.

**One nationality share was overtaken by a new edition.** The record holds India at 16% of overall
immigration for the year ending June 2025. Its briefing has since moved to the year ending December
2025 and now says 17%. The two are not in conflict; they are different periods, and the record's
period is one the current edition no longer covers.

**A returns figure was regraded twice in one day, and the first destination was wrong.**
`asylum/returns-enforced-plus-voluntary` was `calculated` on a false claim that the Home Office
publishes no exact combined figure. It does, so `calculated` was wrong; but `official` was the wrong
destination, because this site defines `provisional` as official and flagged by the publisher as
subject to revision, and the release says its latest seven quarters are revised each time. Its four
sibling returns figures were `provisional` throughout. It is `provisional` now. No published figure
moves either way: the record is unpublished reserve.

### Two reserve figures were graded wrongly, in opposite directions, 3 August 2026

**Tracing the Home Office reserve records to their sources found two whose grade did not match what
the publisher actually prints.** Neither reaches a reader: both are unpublished reserve, and the
built site is unchanged. PR #111.

**`asylum/returns-enforced-plus-voluntary` was graded `calculated` on a claim that was false.** Its
note said the Home Office topic page "rounds this to 'a total of 39,000 returns' and publishes no
exact combined figure". The rounded sentence is real, and so is another one further down the same
page: "Of the 39,007 returns from the UK in the latest year". The figure is published, so the record
is now `official`, sourced to that page, and its note says what the old note got wrong. The sum of
9,723 enforced and 29,284 voluntary is kept as a reconciliation rather than as the origin of the
figure, and table Ret_01 stays declared so a correction to either component is still watched.

**`asylum/largest-nationality-claiming-asylum-pakistan` was graded `official` for a share nobody
publishes.** The Home Office states no share for any single nationality in the period, only the top
six combined at 46%. The 10% is this site's own arithmetic, 9,438 of 93,525, both printed in table
Asy_01b, so the record is regraded `calculated` and its evidence quotes each component, which is the
path the foreign-born figure took in PR #104. A "Pakistan (11%)" cell does appear on the page the
record used to cite; it belongs to a table covering the year ending December 2025, a different
period, and it is recorded here because it reads like a contradiction and is not one.

**Thirteen other figures were confirmed exactly as they stand**, including three cumulative totals
the arithmetic suggested were sums this site had made: the Ukraine schemes' 286,143, the BN(O)
route's 186,319 and the Afghan Resettlement Programme's 38,617 are each printed as a total in the
Home Office's own sentence, and each also reconciles against the calendar-year cells behind it.

### The header stops taking half the phone screen, 3 August 2026

**Nine flat navigation links wrapped to five rows at 320 pixels, a 312-pixel header that took 55
per cent of the first screen and pushed every page's heading below the fold.** The nine labels need
979 pixels of line length inside a 280-pixel box, so no amount of tighter padding reached one row
and the first review's guess that it would was wrong by measurement. The navigation is a
`details` disclosure below 40em now, which needs no client-side JavaScript, and the header is
108 pixels. It opens from a bar icon labelled `Menu`, which becomes a cross while the menu is
open, so the control still shows its own state the way the browser's own triangle did. PR #109.

**Wide screens are untouched, and that was checked rather than assumed.** Above 40em the summary is
hidden and the list is revealed while the disclosure stays closed, so the row is the one the site
has always had: header height, wrap, every link width and the current-page colour are identical to
the previous build at 768 and 1200 pixels. Where that reveal is unsupported the summary stays and
the disclosure applies at every width, which costs a click and never the navigation.

**Two smaller defects from the same measurement close with it.** The nine stacked targets had no
vertical separation at all and now carry a rule between them, and the shortest label, `Costs`, was
43.78 pixels against this project's 44-pixel floor at every width below 40em. It is a full-width
row there now.

### The backlog is checked, 3 August 2026

**Every other claim in this repository is machine-checked. The file that directs all the work was
not, and it is the one that kept rotting.** `scripts/check-backlog.mjs` now reads
`docs/BACKLOG.md` on every run of `npm run validate` and as its own CI step. PR #106.

**It found two live defects on the run that created it.** The order said "the 27 unpublished
reserve records"; there are 28 reserve records and 27 of them lack an evidence entry, two numbers
collapsed into the sentence that tells the next session what its job is. And one numbered item
carried no `[me]`/`[you]` tag, which the fresh-session prompt calls the highest-damage thing to get
wrong.

**It asserts** that every backticked path under a known directory exists, that every section
cross-reference it can see has a heading, that The order is contiguously numbered, that every item
carries a tag or opens by saying it is closed and citing the pull request that closed it, and that
no item in The order writes a count of this project's own state. `npm run check-backlog` adds the
network half, confirming every cited pull request is merged.

**Eight defects were found in the check itself, all by probing rather than reading, and the first
two matter most: as first written it would have passed the exact sentence it exists to catch.**
The lookbehind excluded a preceding digit and not a preceding letter, so "U5 records what was
considered" matched with `records` as a verb; and the noun had to sit next to the number, while the
defect had two words in between. An outside model then found six more, including an escape clause
that any item saying "the [me] half is done" satisfied, which six items in The order do.

**What it does not establish is longer than what it does, and the run prints all of it**: whether
an item is genuinely finished, because DONE is a claim by a person; whether the count rule caught
every count, since it reads digits within four words of what they count; whether a path named
outside backticks is real; and whether an item was removed from the end of the list, since what
remains stays contiguous.

**One finding it cannot fix.** `main` has no branch protection and no rulesets, so a red job blocks
no merge. Every claim in the backlog that a check "gates" a pull request is worth the habit of not
merging red and no more. That is a repository setting, and it is in the backlog as the owner's.

### The data layer has a door, 3 August 2026

**`/sources-and-method/` promised the underlying data files were public and linked none of them.**
That promise is foundation 4.1's differentiator, and keeping it meant a reader had to find the
repository. The whole `data/` directory now ships with the site, and the Reuse section lists every
top-level file with a link and a count of what it holds: figures for a theme file, points for a
series, sources for the catalogue. PR #105.

**The list is generated from the directory, not typed**, on the same reasoning as the sources
catalogue above it: a hand-written list of data files is a second copy of the data layer's shape,
and it goes stale the first time a file is added. The counts come from the files, so a count here
cannot disagree with the file it describes. `data/evidence/` ships alongside, with its own README
linked, so the quote behind every evidenced figure is reachable from the page that promises it.

**Two things it caught about itself.** The build refused the new partial by name until
`validate-content.mjs` was told about it, which is the guarded pair between that check and
`eleventy.config.js` working as designed rather than drifting. And the longest filename pushed the
page 54 pixels sideways at a genuine 320-pixel viewport: the second UX round's finding reappearing
in new work within a day of being recorded. It wraps now, rather than sitting in a scroll
container, because a filename is text and a reader should not have to scroll to finish one.

### R2's decisions applied: five records re-sourced, five regraded, no value moved, 3 August 2026

**No published value changed. Five grades did, and five records changed publisher, which is the
same five: every record R2 touched moved to the publisher that actually prints its figure, and four
of them had to change grade to say honestly what the figure is.** R2 collected what the far-end
trace found and could not settle without a decision. The decisions were taken and applied on the
same day, and what follows is what moved and why. PR #104.

**`small-boat-arrivals-peak` is `official` rather than `calculated`, and its old reason was false.**
It said "the Home Office publishes this dataset by quarter and states no calendar-year total".
Table IER_01 prints 45,774 as a 2022 calendar-year cell, and IER_02a prints the same figure in its
Total column: two printed cells, not none. Its evidence is now a quote of IER_01's whole printed
row, which is also what establishes 2022 as the maximum: eight complete calendar years and a
January-to-March 2026 stub, which this entry first miscounted as nine years. The
hand-derived sum it used to hold was right to the number and wrong about the publisher.

**`asylum-applications-main-applicants` now cites the Home Office rather than the Commons Library.**
The Library rounds it to "76,700 applications ... relating to 93,500 individuals"; table Asy_01a
prints 76,714 and 93,525 in one row-block. The value and the `official` grade are unchanged, and
only the citation moved. **The trace that found this had first named the wrong table**, Asy_00a,
which carries no main-applicant row at all; the correction came from opening the file rather than
reasoning about it.

**`small-boat-arrivals-year-ending-march-2026` is re-sourced and regraded to `calculated`.** No
publisher prints it: IER_01's columns are calendar years plus a January-to-March 2026 stub, so no
year-ending-March total exists anywhere. It is the sum of IER_02a's twelve printed monthly cells,
all twelve now quoted, and the same total reproduces from IER_D01's four quarters.

**The two immigration-fee records now cite the Home Office accounts and are `calculated`.** The
Commons Library was rounding them: the accounts print visa and immigration income as £2,978,355
thousand, and split the surcharge into £2,420,109 thousand retained and £200,769 thousand payable
to the Consolidated Fund, summing to £2,620,878 thousand. **That also settles a discrepancy a
reader can find in seconds**: the Migration Observatory publishes "over £2.4 billion" for the same
year, which is the retained half alone. Neither is wrong, this site takes the total, and both
records now say so. Nothing a reader sees changed, because `content/costs.njk` writes the word
"billion" into its own prose and the values are unchanged.

**With this, every record that reaches a reader carries evidence.** A1 set out to ask whether a
named source contains the figure it is named for, one record at a time, and the answer is now on
file for all 71 published records. The 27 still without an entry are unpublished reserve. That is
not the same as saying every figure is right: an entry establishes that a quoted source states the
value, which is the question this project could not answer at all a week ago, and not that the
sentence around it describes it correctly.

**The counts on `/sources-and-method/` moved on their own**, from seventeen published figures across
seven irregular publishers to fifteen across six, because `lib/published.mjs` derives them. The
Commons Library no longer sources any published figure. Nobody edited that page.

**The foreign-born census figure is evidenced too, and nothing a reader sees moved.**
`foreign-born-population-of-the-uk` holds 10,700,000 against a source printing "10.7 million" and no
digits anywhere. Nobody publishes the combined UK total: ONS's Table 9 gives the two census days as
separate rows, its UK rows begin at 30 June 2022, the census outputs are per-nation, and ONS's own
freedom-of-information response calls a UK non-UK-born estimate an ambition, in the future tense.
The two options first written down were to publish 10,738,000 as a `calculated` sum, moving a value
on two pages and the dashboard, or to leave it unevidenced. **Both were worse than reading the
contract**, which says of derived figures that "the arithmetic is stated and read by a person;
nothing recomputes it". So the record keeps its value, is regraded `calculated`, and carries a
derivation naming the rounding with a quote for each census-day cell. It also moved from the
Migration Observatory to ONS Table 9, where both components sit in one table. Publishing 10,738,000
would have claimed precision the inputs do not have: ONS rounds both components to the nearest
thousand.

### Twelve of the tail's seventeen figures are traced to the far end, and one of them moved, 3 August 2026

**One published value changed, and it is the first on this site to move because a trace found what
a figure actually was rather than because a publisher released a new one.** The OBR illustrative
lifetime contribution is now £297,000, down from £341,000; every other value here is unchanged.
This is batch 3 of the pass that asks whether a named source CONTAINS the figure. It covers the
seventeen reader-facing records spread across seven publishers, the batch the backlog describes as
the fewest records and the most fetches. **Twelve now carry an entry in `data/evidence/`. Five do
not, and why is the finding.** Every quote was lifted from the
fetched source by script, a located table cell with its own row and column labels or a passage
matched from an opening phrase, with an assertion per figure before the quote was built.

**`previous_value` was wrong on every backfill written before batch 1, and this corrects its
share.** The field is defined as what the record held on the base branch, with `null` reserved for
a figure that is new, and those entries used `null`: they said "new" about figures that had simply
never been evidenced. Fifteen such entries sit in the nine files this touches and all fifteen are
now set from what `main` holds. The ONS file is corrected in PR #102 instead, which is why the two
branches do not both edit it. The entries these two batches add are written the right way. No check
asked, and why it survived is in the backlog under A3.

**All twelve reproduce exactly against their source; eleven needed no decision to do so.** MoJ tables FIA_1, FIA_3 and FIA_4 give 14,748 asylum appeals
lodged in the quarter, 4,088 determined with 40% allowed, and an asylum backlog of 87,450 inside a
chamber-wide open caseload of 151,767. The NAO gives £4.9 billion of Home Office and Ministry of
Justice asylum spending in 2024-25, £3.4 billion of it on accommodation and support, and HC 874
gives the £15.3 billion ten-year contract projection against an original £4.5 billion. The
Migration Observatory gives the 16% foreign-born and 10% foreign-citizen shares. ONS gives the
mid-2024 UK population of 69,281,400. The ICIBI gives both accommodation unit costs at paragraph
5.14, in the Home Office's own words.

**Five figures could not be evidenced, and none of them is wrong.** Each is a record holding a
figure its cited source does not state: three where the source rounds, and two where the source
states millions and the record states billions. Each is now in the backlog under R2 as a decision,
with the primary table that does state the figure named beside it.

**The twelfth is the OBR figure, and tracing it changed what the site publishes.** Its notes said
the £341,000 is read off Chart 4.13 and that OBR states no single value and names no age. Both
remain true of OBR; what nothing recorded is that THIS SITE picks an age. The chart's published
data gives the average-wage migrant 340.577 at age 80 on an axis labelled "Cumulative fiscal impact
(£ thousand)", which was the old figure exactly. The age is load-bearing: the same series peaks at
£533,832 at age 66 and is -£308,275 at age 100 where the chart ends, so a figure the site labels a
LIFETIME contribution was negative on the chart's own last point and positive by a third of a
million two decades earlier.

**The age is now 82 and the figure is £297,000.** OBR's own text gives 82 as the life expectancy of
an average person in 2028, which makes it the only candidate age OBR states a reason for, and it
makes the word "lifetime" in the record's name true rather than approximate. Neither claim page
needed rewording: both describe the migrant as "a lifetime net contributor" and cite the value
rather than writing it out, which is what citations are for here. The record now carries the age,
the arithmetic and what it used to say.

**OBR's own download for that chapter is broken, and that is worth writing down.** The link for
`charts and tables: Chapter 4` returns "You do not have permission to access this download" to a
script and to a real browser alike, while chapters 2 and 3 and the whole-report packs all return
their spreadsheets. The zip of all chapters downloads and contains it, and that is what the
evidence entry cites.

**Four record corrections came out of the trace**, all against a cited source. The asylum
accommodation contracts note said "the three contracts": HC 874 states seven regional contracts
held by three suppliers, and the note conflated them. The two immigration-fee records were dated
to calendar 2024 with a note asking for the period basis to be confirmed; the briefing body gives
financial year 2024-25, so both records are re-dated and the note now records that the briefing's
own summary says "in 2024" while its body says 2024/25. The appeals-lodged record hedged its
prior-quarter comparison as "a possible peak", and reading all 76 quarters of FIA_1 shows 17,822
is the highest of them; it also now declares table FIA_1, which its evidence entry names.

**One earlier observation was re-confirmed rather than re-found.** The NAO landing page prints
£4.0 billion where the report prints £4.9 billion, which R2 already records as a reader-facing
question.

### Nine ONS figures and three series arrays are traced to the far end, 3 August 2026

**No published value changed.** This is batch 2 of the pass that asks whether a named source
CONTAINS the figure, rather than whether a figure names a source. It covers the nine
reader-facing records drawn from ONS long-term international migration, year ending December
2025, and the three moving blocks of the two ONS series files that come from the same release.
Every quote was lifted out of the fetched spreadsheet by script rather than typed, with a hard
assertion per figure comparing the located cell against the record's value, so a wrong row or
column label would have thrown instead of producing a plausible quote.

**All nine reproduce exactly** against the May 2026 publication spreadsheet: Table 1 gives net
migration of 171,000 for the year ending December 2025 and 331,000 for the updated year ending
December 2024, immigration of 813,000 and emigration of 642,000; Table 4b gives 294,000
study-related, 146,000 work-related and 88,000 asylum arrivals among non-EU+ nationals; Table 9
gives 13,115,000 non-UK-born residents at 30 June 2024, split 3,871,000 EU+ born and 9,244,000
non-EU+ born as the record's own notes state. The one derived figure, the foreign-born share of
the population, carries a quote for each input: 13,115,000 over the accredited mid-2024 UK
population of 69,281,400 is 18.93%, published as 18.9%. **Each record's own fields were read
against the source as well as its value**: every `date` is the end of the period its
`period_label` names, both units are right, and the grades match what ONS says of these
estimates, which is that they are official statistics in development and provisional.

**Every point of all three series arrays was checked, not the two ends the evidence contract
asks for.** That is 42 points across the net migration array, the immigration array and the
emigration array, each matched against its own row of Table 1 by the period label its
`ons_marker` implies, so a point marked provisional was compared with the P row and a point
marked revised with the R row. All 42 hold.

**One record looked wrong against the spreadsheet and is right.** The mid-2024 foreign-born
record cites "Table 3"; the spreadsheet numbers that table 9. The bulletin, which is what the
record's `source_url` points at, calls it Table 3. Correcting it to match the spreadsheet would
have introduced an error, which is the same trap the review corrections hit in the other
direction.

**The sentences beside the figures were checked too**, since a citation protects the value and
never the verb around it. The bulletin states the 47% fall in work-related immigration, the near
halving of net migration and the shares the notes give, and reading the whole net migration
column confirms that 171,000 is the lowest of every period after the year ending March 2021,
which is itself lower at 132,000.

**One correction to the entries after they were written.** All twenty-two figure entries in this
file, the nine new and the thirteen an earlier session left, carried `previous_value: null`.
`data/evidence/README.md` defines that field as what the record held on the base branch, with
`null` reserved for a figure that is new, and none of these is new: each names a record `main`
holds at exactly that value. So the audit trail said "new" twenty-two times about figures that had
simply never been evidenced. Each is now set to what `main` holds, checked against `main` rather
than copied from the entry, and batch 1 had already done it this way. **Nothing in the build
noticed, and would not have**: an entry is matched to a changed figure on its ref AND its value, so
a backfill entry is never re-matched, and the audit pass that does re-read every entry does not
look at `previous_value` at all.

**What this does not establish, and it is not silence.** The three series entries are not re-read
by `check-evidence.mjs` on any run: only a block that MOVED is asked, so an entry for a block
sitting still is validated by nothing, which is exactly the gap PR #100 closed one level up for
figures. It is now live rather than hypothetical, and it is in the backlog under A3.
**That paragraph was true when written and stopped being true on 5 August 2026 (PR #147)**, which
closed the gap and now re-reads all three on every run; the backlog reference should have said A1
rather than A3, and did not. Separately,
no ONS record carries a `table_reference` and none can: ONS numbers its sheets "Table 1", which
is not an identifier the corrections watch could declare or match, as `check-releases.mjs`
already says on every run.

### Every evidence entry is re-read on every run, 3 August 2026

**A declaration nobody re-checks is the shape this project keeps finding, and `data/evidence/`
had it.** The check matched an entry when a figure's value moved and never asked again, so an
entry written for a figure that then sat still was never looked at a second time. Its own closing
line said as much: it "says nothing about a figure whose value did not change". That mattered
little while entries were written only as figures changed. It matters now, because the far-end
backfill will write about 69 entries for figures that are not moving, and a wrong quote in any of
them would have been invisible for as long as the figure held. PR #100.

**It now re-reads every entry that still describes a live figure**, 46 of 46 today: a quote
carrying the value, a source URL, a real fetch date, and a derivation with a quote per component
where the figure is derived. Nothing is re-fetched, so this is a claim about the entry rather than
a fresh claim about the figure.

**An entry whose figure has since been renamed, dropped or revised is skipped**, which is not a
softening but the point. These files are the audit trail that makes a figure's history
reconstructible, and a check that failed on an old entry would push someone into deleting the
trail to get a green run.

**The two probes that matter most are the ones that must not fire.** Breaking a quote, deleting a
source URL, an impossible date and breaking a component quote each fail with a precise message.
An entry whose value no longer matches its record, and an entry naming a record that does not
exist, both pass **and drop the audited count from 46 to 45**, which is what distinguishes an
entry skipped as history from one checked and wrongly passed.

### Sixteen Home Office figures are traced to the far end, 3 August 2026

**No published value changed.** Every check on this site verifies that a figure names a source;
none verifies that the source contains the figure. This is the first batch of the pass that asks
the second question by hand, covering the sixteen reader-facing records drawn from the Home
Office immigration system statistics, year ending March 2026. Each now carries an entry in
`data/evidence/` with a verbatim quote, and the quotes were extracted from the fetched sources
rather than typed, so a transcription slip could not enter them. PR #99.

**Fifteen were correct as cited**, and so were the year-on-year changes and the peaks written in
their notes: table Asy_00a gives 93,525 claims, 128,300 initial decisions, 79,719 refusals,
16,901 withdrawals, 48,581 grants, 48,758 awaiting a decision, 97,519 supported and 20,885 in
hotels, with the falls and rises the notes state, and it gives the grant rate as a decimal that
rounds to the 39% the release page states in prose and the record holds. The peaks in the notes
were read too, and both are the publisher's own words: 110,051 for the year ending September 2025
and the June 2024 record high. The two derived figures reconcile
in both directions: 20,885 plus 72,768 in other accommodation is the 93,653 this site publishes,
and adding the 3,866 on subsistence-only support returns the Home Office's own 97,519. The 5,931
administrative outcomes sum from four quarters of the Asy_D02 pivot, whose Refused, Withdrawn,
grants and Grand Total rows, summed across the same four quarterly columns, reproduce four figures
the Home Office publishes elsewhere.

**One was wrong, and it was the source rather than the number.** Small boat arrivals in calendar
year 2025, 41,472, cited the immigration system statistics data tables index page. That page lists
spreadsheets and contains no figures at all, and **that link renders on the home page**, so a
reader checking this site's headline small-boats figure met a list of files rather than the
number. The record also named the detailed dataset, which publishes quarters only. The figure is
published as a calendar-year total, in **table IER_01 of the illegal entry routes summary
tables**, and the record now cites it. The home page source line is the only rendered change on
the site, proved by diffing a build of this branch against a build of `main`.

> "IER_01: Number of detected arrivals via illegal routes to the UK, by method of entry,
> January 2018 to March 2026. Small boat arrivals, 2025: 41,472"

**That table also prints the 2022 peak, 45,774**, as a calendar-year cell. Two places in this
repository say the Home Office states no calendar-year total for small boats and derives the year
by summing quarters. The eight yearly sums derived by hand on 2 August are identical, number for
number, to the row IER_01 prints. The 2025 record is corrected here; the peak record's grade is a
sourcing decision and is left open.

**The evidence check now fires on a regrade.** It compared values alone, so moving a figure into
`calculated` or `estimated`, which asserts that it appears in no source, passed with a quote-based
entry still attached to it, and moving one out passed with only components. It now fires in either
direction at an unchanged value. This was written and reverted on 31 July because landing it turned
the branch red until `asylum-administrative-outcomes` had an entry, and that entry needed quotes
from a pivot nobody had opened. The pivot was opened first, which is the ordering that stops a
check forcing a fabricated quote.

### Every figure on the site now has a home, 2 August 2026

**The last three figures written longhand are settled, and the check that reported them now
refuses them.** Since this branch was written it had run at report level under a count that could
fall and never rise, from 38 down to zero. It is at zero, so it fails the build.

**`69.28 million` on the born-abroad claim page is cited exactly**, and renders 69,281,400. That
sentence exists to say the 18.9% is this site's own division rather than an ONS figure, and a
reader can only repeat the division if both ends are exact.

**"About 10.6 million" on the same page is declared as frozen rather than recorded**, for the
opposite of the usual reason: a record is a figure this site publishes, and that page exists to
tell readers not to use this one. It comes from a separate ONS ad hoc release on a different
population base and does not reconcile with the mid-2024 estimate. The number stays in the
sentence because a reader who meets it elsewhere needs to recognise it.

**The small boat peak, 45,774 in 2022, becomes a record.** It was deliberately left undeclared on
30 July because the number is frozen while the words "the peak was" are not. A peak record settles
both: it carries an instruction to re-derive the maximum at every release. It is summed from the
four quarters of 2022, because the Home Office publishes that dataset by quarter and states no
calendar-year total, and the same method applied to 2025 reproduces the figure the site already
publishes for that year exactly.

### Four frozen figures on the costs page are declared as history, 2 August 2026

**Nothing a reader sees changed**, and the built site is byte-identical to before, proved by diff.
This is a change to what the checks are told, not to the page.

`£1.3 billion`, `£1.7 billion`, `£4.5 billion` and `£8 million` are declared under
`historical_literals`. Each is fixed by the period or the publication it belongs to, so no release
will restate it and a record would hold a number that can never move: two are the NAO's figures for
a closed seven-month period, one is the original 2019 contract estimate, and one is the circulating
claim the section exists to examine rather than a government figure at all.

**The reason for each is written into the page's own front matter**, above the declaration, because
an exemption is permanent and nothing re-checks that it is still deserved. Anyone withdrawing one
later needs to know why it was granted.

### The hotel daily rates turn out to be the Home Office's own, 2 August 2026

**No published figure value changed. One sentence did.** The costs page gave three daily spending
figures. This site's own backlog had recorded all three as its arithmetic, the annual spending
divided by 365. Reading page 75 of the Home Office Annual Report and Accounts 2024-25 showed that
two of them are the Home Office's, stated in the same sentence as the annual totals: "£2.1 billion
was spent on hotels in 2024-25, at an average of £5.77 million per day, compared to £3.0 billion
spent on hotels in 2023-24 at an average of £8.3 million per day."

Both now have records, so a later edition moves the page. The page had been saying they were the
publisher's all along, in the words "the accounts' own terms".

**The third was this site's division and is gone.** "The whole system at £4.9 billion is closer to
£13 million a day" is replaced: the system costs £4.9 billion a year, and no publisher states a
daily average for it, so any per-day figure for the whole system is somebody's division. "Roughly
40% above the current figure" goes with it, for the same reason one sentence later.

**One figure could not be recorded and stays as prose.** The accounts print the 2023-24 hotel
total as "£3.0 billion". A record holds a number, so it would hold 3, and the evidence check
refuses a quote saying "3.0" as evidence for 3, because it cannot tell that from "3" inside "3.4".
The data layer holds a figure's value and not its precision.

### A stale claim about asylum appeals is corrected, 2 August 2026

**One sentence on `/asylum/` was false and is replaced.** It said "fewer than 7,000 appeals are
decided per quarter". Asylum and protection disposals passed 7,000 in the July to September 2025
quarter and were 7,799 in January to March 2026, so the sentence had been wrong for three
quarters. It was true when written.

**Nothing on this site could have caught it.** The sentence held no figure any record or series
point holds, so every longhand scan was blind to it by construction. It was found by opening
Ministry of Justice table FIA_2 while sourcing a different number.

**The word was ambiguous as well as stale**, which is why it is not simply updated. Appeals
disposed of were 7,799 and appeals determined at a hearing or on the papers were 4,088, one on
either side of "fewer than 7,000", so "decided" was answered by two different figures. The page
now says that 14,748 asylum appeals were lodged in the quarter and 7,799 were disposed of, both
cited from records, which is the comparison that explains why the appeal queue grows while the
decision queue shrinks.

**Three more figures on that page and its accommodation claim page become records.** The June 2023
backlog peak of 175,457, which the Home Office states as a peak in its own words; the end-2019
initial-decision queue of 51,228; and the appeals backlog a year before the current one, 50,976.
The last two were both written as "about 51,000", on different pages, for two entirely different
queues.

### The net migration fall gives the reader both ends, 2 August 2026

**No figure value changed. Two sentences did, on purpose.** They stated a difference nobody could
check against a source. They now state the two figures the difference is taken from, and the reader
can subtract.

On `/migration/`, the flows chart note read "net migration fell by around 517,000 while immigration
fell by around 429,000. The difference is emigration rising by roughly 87,000". It now reads "net
migration fell from 848,000 to 331,000 while immigration fell from 1,441,000 to 1,012,000.
Emigration went the other way, from 593,000 to 680,000". The same sentence on the
net-migration-is-arrivals claim page is rewritten to match; it would otherwise have been left
saying what the other page had stopped saying.

**Why the old wording could not stay.** Each of the three was arithmetic against a live value, so
no record could hold one: a record would have been a figure no publisher states, and freezing one
would have guaranteed it went wrong at the next revision. That is the same reasoning that removed
the `100,000` and `285,000` of this shape on 30 July.

**Five new records, and only because of where the sentence sits.** A chart note in a Nunjucks page
can cite a series point directly, so the `/migration/` half needed nothing. A markdown page cannot,
so the claim page's six values needed records: `migration/net-migration-2` already held one, and
the other five are new, each declaring the series point it must agree with.

### The migration page's applicant and dependant splits get records, 2 August 2026

**No published figure value changed and no sentence changed.** The four numbers in the reason
chart's bar notes, study main applicants and dependants and the work pair, are records the page
cites rather than text it types. They render the same characters, proved by diffing against a build
of `main`; the only difference outside the sitemap is the derived publisher count on
`/sources-and-method/`, where ONS goes from 13 to 17.

All four come from Table 4b of the ONS long-term international migration release for the year
ending December 2025, and the bulletin states all four in prose as well.

**The two pairs reconcile differently.** Study main applicants and dependants sum exactly to the
study total. The work pair sums to one thousand below the work total, which is rounding rather than
a missing category: the release's cover sheet says every estimate is individually rounded to the
nearest thousand while the calculations are done on unrounded numbers. The note the page already
carried about independent rounding is therefore the publisher's explanation, not this site's
inference, and both records now say so.

**`sitemap.xml` is sorted by URL.** It was emitted in Eleventy's collection order, which is date
order, and a page with no date takes its file's modification time, so a fresh clone produced the
same sixteen URLs in a different order. Nothing was ever wrong in the file; the order was noise in
the build-to-build diff this project uses to verify that a change altered nothing else.

### Three figures on the migration page get records, 2 August 2026

**No published figure value changed and no sentence changed.** Three numbers the page typed
longhand are now records it cites, so a release moving one moves the page. The rendered text is
identical, proved by diffing against a build of `main`; the only difference anywhere is the
derived publisher count on `/sources-and-method/`, where ONS goes from 10 to 13.

**`944,000` and `1,469,000`**, the highest twelve-month net migration and immigration estimates
ONS publishes, both in the year ending March 2023, become
`migration/net-migration-peak` and `migration/total-long-term-immigration-peak`. The bulletin calls
each a peak in its own words. That is a claim about the publication, so Table 1 of the accompanying
dataset was parsed directly instead: each is the largest of its 55 year-ending periods and the
maximum is unique. Both records say in capitals that a maximum is re-derived at every release
rather than carried forward.

**`272,000`**, the work-related immigration figure the page's 47% fall is measured from, becomes
`migration/work-related-immigration-previous-year`. It takes a record for the reason
`migration/net-migration-2` does: a prior-year figure is revised by the release that publishes it,
so freezing it in prose would put a superseded number beside a current one. ONS marks this one
revised in this release.

**The 47% itself is deliberately left as prose.** ONS publishes that percentage and a reader
following the chart's own source link finds it, which is the distinction that kept "Down 12%" on
the citizenship card. It does not reproduce from the two rounded ends, which give 46%, because ONS
computes it on unrounded figures. The record says so.

**Two parent records stopped restating figures that now have a home.**
`migration/total-long-term-immigration` carried the peak in its notes and
`migration/work-related-immigration` carried the comparison year.

### A sitemap, and an anchor on every heading, 2 August 2026

**No figure changed and no sentence changed.** Every changed line in the built site is a heading
gaining an id, or one of two new tags in the head, proved by diffing the site before and after.

**Every section of every page can now be linked to.** Two pages of seventeen carried a heading id,
the glossary and the sources page, both markdown and both using this project's `{#id}` idiom. On
the three theme pages, where the finding was raised, that idiom was never available: `{#` opens a
Nunjucks comment, so an anchor written the markdown way fails the build. The `heading-anchors`
transform now derives an id from the heading's own text where none is declared, which fixes all
fourteen pages at once and means a page added later cannot arrive without anchors. A declared
`{#id}` still wins. The page `h1` is skipped, its link being the page URL, and so is a heading
inside a `<figcaption>`, because the `<figure>` around it already carries an author-chosen id and
those titles name a period that moves at every release.

**`sitemap.xml` lists every built page but the 404**, generated from Eleventy's own collections
rather than typed. It found five pages hidden from it: the overview, the three theme pages and the
claims index all carried `eleventyExcludeFromCollections`, which nothing else in the repository
reads. `robots.txt` does not point at the sitemap yet, because writing that file is the launch step
and what it says is not decided.

**Two new build checks, both negative-tested.** The sitemap is compared against the pages the build
wrote, in both directions, so a page missing from it and a URL the site does not serve are both
errors. And no id may sit on two elements, which deriving ids from text makes worth asking.

**The 404 page has its own description**, having fallen through to the site strapline and been the
only page sharing one with the home page, and both schemes now declare a `theme-color`.

### Both glossary launch gates close, 2 August 2026

**No figure value changed. Two glossary entries are rebuilt, and both were launch blockers.**

**Grant rate.** The entry applied a cohort uplift its own record says not to add, called the later
figure "final outcome" where the Home Office says "latest outcome", attributed the gap to appeals
where the publisher says "following appeals and reconsiderations", omitted administrative outcomes
from the exclusions, and quoted "17 to 29 percentage points" with no window, which made it a fifth
site of a sentence given the publisher's 2007 to 2020 window at four others in PR #72. It now
states the basis and both exclusions, says a later rate exists and is a different measure counting
a different group over a different period, and links to the refused-asylum check rather than
restating its argument. The cohort range is quoted at four sites now, each with the window.

**Net fiscal impact.** The entry still said the estimate falls within "roughly plus or minus 1% of
GDP, a range that spans zero", the framing correction 1b retired on 27 July as statistically
invalid: the bound is the magnitude of separate studies, not an uncertainty interval around one
estimate. Both claim pages it links to carry a dated correction note saying they no longer do this,
so the glossary had been contradicting them for six days. It now carries their framing.

`last_reviewed` on the glossary is deliberately unchanged. It records what a review read, not when
a page was corrected, which is the precedent PR #54 set.

### The citizenship card stops publishing a percentage nobody can check, 2 August 2026

**No published figure value changed. Two more figures get records and one derived percentage is
dropped.** The card said "Applications rose 18% over the same period". Table Cit_01 does publish
that 18% in its own percentage row, so it was not invented, but it was unreachable: the card's
source link goes to the bulletin, which carries no application figure and no 18% at all, and no
record held 18, so every scan on this site was blind to it.

The card now gives both ends and lets a reader take the difference, which is this project's
settled pattern for a figure computed against live values:
**"Applications went the other way over the same period, from 263,440 to 312,063."** Both are new
records, `population/british-citizenship-applications` and `-previous-year`, read from Cit_01 and
evidenced with the table row.

**Reconciled rather than read**: each year's naturalisation and registration application cells sum
exactly to that year's total, 218,661 plus 93,402 and 184,039 plus 79,401, which is the same
independent confirmation the grants records got.

**"Down 12%" is deliberately left alone.** It is the one percentage on the card that a reader finds
by following the record's own source link, because the bulletin states it in prose.

### The ONS confidence convention is settled, and the series_ref guard stops trusting one field, 2 August 2026

**No published figure value changed, and the built site is byte-identical, proved by diff.**

The metrics graded every ONS long-term migration figure `provisional`; the two ONS series graded
per vintage, `official` up to 2024 and `provisional` for 2025. Two internally consistent
conventions that nothing reconciled. **The grade now follows the source rather than the vintage**,
so every point on the current ONS basis is `provisional`, 42 of them across three blocks, of which
39 moved here and 3 already were. The discontinued IPS block stays `estimated`, which is the same
convention holding rather than an exception to it. That matches the eight metrics and this site's own
definition of `provisional`, which names ONS net migration as its example. The publisher's
per-vintage marker lives in `ons_marker` alone: the four prose notes carrying it in
`migrationFlowsTimeseries.json` became that field, and the file-level sentence repeating it is
deleted. **Nothing a reader sees was ever affected**: a series point's grade renders nowhere.

**The `series_ref` guard compared `value` and nothing else**, which made it a live instance of the
pattern this project keeps finding, a check keyed on the one field that happens to agree.
`migration/net-migration-2` and the point it names held the same value and two different grades,
invisible to the mechanism built to stop a figure held twice drifting. It compares `value`, `unit`
and `confidence_level` now, and the run names the fields instead of saying the two "agree".
`lib/series.mjs` had been dropping `confidence_level` when projecting a point, so the check could
not have asked.

### The citizenship card's three figures get records, 2 August 2026

**No published figure value changed. Three figures the site published without a record now have
one**, so nothing on that card is a number the data layer cannot age.

`population/british-citizenship-grants-previous-year` (269,178, year ending March 2025),
`population/british-citizenship-grants-by-naturalisation` (165,429) and
`population/british-citizenship-grants-by-registration` (71,083), all read from **table Cit_01 of
the Home Office citizenship summary tables**, year ending March 2026 edition, fetched 2 August
2026. The home page card cites them instead of writing them out; the rendered text is unchanged,
because a citation renders the same characters the card already showed.

**The launch readiness review asked where 269,178 and 312,063 live, and the answer is Cit_01.**
Neither is on the bulletin page the parent record cites. That page states the 12% decrease behind
269,178 but carries no applications figure and no 18% at all, so for 312,063 it states neither the
number nor its change.
312,063 gets no record because no page publishes it; it is named in the parent record's notes with
its table instead. Two more figures in that family are on no current page either, the superseded
year ending December 2025 values, and both notes now say that the current edition revises that
period rather than reproducing what was published for it: citizenship from 235,782 to 236,239, and
settlement from 146,405 to 146,119.

**`settlement-grants` was re-read against table Se_02 of the settlement summary tables**, which
carries its value and both figures in its notes, so it declares that table and its `retrieved_date`
moves to 2 August 2026. Its value is unchanged.

**Reconciled rather than merely read**: naturalisation plus registration is 236,512 exactly, the
all-routes total the site already publishes, and the table's own "Change in the latest year" row
gives the difference between the two annual totals. The whole table row is transcribed in
`data/evidence/`, so a later reader can see which column each figure came from.

### The launch readiness review lands its mechanical half, 2 August 2026

**No published figure value changed.** A whole-project review ran ahead of launch, seven
dimensions with every finding adversarially verified, written up in
`docs/LAUNCH-READINESS-REVIEW.md` with the remainder in `docs/BACKLOG.md`. All eight home page
figures were verified against their live sources with verbatim quotes. What landed:

- **Every line chart's y-axis labels were clipped at the chart's left edge**, and the clipped
  remainders read as different, plausible numbers: 1,500,000 rendered as "500,000". The
  margins are now measured from the text, as the right margin already was, and the width
  estimate carries the calibration it was missing.
- **Three owner-approved corrections reached their unapplied siblings.** The "audited" label
  correction 1b retired for the NAO's £4.9 billion estimate survived in four reader-facing
  places and is gone; correction 1i's retired revision reasoning survived on three pages and
  is replaced with the corrected form; the PR #72 cohort correction now holds on the two pages
  that still attributed this site's reinstated-claims inference to the Home Office.
- **The asylum page's appeal rate carries its basis and period**: around 40% of asylum appeals
  determined in the quarter to March 2026, beside an annual refusal count, rather than an
  unqualified "40% of appeals".
- **Three tribunals records are regraded `official` to `provisional`**, as the publisher flags
  the quarter and as the same file already grades the returns records. Values unchanged.
- **The fiscal caveats in `data/` prose adopt correction 1b's framing**: the plus or minus 1%
  range is the pre-Brexit static studies summarised by the Migration Observatory, not "across
  studies".
- **A printed page gets its chart tables back.** Chrome hides a closed details element's
  contents beyond the reach of child display rules, and the print stylesheet then hid the
  summary too, so printing lost both. The supported `::details-content` route opens them, and
  where it does not exist the summary now stays visible.
- **The validator ties a record's `source_url` to its `source_id`**: the two were checked
  against the catalogue separately, so a record pairing one publisher's id with another's URL
  passed, and the release watch would have filed it under the wrong publisher. All 75 records
  and every series point pass; negative-tested in both directions.
- **The link check now reads page prose**, collecting external links written in sentences
  alongside the data-layer URLs, 56 distinct URLs against 50. The theme-file list has one home
  in `lib/series.mjs` instead of seven private copies, the `number` filter fails the build on
  a missing value instead of rendering an invisible blank, and a file's `lastUpdated` may no
  longer lag the newest record inside it.
- Nineteen glossary links gain the site's canonical trailing slash, the pre-launch banner
  becomes a named landmark, and the documents that had drifted from the code, the four-held-
  twice count, the three-collections claim, the series ageing sentence, agree with it again.

### The hotel figure is re-sourced to the publication that contains it, 1 August 2026

**The value did not change. The source was wrong.** £2.1 billion of spending on asylum hotels in
2024-25 was attributed to the National Audit Office's *An analysis of the asylum system*. That
report does not contain it: all 56 pages were downloaded and searched, and there is no "2.1
billion", no "5.77", and no line where "hotel" appears with "billion". The figure is real and
official and is in the **Home Office Annual Report and Accounts 2024-25, HC 1133, page 75**,
printed 17 July 2025. PR #73.

> "Asylum support spend was £4.0 billion compared to £4.7 billion in 2023-24. Of this, £2.1
> billion was spent on hotels in 2024-25, at an average of £5.77 million per day, compared to
> £3.0 billion spent on hotels in 2023-24 at an average of £8.3 million per day."

The mis-citation sat on a figure rendered in three places, including the home page, and no check
could see it, because every check here verifies that a figure names a source and none verified
that the source contains it. **The clue was inside the record's own notes**: "£5.77m per day"
appears in no NAO document.

**The two neighbouring figures were checked and are correctly sourced.** The £4.9 billion total
and the £3.4 billion accommodation and support figure are both verbatim in the NAO report, so
nothing cascaded.

**The next annual report will not update this figure.** The 2025-26 edition, HC 440, gives hotel
headcounts and no hotel spending total, no per-day rate and no unit cost. The only hotel money in
it is a £22.9 million constructive loss on a single contract. The report is annual; this figure is
not, and the record says so.

Adding the Home Office's annual accounts to the source catalogue moved a derived count on
`/sources-and-method/` from six irregular publishers to seven, where the names beside it are
written by hand. The sentence would have said seven and listed six, and the build would have
passed. The seventh name is now in the list.

### The sources page counts itself, 30 July 2026

**No published figure changed.** The five figure counts on `/sources-and-method/` are now
derived from the data layer at build time instead of being typed. Adding a record no longer
touches that page. PR #68.

Twice in three days a hand-maintained count on that page went wrong or had to be corrected by
hand: PR #61 fixed rows that had drifted, and PR #67 moved a row again by minting one record.
The page's subject is how this site's figures are maintained, which is the worst place on it to
keep a number nothing reads.

- **`lib/published.mjs` is the one home for the definition.** Reaching a reader means rendering,
  by one of five routes: a token in a markdown page, a `{% figure %}` shortcode, a chart bar's
  `ref` or a `| metric` summary, a dashboard card, or a token in the `data/` prose that renders
  to a page. A `figures:` front-matter entry is not a route.
- **A transform, not a filter, because the page is markdown.** Markdown templating is off
  site-wide so that `{{theme/id}}` is a citation rather than an expression, so a markdown page
  cannot call a filter the way the claims page calls `countWhere` for its direction split.
  `{count:ho-immigration-stats}` uses the marker-and-transform idiom `{caption}` and `{#anchor}`
  already use, and numerals go in the table while the prose sentence spells numbers to ten, as
  the site's own `inWords` rule does. "The other fifteen" now reads "The other 15".
- **The scan reads the source, and `check-build.mjs` closes it at the far end**, comparing the
  refs it counted against the refs in the built HTML **in both directions**, with comments
  stripped at both ends. Six of the 46 cannot be compared that way, because a chart bar and a
  dashboard card render a value with no ref beside it, and every passing build says so.
- **Only the three cadenced publishers can be named by a marker.** Any other key is refused: a
  typo landing on a real publisher would render a plausible wrong number beside a row naming a
  different one, which is what the first negative test for this did by accident.

**What two readings found, and the branch shipped none of it.** The scan was stricter than the
renderer it modelled: `resolve-citations` accepts `{{ theme/id }}` with spaces, the scan did
not, so a citation written that way would have reached a reader and been counted for nobody,
and the check at the far end ran one way only and could not have seen it. It counted a chart
bar left inside a Nunjucks comment during a rework, and a citation inside an HTML comment,
which `resolve-citations` renders into the comment so that both ends confirmed a figure no
reader can see. It counted a `{% figure %}` in a markdown page, where that syntax ships as
visible junk rather than rendering. With both probes applied, the pre-fix branch printed
"47 of 75" and passed every check green, which is the defect this work exists to remove,
reintroduced by the work itself.

The publisher names in the sentence under the table are still prose, so the count there is
derived and the list beside it is not. That is in the backlog rather than fixed, because
deriving it means either catalogue wording on a page that reads as prose, or six display names
maintained by hand somewhere else.

### Visitor visas become a record, 30 July 2026

**2,241,997 for the year ending March 2026**, up 4% on 2,157,064. The site published this on
two pages as "over 2.2 million" and held it nowhere but inside another record's notes, which is
the same shape as the 627,000 in PR #58. PR #67.

Source: Home Office, Immigration system statistics, year ending March 2026, visas summary
tables, **table Vis_01**, read from the `.ods` rather than from a bulletin, and quoted in
`data/evidence/ho-immigration-stats-year-ending-march-2026.json`.

- **Reconciled against a total this site already publishes**, not just against its own source.
  Vis_01's 3,040,475 total entry clearance visas, less 2,241,997 visitor and 19,853 transit,
  is exactly the 778,625 held as total entry clearance visas granted excluding visitor and
  transit, and the seven route components sum to the same number independently.
- **Neither rounding survived.** "Over 2.2 million" on the glossary and the migration page now
  read 2,241,997, as the small-boats denominator did in PR #60.
- **The parent record no longer restates it.** Its notes said "Excludes 2,241,997 Visitor and
  19,853 Transit visas"; the visitor half is now held once, where a figure belongs.
- **`/sources-and-method/` moves with it**, Home Office 18 to 19, derived from the five routes
  a ref reaches a reader by rather than incremented, and confirmed by reproducing every other
  row of that table unchanged.
- `UNRECORDED_BASELINE` falls 33 to 31, the first two of the eleven scale-word figures.

### Figures written in words are scanned, 30 July 2026

**No published figure changed**, and the built site is byte-identical to before, proved by diff.
PR #66.

Every value scan in `validate-content.mjs` matched digits and only digits, so "2.2 million" and
"£1.3 billion" reached none of them: not comma-grouped, so neither errored, warned nor listed.
That is how this site writes its largest numbers, the population, the ten-year accommodation
contracts and the daily cost figures.

- **The comparison is at the unit's scale.** A record of 4.9 with unit `£ billion` is 4.9 billion
  pounds, so "£4.9 billion" in prose is that figure and is reported once, by the existing unit
  scan, rather than twice. A record of 20 with unit `£ per night` is not, so "£20 billion" is
  still reported rather than silenced by it.
- **A value that equals a record warns rather than fails, and the difference is the remedy
  rather than the confidence.** A token renders `toLocaleString`, so citing "10.7 million" would
  put "10,700,000" on the page. Two are live, the foreign-born card in `dashboard.json` and the
  third key caveat in `meta.json`, and both are the same record.
- **Eleven report lines the data layer never recorded became visible**, ten distinct figures
  with the visitor-visa one on two pages, so `UNRECORDED_BASELINE` rose from 22 to 33. It is the
  ratchet's only step up and the only one it should take: nothing arrived, a scan started
  looking. Three of the eleven are a daily cost divided out of a cited
  annual figure, the arithmetic-against-a-citation pattern PR #55 was recorded as having
  emptied. It emptied the comma-grouped half of it.
- **Three controls run on every invocation**, because a branch that reports rather than fails
  would otherwise print a shorter list and read as progress when its matcher broke. One probe is
  the real wrapped sentence from the costs page, where the number and the word "million" sit on
  different lines.

A second model found the defect that mattered, in the three lines written to stop one figure
being reported twice. The guard asked for "£" plus the number whatever the prose said, so a
figure carrying no currency sign at all, "3 billion" of anything, was answered by a record of
3 £ billion and silenced completely: no error, no warning, not even a line in the report. The
input that makes it serious is the £ dropped from "£4.9 billion", the slip this site has already
shipped once. Two self-critiques had read that guard and seen only its precision. The skip now
requires the prose to have written the £, and a control pins that.

What it still does not read is printed on every run: "2 200 000", "two million", "£1.3bn",
"2.2 thousand", and front matter, where one claim's short answer carries a rounded figure.

### The sources page counts itself correctly, and publishes a third limit, 30 July 2026

**No published figure changed.** What changed is what the page says about how many there are,
and every number of it was wrong.

A published figure is now defined as a record whose ref reaches a reader by any route: page
prose, a chart config, a front-matter dependency, or a dashboard card. That gives 45 of the 74
records, with 29 held as unpublished reserve.

- **Home Office 13 becomes 17, ONS 7 becomes 10**, and the Ministry of Justice figure of 2 was
  the only one that was right.
- **"The other fourteen" becomes "the other sixteen"**, from six publishers rather than four.
  The two missing were the Independent Chief Inspector of Borders and Immigration and ONS
  population estimates, both added by corrections 1c and 1a while the prose beside the source
  catalogue was left alone. A reader who scrolled saw the page contradict itself.
- **"No claim currently carries one" is removed.** Three claims carry a correction note, and a
  hand-maintained count that nothing reads is what produced every error above.

**The third limit.** The page now says that no real screen reader has been run over it: the
accessibility checks are an automated WCAG 2.2 AA audit on every page plus a reading of the
accessibility tree that assistive technology consumes, and that is not the same as someone
listening to a page. The section had opened "Two limits" and framed them as being about where a
number comes from, so both had to change before an accessibility limit could sit in it.

One number on that page is deliberately untouched: "the most recent full cycle took twenty-seven
days" is a statement about a past cycle that cannot be verified from the repository.
### Detected unauthorised arrivals become a record, 30 July 2026

**43,806 for the year ending March 2026**, a figure the site had only as prose inside another
record's notes, as "around 44,000". Small boats are 89.6% of it, where that note said "about 90%".
Neither rounding survived contact with the source.

Source: Home Office, Illegal entry routes to the UK detailed dataset, table `IER_D01`, read from
the .xlsx. **Calculated, and the record says so:** the Home Office publishes this table by quarter
and by calendar year and states no year-ending-March total, so it is summed over 2025 Q2 to
2026 Q1 across all four methods of entry, with every quarterly component quoted in
`data/evidence/ho-irregular-entry-year-ending-march-2026.json`.

- **Checked twice, and the second check was free.** The row-level `Data_IER_D01` sheet reproduces
  43,806 independently of the pivot, and the small boats component comes to 39,271, which is
  exactly what this site already publishes for that period from the Commons Library briefing. That
  briefing refuses automated fetching, so this gives that figure a primary source it did not have.
- **The page states what the figure cannot do.** Detected means detected: it cannot count anyone
  nobody found, so it is a floor and not a total.


### Non-EU+ long-term immigration becomes a record, 30 July 2026

**627,000 for the year ending December 2025**, a figure the site published on two pages while
holding it nowhere: it existed only as prose inside the notes of the record for total
immigration. The next ONS release would have made it wrong in both places with nothing to say so.

Source: ONS, Long-term international migration, provisional, year ending December 2025, Table 1
of the accompanying dataset, read from the .xlsx rather than the bulletin. "Immigration, YE Dec 25
P: All Nationalities 813,000; British 110,000; EU+ 76,000; Non-EU+ 627,000". Evidence in
`data/evidence/ons-ltim-year-ending-december-2025.json`.

- **Reconciled, not just located.** The three nationality groups sum exactly to the 813,000 total
  the site already publishes, which is what establishes the basis and the period rather than the
  figure on its own. The bulletin states the same number twice, so this is a case where the
  narrative and the table agree.
- **The parent record's notes no longer restate it.** One figure, one home applies inside the
  data layer as well as on a page, and a note repeating a value that now has a record is exactly
  the drift that rule exists to prevent.


### People claiming asylum in 2025 becomes a record, 30 July 2026

**100,625 for calendar year 2025**, a figure the site already published as "around 100,000" on
two pages without holding it anywhere. It was a live number rounded just enough to slip past the
scan that refuses a longhand record value, in a sentence whose whole point is that it is of
similar magnitude to the support figure beside it.

Source: Home Office, Immigration system statistics year ending March 2026, Asylum summary tables,
table `Asy_00a`, read from the .ods rather than the bulletin. "People claiming asylum, 2025:
100,625". Evidence in `data/evidence/ho-immigration-stats-year-ending-march-2026.json`.

- **Held twice on purpose.** It is also the 2025 point of the asylum applications series, so the
  record declares `series_ref` and `validate-data.mjs` refuses a mismatch. That was the only
  way to cite it from a Markdown page: the `at()` filter works in a chart summary and nowhere
  else, which the validator says when it refuses a series value written longhand.
- **The other half needed no record.** "around 97,500" was the support figure, which the glossary
  already cited and the claim page did not. An inconsistency between two pages rather than a gap
  in the contract.


### The update prompt, and a tracking rule that did not look down, 30 July 2026

**No published figure changed.** `docs/prompts/update-from-release.md` is phase 3 of the update
automation scope: a versioned prompt that drives a by-hand update, names the refusals, and sends
the assistant to the runbook for the procedure rather than carrying a copy of it. It refuses
series work outright, which costs two of the three cadenced releases, ONS and the Home Office
quarterly, and is the accepted price of not omitting it silently. Not yet exercised against a real release, and it says so.

Building it exposed a defect in an older check. `validate-content.mjs` required every planning
document in `docs/` to be referenced from the backlog, and did not descend into directories, so
`docs/prompts/` was the first subdirectory and its contents were invisible to the rule whose whole
purpose is that a scope cannot be written and forgotten. The scan is now recursive and matches on
the path relative to `docs/`, so a nested document cannot be satisfied by a reference to a
same-named one above it, nor inherit a top-level exemption.

### The by-hand update runbook, 30 July 2026

**No published figure changed.** `docs/UPDATING-DATA.md` is the procedure for moving the site
onto a new release by hand, written before the assistant-drafted version so that the job can be
done before it is delegated. `docs/UPDATE-AUTOMATION.md` phase 3 now points at it by path and
heading instead of carrying its own four-field copy, which was wrong in four clauses.

Two things it turned up about this repository rather than about the procedure. The first draft
never mentioned this file, while `/sources-and-method/` promises readers that every change to a
published figure is recorded here with its reason and source; that omission would have made the
trust page false one update later. And the *Reference periods do not line up* table on that same
page is introduced with "At the last update", so any of the three cadenced updates falsifies a
row of it and no check reads a period label. It is now the one piece of page prose an update is
told to edit.

### A correction inside an edition is now watched for, 30 July 2026

**No published figure changed**, and the built site is byte-identical to before, proved by
diff. PRs #48 and #49.

A correction the publisher makes *inside* an edition leaves the edition slug alone, so the
release notifier reports the source as current and is right to. No publication cadence implies
one either. That was the one channel through which a wrong number could sit on this site
indefinitely, and nothing read it.

- **14 records and 2 series files now declare `table_reference`**, the publisher tables behind
  the figure, taken from the prose that already named them. `validate-data.mjs` holds the
  declaration to the prose in both directions: a table named and not declared is one the watch
  cannot see, and a declaration nothing names is a string nobody can check.
- **`check-releases.mjs` reads the Home Office data-tables change history** and matches it
  against those declarations. 16 entries, 3 naming a table identifier, 1 naming one of the
  twelve this site declares: the 1 June `Vis_01` correction. It reports a figure only where
  that figure's own `retrieved_date` pre-dates the correction, so it is stateless and clears
  itself when someone re-reads the figure. Today it reports current.
- **It reports and never gates**, like the notifier it sits inside, because a corrected table
  may not touch the row this site publishes. The last one missed by a single row.
- **What it cannot see is printed on every run**: most change-history notes name their tables
  by title rather than by identifier, a `table_reference` says which table and never which page
  publishes it, and the comparison is by whole UTC days.

A second model reviewing the branch found the defect that mattered: the series clearing key,
the envelope's `lastUpdated`, was the only date in the data layer reaching a comparison without
passing `isRealDate`, so a prose date would have sorted above every ISO one and reported every
correction to that series as already handled, for ever.

`docs/HANDOFF.md` also now records that `main`'s history is truncated: its root commit is
parentless and everything before PR #42 is a separate history, surviving on the branch
`history-to-pr-41`.

### The series files join the source catalogue, 28 July 2026

**No published figure changed**, and the built site is byte-identical to before, proved by
diff. Each of the four series files now declares a `source_id` on its envelope, the way every
metric already did, and `validate-data.mjs` requires it and checks it resolves.

It closes a hole found by critiquing the update prompt for a fault the release notifier turned
out to share: the notifier watched 71 records and none of the 100 series points, which are
replaced wholesale on release. Two of the four series have no metric declaring a `series_ref`
either, so a series file left on a superseded edition would have been invisible to every check
here. The notifier now reads them, and catching that case is one of its negative tests.

**The primary series only.** A companion block is deliberately a different vintage:
`netMigration.historical` is the discontinued series at its 2020 vintage, and reading companion
blocks would report that file behind for ever.

### The release notifier, 28 July 2026

**No published figure changed.** `scripts/check-releases.mjs` asks each watched source which
edition it has published, and compares that with the edition every record cites. Until now
nothing detected that a release had happened: the staleness check ages a figure against its
source's cadence, which is a guess, and silent staleness is the top risk in the register.

- **It compares editions, not dates.** A release is identified by the month and year in its
  URL, which the records already store. The date comparison the scope carried would have
  alerted the first time it ran and been wrong, because a Home Office page was edited on
  16 July without anything being published.
- **It compares every cited edition, not the source's newest.** A per-source answer reads as
  "current" while one figure sits a release behind, which is what happened to the EU
  Settlement Scheme figure corrected above. Replaying that case is one of the negative tests.
- **A route that matches no document fails loudly.** Both series have been renamed once
  already, `immigration-statistics-` to `immigration-system-statistics-` and
  `tribunal-statistics-` to `tribunals-statistics-`, and an empty match would otherwise read
  as "no newer release".
- **Sources with no route are named, not skipped**, with the cadence the catalogue records
  beside each, because a source nobody watches is not a source that is up to date.
- **Not established, and said on every run:** that a release which kept its slug has changed
  anything. Corrections between editions land on the data-tables page, whose change history
  names the exact table, and nothing reads that yet.

### EU Settlement Scheme settled status grants, 28 July 2026

**370,535 for the year ending March 2026**, replacing 354,647 for the year ending December
2025. The figure was a release behind: every other Home Office figure on the site had moved to
the March 2026 edition and this one had not. Found while re-verifying the release notifier's
endpoints, and neither existing check could see it, because the staleness check ages
`retrieved_date` and 17 June is well inside a quarterly window.

Source: Home Office, Immigration system statistics, year ending March 2026, settlement and
citizenship. "Of these, 71% (370,535) were settled status grants under the EUSS". Evidence in
`data/evidence/ho-immigration-stats-year-ending-march-2026.json`, the first entry written
under the contract added below.

- **The two editions count the same thing**, which the release does not state and the
  arithmetic does. Both are `EUSS_QTR` settled conclusions plus the automated-grants estimate:
  270,235 plus 100,300 for the year ending March 2026, and 267,977 plus 86,670 for the year
  ending December 2025. Recorded in the record's notes, because the published figure appears
  in the bulletin narrative and in no summary table.
- **The note beside the figure was stale too**, saying 4.4 million grants since 2018 where the
  release now says 4.5 million. Nothing checks prose about a figure, which is a published
  limit of this site.
- **No page cites this record**, so no reader saw the old value and nothing a reader sees
  changed. Proved by diffing the built site, not by reading the change.

### The evidence check, 28 July 2026

**No published figure changed.** `scripts/check-evidence.mjs` compares the data layer against
`origin/main` and requires any metric whose value moved, and any metric that is new, to be
declared in `data/evidence/` with a quote from a fetched source containing that value. CI fails
without one. It is the mechanical half of what the sources page promises a reader, that no
figure appears here because a model asserted it: a fabricated value cannot appear in a quote
taken from a real page. Eight fabricated figures reached this repository once and a reviewer
caught them. Nothing else would have.

- **A derived figure appears in no source**, which is what makes it derived, so it quotes its
  inputs and states the arithmetic instead. The exemption is keyed on `confidence_level`
  rather than a list of refs: the derived figures went from one to three in the week between
  this being scoped and being built, and a hard-coded list would have required two of them to
  quote a value nobody publishes.
- **The evidence files are committed and kept**, as the audit trail. Entries are matched, never
  validated wholesale, so an entry naming a figure since renamed stays as history rather than
  failing a build until someone deletes the trail to get a green run.
- **It fails rather than skipping when it cannot see the base branch.** A comparison against
  nothing finds no changed figure and would report that as a clean run. On a push to main,
  where the base and `HEAD` are the same commit, it says that rather than announcing that no
  figure changed.
- **Not covered: the four series files.** Their 100 points are replaced wholesale on release
  under the single-vintage rule and carry no evidence at all. The check counts the changed
  files and says so on every run.

### Citing a series point, 28 July 2026

**No published figure changed.** Twelve numbers that had been typed by hand into chart
summaries and notes are now resolved from the series files at build time. That was checked by
diffing the built site against the same build before the substitutions: byte-identical across
all 16 pages, so every one renders exactly what it replaced.

- **Four figures were held twice**, as a headline metric and as a point in a series, with
  nothing reconciling them: `migration/net-migration`, `net-migration-2`,
  `total-long-term-immigration` and `total-long-term-emigration`. All four agreed, and a
  release revising one and not the other would have published two different official values
  for the same measure. Each metric now declares a `series_ref` and `validate-data.mjs`
  refuses the mismatch. An undeclared overlap is reported for review on every run.
- **An `at(year)` filter** cites a series point inside a chart summary, where a shortcode
  cannot go. It throws on a year the series does not hold.
- **A series value written longhand now fails the build**, on the same terms as a record
  value. Three of the twelve were in chart notes rather than summaries and had never been
  counted; the scope had looked at summaries only. A fourth match, `285,000` in the
  `migration.njk` note, is the size of the 2022 revision and only coincides with the 2017
  point of the discontinued series. It is declared rather than cited, because citing it would
  have put an unrelated figure in that sentence.
- **Fixed: `historical_literals` never worked from a content page.** It was split on commas,
  so a comma-grouped value became two junk exemptions and the real one was never exempted. No
  content page had ever used it, so nothing had been silently exempted. Semicolons only.
- **Fixed: a citation missing `| number` shipped an unformatted figure.** `at` returns the raw
  value, so `45537` reached the built page with `validate` and `build` both green. Found by
  critique after the work was otherwise finished, and confirmed by watching it happen. Every
  `at()` must now pass through `| number`.

**Changed, what the site says about itself.** `/sources-and-method/` listed three things the
checks do not establish. The second, that values quoted from a long-run series are not
individually cited, is no longer true and is removed. The first now carries the limit that
replaces it: a citation fixes the value and not the sentence, so a summary quoting the right
number against the wrong year still builds.

### Pre-publication review corrections, 27 to 28 July 2026

The review was conducted on 27 July 2026 and its findings became corrections 1a to 1i, all
of which have now landed. **This does not record the review as passed**; that decision, and
the closing steps behind it, are tracked in `docs/BACKLOG.md`. The review itself is in
`verification.txt` at the repository root.

**Added, figures**

- `asylum/asylum-administrative-outcomes`, 5,931 people for the year ending March 2026.
  Summed from the Home Office Asy_D02 pivot over 2025 Q2 to 2026 Q1, because the figure
  appears on no HTML bulletin. The same four quarters reproduce the published 79,719
  refusals, 16,901 withdrawals and 48,581 grants, and a grand total of 151,132, which is how
  the basis and period were confirmed rather than assumed.
- `asylum/people-in-asylum-accommodation`, 93,653 as at 31 March 2026, `confidence_level:
  calculated`. The Home Office publishes the two components and the support total, but not
  this sum.

**Fixed, category and basis errors**

- The initial-decisions chart included withdrawals under the title "Initial decisions by
  outcome". A withdrawal is not an initial decision, so it is retitled "Initial decisions and
  withdrawals". Its summary described 16,901 as claims; the figure counts people, including
  dependants. The three bars were also presented as an exhaustive breakdown and are not.
- Asylum-related immigration, 88,000, was labelled "asylum and humanitarian" on the
  migration chart and the claim table. ONS reports those as separate categories, so the
  label understated the combined figure and misstated the asylum one. Now "asylum
  applicants", with humanitarian named separately at about 6%.
- The non-EU+ definition described an arrival category. It is a nationality grouping, and
  the previous wording named the EEA rather than ONS's EU plus Norway, Iceland,
  Liechtenstein and Switzerland.
- The claim about asylum accommodation answered with the 97,519 support total. That figure
  includes 3,866 people receiving subsistence only and no accommodation. The same conflation
  existed on the asylum page and was fixed there too.

**Fixed, invalid comparisons**

- A sentence applying the historical cohort uplift to the current 39% grant rate is deleted.
  Home Office note 48 on that table states its initial rate "will not match the grant rate in
  the 'initial decisions' dataset as they relate to a different cohort of initial decisions".
  The same reasoning existed in three places, including the notes on the grant-rate record,
  where it would have instructed the next editor to reintroduce it. It is replaced with a
  refutation valid on the same table: between a fifth and a half of each 2010 to 2020 cohort
  ended without a grant.
- "The 2022 estimate has moved by more than 120,000 across revisions" understated the case.
  It has moved by 285,000, from 606,000 when first published on 25 May 2023 to 891,000, 47%
  higher.
- The net migration peak of 891,000 was unqualified. It is the highest point on the
  calendar-year series shown; the full rolling series peaks at 944,000 in the year ending
  March 2023.
- "The queue grew steadily through the 2010s" was false on the people basis, which fell from
  22,898 at the end of 2014 to 22,147 at the end of 2015.

**Changed, terminology and disclosure**

- "Final grant rate" is now "latest recorded grant rate". **Corrected 31 July 2026, PR #72:**
  this entry called that phrase the Home Office's own label. It is not one. The publisher's
  terms are "latest outcome" and "latest decision", and searching the bulletin for "latest
  recorded outcome" returns nothing. "Appeals heard" is now "appeals determined at a hearing or on the papers", and the
  denominator is disclosed: of 7,799 asylum and protection appeals disposed of in the
  quarter, 52% were determined, 35% withdrawn, 6% struck out and 6% invalid or out of time.
- The refused-asylum claim's front-matter source is now "Home Office; Ministry of
  Justice/HMCTS", and the page discloses its three mixed reference periods and the
  provisional latest quarter.
- "Immigrants pay far more in tax than they cost" drops the intensifier. No attributable
  example of the stronger wording could be supplied without breaking the published rule
  against attributing claims to named people.
- Two claim pages now disclose that no published example of the claim in those exact words
  was found.

**Not changed, and deliberately**

- The review's 35,000 for humanitarian immigration is not written anywhere. The ONS bulletin
  gives only the 6% share, so the share is what the pages carry.
- The review's word "destitution" is not used. The two Home Office pages fetched put the
  test as being homeless or without money for food.
- Two figures that looked wrong against the Ministry of Justice bulletin were left alone
  after the primary tables showed they were right. The bulletin prints 39% allowed and 61
  weeks for the whole immigration chamber; tables FIA_3 and T_3 give 40% and 67 weeks for
  asylum and protection.
- `last_reviewed` is unstamped on every page, per `docs/BACKLOG.md`.

### Changed, data contract

- Every metric now carries `id`, `geography` and `published_date` in addition to the
  previous ten fields. `id` gives templates a stable handle that survives quarterly
  updates; `geography` was previously visible only in prose, which hid the England-only
  scope of the NHS and social care workforce figures.
- `date` is now defined as the end of the period covered. Eight figures previously filed
  under their publication date have been corrected: the three National Audit Office
  spending figures (were 2025-12-10, now 2025-03-31 for financial year 2024-25), the two
  asylum accommodation cost figures, and the Skills for Care workforce share. Any chart
  sorting on `date` was placing these up to nine months late.
- `dashboard.json` no longer copies values from the theme files. Its six cards and four
  supporting denominators now hold a `ref` into the theme file that owns each figure.
  Previously the same figure existed in two places and nothing detected drift between
  them, so a quarterly update that missed the dashboard would have published two
  different official figures for the same measure.

### Fixed, figures

- Net fiscal impact of immigration is no longer stored as `value: 1`. It is a range
  spanning zero (roughly minus 1% to plus 1% of GDP, depending on method) and was
  encoded as a point estimate that any metric card would have rendered as "1% of GDP", the exact misuse this project exists to prevent. It now uses `value_type: "range"` with
  explicit bounds and a null value, and the validator rejects any attempt to flatten it.
- The four dashboard supporting denominators (UK population, foreign-born population,
  immigration, emigration) were published with no source, date or confidence level, in
  breach of the project's own stated contract. Dividing two of them gave a foreign-born
  share of 15.4% against the 16% published two objects away in the same file, because
  they came from different vintages. All four now reference the fully sourced metrics
  that already existed elsewhere in the data layer.
- Net migration figures for 2021, 2022 and 2023 were graded `estimated`, which the
  project's own taxonomy reserves for pre-2021 figures on a non-comparable methodology.
  They are current published official ONS estimates and are now graded `official`.
- Unit normalised: asylum system cost was `£ billion per year` on the dashboard and
  `£ billion` in the theme file.

### Fixed, live figures restated in prose now cite the record

Reviewing the sub-100 unit-qualified warnings figure by figure, rather than trusting the
stored note that called all fourteen coincidences, found three live values written
longhand beside the tokens that already cited them on the same page. Each would have
drifted from its own token on the next release. They now cite the record throughout
(#28, #30).

- `refused-asylum-seekers-are-eventually-recognised`: the initial grant rate (39%) and the
  appeal success rate (40%), current Home Office and Ministry of Justice figures, were
  restated longhand in the discussion below the tokens citing them.
- `nineteen-per-cent-born-abroad`: four references to the 2021 Census foreign-born share
  (16%). Two 16% figures stay longhand by design: the "16.0%" comparison against "one in
  six is 16.7%" needs a decimal a token cannot render, and the front-matter short answer
  flows into a meta description the citation transform is not verified to reach.

The warning count fell from fourteen to eleven, and each remaining one is a coincidental
value match against an unrelated metric. The README count was corrected to match (#29, #30).

### Added

- `LICENCE`: MIT for code and original writing; Open Government Licence v3.0 attribution
  for the Crown copyright material the data layer reproduces. The repository was public
  with no licence at all, which is the opposite of the transparency the project claims.
- `.github/workflows/validate-data.yml`: the data contract now runs on every push and
  pull request. It was previously enforced only by remembering to run it.
- `package.json` so the check runs as `npm test`.
- This changelog.

### Fixed, net migration timeseries rebuilt after verification against ONS

The series was flagged `BLOCKED, DO NOT PUBLISH` on 22 July 2026 and has now been replaced.
What was wrong:

| Year | Held | Current basis | Discontinued basis | Note |
| --- | --- | --- | --- | --- |
| 2016 | 345,000 | 249,000 | 249,000 | Matched no ONS figure in any vintage. First publication was 248,000 |
| 2017 | 275,000 | 208,000 | 285,000 | Matched neither basis |
| 2018 | 275,000 | 276,000 | 260,000 | Matched neither basis, though within 1,000 of the current one |
| 2010 | 252,000 | not published | 256,000 | Pre-Census-revision original, superseded |
| 2015 | 329,000 | 303,000 | 332,000 | An adjusted-series value sitting among unadjusted ones |
| 2019 | 271,000 | 184,000 | 313,000 | An adjusted-series value; the two bases differ by 129,000 here |
| 2020 | omitted | 93,000 | not published | ONS does publish this on the current basis |
| 2021-2023 | 488/764/872k | 467/891/848k | not published | Superseded; 2022 had moved by over 120,000 |

Only 2011-2014, 2024 and 2025 were correct as held.

The underlying fault was structural: one array silently mixed at least three ONS vintages,
so charting it would have drawn a line no ONS publication supports.

The replacement holds two explicitly separate series. The primary is ONS's current
new-approach basis, 2012-2025 including 2020, every point from the single 21 May 2026
release, each value quoted verbatim from Table 1. The secondary is the discontinued
IPS/LTIM series 2010-2019, labelled superseded and kept only because 2010 and 2011 exist
on no other basis and readers will meet those figures in older coverage.

The comparability break is recorded at June 2021, per ONS's current guidance, not at 2020
as the old file assumed. Confidence levels now follow ONS's own markers: 2025 provisional,
2024 revised, earlier years unmarked in this vintage.

### Added, three timeseries and eight metrics

All verified against primary sources on 22 July 2026, each value carrying a quoted table
cell or sentence.

- `asylumApplicationsTimeseries.json`: applications 2010-2025, calendar years, people basis
  throughout (table Asy_00a).
- `asylumBacklogTimeseries.json`: initial decision backlog 2010-2025, end-December stock, on
  both the people and cases bases, 64,426 against 48,723 at the end of 2025, the same queue
  counted two ways.
- `migrationFlowsTimeseries.json`: long-term immigration and emigration 2012-2025, the two
  gross flows behind net migration.
- Returns, previously absent despite being a specified homepage card: enforced (9,723),
  voluntary (29,284), the combined total (39,007, calculated, since the Home Office publishes
  only a rounded 39,000), asylum-related (11,918), and refused entry at port (17,623, held
  specifically to stop it being folded into the returns total).
- Initial decisions by outcome, previously trapped inside a prose note: decisions total
  (128,300), refusals (79,719) and withdrawals (16,901).

### Changed, figures moved to year ending March 2026

Visa, citizenship and settlement figures were being presented as latest while a newer Home
Office release existed. Entry clearance 809,407 to 778,625; sponsored study 426,471 to
409,954; work 261,112 to 252,775; Health and Care main applicants 13,286 to 10,509; family
66,610 to 62,470; citizenship 235,782 to 236,512; settlement 146,405 to 152,306.

### Investigated, Afghan resettlement total is correct

The three scheme figures sum to 38,587 against a stated total of 38,617. Neither is wrong:
the Home Office records 30 people under the programme with scheme name unknown, and states
that breakdowns exclude them while totals include them. No value changed; the explanation is
now in the metric's notes. Also recorded there: the Home Office calls the third route the
Afghanistan Response Route on its topic page and the Afghanistan Relocation Route in its own
table Res_01.

### Added, the first six claim checks

`content/claims/` now holds six drafted claims, meeting the section 17 launch gate of at
least five checked against definitions and data.

Claims cite live figures by token (`{{theme/metric-id}}`) rather than hard-coded numbers,
so a figure updated in `data/` updates in every claim citing it, and a claim citing a
deleted metric fails the build rather than publishing a stale number. Historical
illustrations stay as literals, labelled, because they are arguments about the past.

`scripts/validate-content.mjs` added and wired into `npm test` and CI. It checks front
matter, that every token resolves to a real metric, that every cited figure is declared so
a data update can find the claims it affects, that no claim has gone unreviewed for more
than twelve months, and the two-thirds balance rule.

**The balance rule failed on the first run.** The five claims specified for launch ran four
to one in one direction, 80%, against a two-thirds limit written into the same document
hours earlier. A sixth claim was added rather than one of the five dropped, since each
corrects a distinct class of error and cutting one to hit a ratio would game the rule
rather than satisfy it. The set now runs four to two. Recorded in foundation section 15
rather than quietly corrected, because the failure is evidence for making the constraint
mechanical instead of trusting it to review.

### Added, the glossary

`content/glossary.md`: 23 terms in five groups, covering the eight specified in foundation
section 8.2 plus the terms needed to read this site's own figures. Cites live figures by
token on the same contract as the claims.

It grew past eight because the original list could not carry the site's caveats. Flow versus
stock and people versus cases account for most misreadings in this subject. Backlog became a
table rather than a definition, because the initial decision queue has fallen sharply while
the appeals queue has risen to a record, and one number for "the backlog" can be right about
one and wrong about the system.

`validate-claims.mjs` becomes `validate-content.mjs` and now checks the glossary too: tokens
resolve, cited figures are declared, every term has a stable anchor so claims can link to it,
internal links resolve, and every term says what the word does NOT mean, a definition that
leaves the misreading intact has not done the job.

**A bug the negative tests caught.** The first version of the glossary checks ran after the
error report and `process.exit`, so every glossary error was collected and silently
discarded: a broken page passed as green. Found only because each new check was tested
against a deliberately broken copy rather than assumed to work. Reporting now happens last,
with a comment recording why.

### Fixed, defects in the first draft of the content

Found by auditing the content against the data layer rather than re-reading it.

- **Three currency tokens had no £.** `{{fiscal/government-spending-on-the-asylum-system}}
  billion` renders as "4.9 billion", not "£4.9 billion". The token contract was never
  actually specified, which is why this was possible: a token renders the formatted value
  and nothing else, and the author supplies the unit. Now documented and checked.
- **Three live values were hard-coded longhand**, silently opting out of the staleness
  protection the token system exists to provide, including "now stands at 331,000", a
  figure that has already been revised twice and will be again.
- **No claim linked to the glossary.** The validator required every term to carry an anchor
  "so claims can link to it" while no claim linked to anything. All six now link, and the
  targets are checked.

Three new check classes, each catching a defect that had already occurred: units on tokens,
range metrics cited as points, and live values written longhand. Plus glossary link
resolution across files.

One negative test initially reported as passing because the test string did not match the
file, so the check was never exercised. Re-run correctly, it caught the defect. Worth
recording: a negative test that does not fail proves nothing until you confirm it actually
broke what it claimed to break.

### Added, sources and methodology page

`content/sources-and-method.md`, meeting the section 17 launch gate. Covers what the site
is and is not, the source catalogue, the data contract in plain terms, confidence levels,
the cross-cutting caveats, why reference periods do not line up, the update commitment,
corrections, what the site does not cover, how it was built, and reuse terms.

Structural blocks, the source catalogue, confidence levels and key caveats, render from
`sources.json` and `meta.json` via `{{> partial }}` syntax rather than being restated in
prose, so the page cannot drift from the data it describes. The validator knows the set of
renderable partials and rejects unknown ones.

Two sections are deliberately unresolved and marked as such on the page. The **update
commitment** proposes fourteen days from each release but needs the owner's sign-off,
because publishing a target that is not met is worse than publishing none. The **AI use**
disclosure states plainly that AI assistance was used in research, drafting and checking,
and that human review before publication is a commitment about launch rather than a
description of the research stage, the honest version, not the reassuring one.

The validator now covers standalone content pages, which were previously unvalidated: only
claims and the glossary were checked, so this page's tokens went unverified until the loop
was added. It immediately caught an undeclared figure.

### Fixed, stale source catalogue entry

`sources.json` still described Home Office visa and citizenship figures as coming from the
year ending December 2025 release, after those figures moved to year ending March 2026.

### Changed, every figure now carries a publication date

The 33 figures without one are resolved. Nine came from evidence already in the repo: they
sit on topic pages of the Home Office year ending March 2026 release or the ONS year ending
December 2025 bulletin, both published 21 May 2026 and both already recorded against
sibling metrics. The original pass matched on period label and missed these because they
carry point-in-time or cumulative periods instead.

The remaining 24 were researched against their sources, each date taken from a fetched page
and quoted. Where a source shows both a first-published and a last-updated date, the
last-updated date is recorded: a briefing first posted in 2017 and revised in 2024 is cited
for what it says now, so the earlier date would misrepresent the figure's currency.

Three findings from the pass:

- **A recorded date was wrong.** The Commons Library asylum statistics briefing was
  recorded in `source_name` as "SN01403, 29 May 2026". It was published 1 June 2026.
- **The OBR lifetime-contribution figure now cites OBR directly** rather than the Migration
  Observatory briefing that summarised it, since the primary report was located and dated
  (12 September 2024). Citing the intermediary was weaker traceability than necessary.
- **The Home Office has renamed a dataset.** "Irregular migration to the UK detailed
  dataset" became "Illegal entry routes to the UK detailed dataset" from the year ending
  December 2025 edition, and the old dedicated URL now redirects. Worth knowing before the
  next update, and worth noting given the site's own wording rules.

Three Commons Library dates were verified from Internet Archive snapshots because the live
host returns 403 to every automated request. The Commons Library revises its single
"Published" date in place, so those dates are correct as of the snapshot rather than
necessarily as of today.

One figure is deliberately left undated. The 2026 year-to-date small boats count comes from
a daily-updated operational page, where the publication date of a past snapshot cannot be
recovered. It now carries `published_date_unavailable` explaining why, and the validator
treats a documented impossibility as settled rather than as outstanding debt, a counter
that can never reach zero stops being read.

That figure remains a maintenance liability: it is approximate, it decays weekly, and it
should probably not ship at all.

### Fixed, moved source URLs

Two Skills for Care URLs redirected; both updated to their targets, verified as resolving.
The Home Office data tables redirect is left alone, since it only strips a fragment
identifier useful to a reader.

### Added, Eleventy site

Framework chosen: Eleventy 3, matching the hosting already connected on Netlify. Renders the
overview, the glossary, the claims index, six claim pages and the sources page.

**Content files are not pre-processed as templates.** `markdownTemplateEngine` is `false`,
because `{{theme/metric-id}}` is this project's citation syntax and Liquid would otherwise
consume it, silently breaking the guarantee that no figure is hard-coded in prose. Citations
resolve in a post-render transform instead, and an unresolved token or unknown partial throws
rather than shipping `{{...}}` to a reader.

Two wrinkles handled, both from markdown running first: it escapes the `>` in a partial to
`&gt;`, and it wraps a block partial in a `<p>`, which would nest a table inside a paragraph.

`netlify.toml` runs `npm test` before the build, so a figure missing its source or a claim
citing a deleted metric fails the deploy rather than reaching a reader. Also sets a strict
content security policy; the site loads no external resources at all.

### Fixed, glossary rendered six h1 elements

The five group headings used a single `#`, which became `<h1>` alongside the layout's page
title: six h1s and a broken document outline, a WCAG 1.3.1 failure. Groups are now `h2` and
terms `h3`. The validator was codifying the wrong level, so it was updated too, and it now
rejects any `#` heading in that file, the layout owns the page's only h1.

Found by checking the built HTML rather than by reading the markdown, where the levels looked
perfectly reasonable.

### Fixed, defects found by looking at the built pages

None of these were visible in the source. All were found by rendering the site and looking
at it, which is the only way this class of defect surfaces.

- **Every glossary link on the site was dead, and the anchor syntax was visible as junk.**
  Markdown does not support `{#id}` natively, so `### Flow and stock {#flow-and-stock}`
  rendered as a heading with that literal text in it and produced no `id` at all. All 54
  links from the claims to definitions went nowhere. `validate-content.mjs` had checked
  that the markdown declared an anchor on every term, which was true, while the build
  silently discarded them. **Validating the source is not validating the artefact.**
- The dashboard caveat was being dumped mid-sentence into the homepage by a stray
  `truncate(0)`, which does not mean "output nothing".
- Every claim page shared one generic `h1`, "Claim check", poor for search, browser tabs
  and heading-by-heading navigation. The claim itself is now the `h1`, placed inside its
  card under the "The claim" label so the framing travels with it and a screenshot of the
  heading can never read as this site asserting the claim.
- Claim prose ran to 99 characters per line, well past comfortable reading. The claim
  article is exempt from the page measure so the card can run full width; its prose is not.
- A CSS `margin-top` was silently overridden by a later `margin` shorthand.
- The homepage showed the last three claims rather than the first three, so the editorial
  ordering, which deliberately runs both directions early, was inverted.

`scripts/check-build.mjs` added and wired into `npm run build` and CI. It checks the output
rather than the input: every internal link and fragment resolves, no template or anchor
syntax survives into the HTML, and every page keeps its lang, skip link, single `h1` and
unbroken heading order. Verified by removing the anchor fix and confirming it reports all 54
dead links.

### Added, robots.txt disallowing all crawlers

The site went live before three of its own commitments were met: there is no about or
funding page naming who runs it, the update commitment on the sources page is unsigned, and
the human review that page promises has not happened. An anonymous corrective site on this
subject is assumed to be astroturf by default, so it should not be findable by search until
those are settled. The file explains this and says to remove it at launch.

`check-build.mjs` now fails if `robots.txt` is missing or lacks its `Disallow: /` rule, so
the site cannot quietly become crawlable again. That check is meant to be removed
deliberately at launch, not to survive it.

Note that `Disallow: /` prevents crawling rather than indexing. It is the right control for
"not ready yet". If a URL is ever discovered another way it could still be listed without
content, and the fix for that is an `X-Robots-Tag: noindex` header, which requires crawling
to be *allowed* so the header can be read. The two mechanisms conflict; use one or the other.

### Fixed, the build did not clean its output directory

Eleventy leaves `_site` in place between builds, so a deleted source file kept its stale
artefact. This briefly made a negative test pass when it should have failed: `robots.txt`
was removed from `content/` and the check still found the previous build's copy. The build
now clears `_site` first. Netlify builds from clean anyway, so this only ever misled local
verification, which is exactly where it matters most.

### Added, migration and asylum pages, with charts

Six charts across the two pages, rendered as inline SVG at build time: net migration over
time, immigration and emigration together, reason for migration, asylum claims over time,
initial decisions by outcome, and the first-decision queue on both counting bases.

No JavaScript and no charting dependency. The chart is in the HTML, so it works with
scripting off and needs no exception to the site's content security policy. Three editorial
rules are enforced in `lib/charts.mjs` rather than left to whoever writes the page: the
y-axis always starts at zero, since a truncated axis exaggerates change and this site exists
to correct that; every chart carries its figures as a real table; and no series is
distinguished by colour alone, lines differ in stroke pattern and are labelled directly at
their end. The bar chart uses one neutral colour for grants, refusals and withdrawals, since
section 10 forbids red/green moral coding of outcomes.

The methodology break at June 2021 is drawn on both ONS charts rather than left to a
footnote.

### Fixed, citations silently rendered as NaN in Nunjucks pages

`{{theme/metric-id}}` survives in markdown because markdown is not pre-processed as a
template. Nunjucks pages **are** pre-processed, so the same braces were evaluated as an
arithmetic expression and produced `NaN`, fifteen times across the two new pages, including
inside a table of asylum statistics.

`check-build.mjs` did not catch it. It looks for leftover `{{ }}` in the output, and there
was none: the engine had consumed the braces and left a number-shaped result behind. Looking
for unrendered syntax is not enough; the failed *result* has to be looked for too. The check
now fails on `NaN`, `undefined` or `[object Object]` appearing in visible text.

Nunjucks pages now cite through a `{% figure "theme/id" %}` shortcode, which calls exactly
the same renderer as the markdown path.

### Fixed, chart lines rendered as filled areas

`.series-0 { fill: ... }` overrode `.series { fill: none }`, same specificity, later rule
wins, so every line chart drew as a solid filled shape. Selectors are now element-qualified,
because a path, its markers and its label each need different fill behaviour.

### Added, what the asylum system costs

The MVP costs section from section 7, covering audited spending only. It opens by separating
the two questions that both get called "the cost of immigration": what the system spends,
which is audited and reasonably firm, and what migration is worth fiscally, which is
contested and deferred to a later phase.

**The spending figures are nested, not parallel**, and the page says so before showing them.
Hotel spending sits inside accommodation spending, which sits inside the total. A bar chart
would have implied three comparable items and double-counted; the table indents them instead,
so the relationship is visible before the prose explains it.

The one chart is the £158-a-night hotel place against roughly £20 for dispersal
accommodation, because that gap is what makes accommodation type rather than the number of
people the main driver of the bill. Its note states plainly that this is the price of a bed
under a contract, not a measure of what a person costs or is worth.

**On "£8 million a day".** The page works the arithmetic rather than repeating or dismissing
the claim: hotel spending of £2.1bn is roughly £5.8m a day, the previous year's £3bn was
roughly £8.2m, and the whole system at £4.9bn is closer to £13m. So the circulating figure
was approximately right for hotels in 2023-24 and is now roughly 40% above the current one.
Three defensible numbers describing different things.

The page also states what it deliberately excludes and why: immigration fee income, which is
immigration-wide rather than asylum and would compare two different populations; any cost per
person presented as a measure of worth; and the fiscal impact question.

**No claim check was added for the hotels figure**, though it is on the section 8.5.3 list.
Adding it would have made the published set five restrictionist to two pro-migration, 71%,
over the two-thirds limit, and the only unused pro-migration claim substantially duplicates
one already written. The balance rule is meant to constrain editorial decisions rather than
be worked around, so the claim waits for a genuine counterpart.

### Fixed, six false statements found by a full-project audit

All verified by recomputation before and after.

- `asylum.njk` said "two are on the cases basis and three on the people basis" of a table
  with **one** cases figure and **four** people figures, wrong about the site's own most
  important caveat.
- The flows chart summary said emigration "rose steadily from 2021"; it **fell** from
  680,000 to 642,000 in the final year. The line sloped down while the caption said up, and
  the same text sits in the SVG `desc`, so screen-reader users were told the opposite.
- The citizenship card said "Down 13%"; the figure is 12.1%, and the metric's own notes say
  12%. Card text left behind when the figure moved to year ending March 2026.
- The backlog chart said "fallen by roughly half"; it is 60% on people and 63% on cases.
- The asylum claims chart said "broadly flat through the 2010s"; claims **doubled**, from
  22,644 to 45,537.
- A claim check joined a **main-applicant** rate to a **people** count as "the remainder", the exact error the site exists to correct. Now states both bases explicitly.

Also: one figure recorded a `retrieved_date` six days before its `published_date`.

### Fixed, two rendering defects

- **Series labels were clipped.** "People claiming asylum" rendered as "People claiming a":
  right padding was fixed at 118px while the label needed 148. It is now derived from the
  longest label.
- **Every chart rendered at two-thirds width.** `figure.chart` was missing from the
  measure-exemption list. That this was unintended is proved by the CSS itself, the chart's
  own children carry measure caps that are redundant if the figure is already capped.

### Changed, the checking apparatus, after an adversarial audit

The audit's finding was systemic, not incidental: **every checker verified a property of the
source or the declaration, labels agree, tokens close, text nodes are clean, rather than
the property readers depend on, and every green message claimed the latter.**

- **`DO NOT PUBLISH` now fails the build.** It printed a banner and exited 0, so a file
  flagged unfit for publication deployed and the warning scrolled past in a build log. The
  one mechanism built for "well-formed but unfit" was advisory in every automated path.
- **The content contract now covers `.njk`.** Five reader-facing pages, carrying most of
  the site's figures, were checked by nothing. Coverage went from 1 page to 7.
- **`published_date` is now required on timeseries points.** The single-vintage rule keyed on
  a field it did not require, so removing the dates made vintage-mixing undetectable while
  the run still printed "dated".
- **Unclosed tokens are caught.** Every regex required the closing pair, so `{{ref` shipped
  as visible junk with all checks green.
- **`NaN` in attributes is caught.** The detector stripped tags before searching, so a chart
  with broken coordinates rendered blank while every text node stayed clean.
- **Same-page fragments are checked**, and a chart series with no path data fails.
- **The robots guard now requires the rule under `User-agent: *`.** A `Disallow` under one
  named bot satisfied it while everything else was allowed.
- **`check-sources` runs in CI**, it previously ran in no pipeline at all, and now covers
  all four timeseries and every chart source URL. It immediately caught a NAO URL invented
  for the costs page rather than taken from the data layer.
- **CI runs weekly on a schedule.** Time-based rules, the twelve-month claim expiry, link
  rot, could only fire when someone happened to push.
- **Every success message was rewritten to claim only what it verifies.** "All sourced,
  dated, graded and singly held" was false on three counts.

### Changed, the balance rule is replaced by a representation floor

The two-thirds cap counted card labels rather than corrective content, and the audit found
it blocking the right thing. A claim's direction records *whose claim* is corrected, and
correcting a restrictionist claim **serves** pro-migration readers. So a cap on
restrictionist-labelled claims capped how much the site could serve that side.

Concretely, it blocked adding "immigrants are a drain on the public finances", the
correction a pro-migration reader would most want to see. A rule that prevents a correction
is measuring the wrong thing.

Replaced with a floor: at least two claims correcting each direction, no ceiling. The real
split (now 5:2) is disclosed on the claims page with the reason, rather than a ratio implied
to prove balance.

### Added, trust mechanisms that were promised and absent

- **An error-reporting route on every page.** The corrections policy asked readers to report
  errors and gave them nowhere to do it. The footer now links to issues and the changelog.
- **A visible pre-launch notice.** The admission that three commitments are unmet lived only
  in `robots.txt`, addressed to crawlers, invisible to the humans who can read the site.
- **The style guide** (`/style-guide/`), referenced live from the glossary and previously
  non-existent. It separates the wording rules that are statistical precision from those
  that are value judgements, and owns the second kind as choices.
- **Period and source inside the claim card**, so a screenshot carries them, per section 8.5.4.
- `last_reviewed` on the two pages that lacked it; "non-EU+" defined at first use; a
  repository filename removed from reader-facing prose; a causal claim in a chart note
  attributed to ONS rather than asserted; the glossary's superseded dataset title corrected.

### Fixed, the foundation document had drifted from the site

A full read of `docs/foundation.md` against the built site, the records in `data/` and what
the four scripts assert. Around twenty places where the document promised, described or
assumed something the site does not do. The pattern was the one this project keeps hitting:
something verified the source or the declaration rather than the property a reader depends
on, and the text claimed the latter.

- **Three rows of the risk register named things that did not exist.** Silent staleness, the
  top-rated risk, claimed the site displayed its own lateness and that the validator aged
  figures against their source's update frequency. Neither existed. Quote-mining promised a
  share image. Abandonment promised a notice a static site cannot publish. A mitigation
  naming something unbuilt is worse than an empty cell, because the empty cell does not tell
  you the risk is handled.
- **The withdrawn two-thirds balance rule survived in five places**, including an acceptance
  criterion the published set now fails at five to two. Replaced with the representation
  floor that is actually enforced.
- **Four different counts of the data layer, none right**: 66, 73, eighty, and 33 outstanding
  publication dates. It is 67 metrics plus 100 series points, with one publication date
  outstanding and documented as unrecoverable.
- Section 14 still listed the glossary, the claims, the methodology page and the about page
  as outstanding or blocked. All four had shipped. Section 11 still offered a choice of
  framework and three charting libraries, and expected a `src/` that will never exist.
  Sections 6 and 19 were missing five publishers the site cites.
- The claim table used a "Both" direction the validator cannot accept, and omitted a seventh
  published claim.

### Added, figures are aged against their source's publication cycle

`scripts/validate-data.mjs` now reports any figure not re-checked within its own source's
cycle, which the risk register had claimed for some time that it did. `updateFrequency` was
being read as a required field and compared against nothing.

Building it needed a link from a figure to its catalogue entry, which the contract did not
have. A hostname cannot supply one: `www.gov.uk` serves the Home Office, the Migration
Advisory Committee and the tribunals statistics, and several figures cite an
`assets.publishing.service.gov.uk` hash that names no publisher at all. **`source_id` is
therefore a new required field on all 67 theme metrics**, derived from `source_name` and
asserted to resolve against `sources.json`.

The check reports rather than failing. A source publishing a new edition does not make our
figure wrong, it makes it worth re-checking, and a build that broke on a Tuesday because a
quarterly release landed would be switched off inside a month. It prints on every run
including when it finds nothing, and names the 23 figures it cannot age because their sources
publish irregularly, plus the timeseries points, which carry no `retrieved_date`.

### Changed, the MVP cap counts source releases rather than figures

The cap was 15 to 20 published figures and 36 records reach a reader, so it was either
breached or wrong. It was counting the wrong thing. Updating thirteen Home Office figures
from one quarterly release is a single session; publishing four of them instead would save
almost nothing while making the site worse. What predicts staleness is the number of releases
to chase.

The routine cycle is now capped at four releases and currently stands at three, covering 22
of the 36 published figures: Home Office quarterly, ONS twice yearly, and the Ministry of
Justice tribunals statistics quarterly. The other 14 come from sources that publish
irregularly. The figure count follows from the cap and is recorded rather than targeted.

### Fixed, live figures hard-coded in prose inside `data/`

Nine current record values were written longhand in the data files, where `checkLiterals`
never looked: it walked `content/` only. The one file whose entire job is to hold references
and never values was the only file nobody scanned for values.

Seven of the nine were in `meta.json`'s caveats, which render on `/sources-and-method/` about
2,200 characters below the sentence telling a reader that a current value written longhand
anywhere in a page stops the build. Among them the people-versus-cases pair, both backlog
figures, the OBR illustrative scenario and refused entry at port: the figures those caveats
exist to protect, frozen in prose.

All nine now cite tokens, which works because `resolve-citations` runs on the built HTML
after the partials expand. `scripts/validate-content.mjs` now holds every data-file field
that reaches a page to the same rule as a content page, and deliberately skips the fields no
template renders, because a clean scan of prose nobody sees would read as coverage of prose
everybody sees. A data file has no front matter, so a deliberately frozen figure is declared
in a sibling `historical_literals` key. There is one: the last caveat is a worked
reconciliation at a single vintage whose whole point is that the subtraction does not come
out, and citing a live record for any part of it would let one revision leave the arithmetic
around it wrong.

Three sub-100 values were genuine citations and became tokens. Four are coincidences,
reviewed and left as warnings, which is what the warn class is for.

### Changed, the home page

- **Two cards added**, people awaiting a first decision and people in asylum support, taking
  the set to eight. Both are what the asylum argument turns on and both were one click away
  while the home page showed neither. Both are stocks counted on a single day, so both cards
  say so in their first sentence.
- **A "Checked" date on every card.** The card showed when the source published a figure but
  not when this site last verified it, which is the date a reader needs to judge whether the
  site is current. It was only ever in the data files.
- **A figure with no publication date now says so** rather than rendering "Published"
  followed by nothing. The promise was made in foundation section 2.1 and nothing implemented
  it. Unexercised today, because the only record without a publication date is cited on no
  page.

### Removed, the dashboard fields nothing rendered

`lastUpdated`, `referencePeriod`, `caveat`, a `supporting` block of four denominators, and
`display` and `explanation` on every card. All six were required by the validator and
rendered by no template, and one of the denominators reached no reader by any route.
Validated prose that no page shows is prose that rots unwatched. `dashboard.json` is now
`cards`, and a card is an id, a ref, a label and one paragraph.

### Fixed, link text that named nothing

"The claim check" was the text of a link on the migration, asylum and costs pages, each going
to a different check, and the glossary said the same words twice more as plain text with no
link at all. Every page passed the duplicate-name rule, because that rule is scoped to a
single page and these sat one per page. Read across the site, five words pointed at five
destinations. The home page panels had a milder version: "See the figures" and "See why that
matters", beside a third panel whose code comment justified its own wording by claiming the
two siblings already named what you would find. They did not.

Every link to a claim check now says where it goes when read on its own, which is how anyone
listing a page's links reads them. "Whether ..." rather than the bare claim, deliberately:
claim text as link text would read as the site asserting the claim, which is the same reason
`claim.njk` keeps the claim inside a "The claim" label.

`scripts/check-build.mjs` now refuses a small denylist of phrases that describe no
destination, checked against the built HTML so it catches markdown, Nunjucks and the layouts
alike.

### Changed, required front matter on a claim

`period` and `source` join the required fields. `claim.njk` renders both behind a
conditional, so a claim that omitted them lost them from the card with nothing on the page to
show it, while foundation section 8.5.4 requires both inside the card's visual boundary. All
seven claims already carried them; this stops the eighth not to.

### Changed, the about page

"Trading as Legendary Tone" is removed. It carried a commercial implication that sat
awkwardly beside the funding statement two paragraphs below it, which says the site is
unfunded with no advertising, sponsorship or commercial relationship. The named person was
always the load-bearing part and it stays.

### Changed, the update commitment is signed

**One month** from each of the three releases that drive the site, replacing an unsigned
proposal of fourteen days from two of them. The sign-off fence is removed from the sources
page and the pre-launch banner no longer says the commitment is outstanding.

Three changes of substance rather than one. The window moved from fourteen days to one month,
because the most recent full cycle took twenty-seven days and this is one person working
unfunded: a target that is missed damages trust more than a slower one that is met. The
Ministry of Justice tribunals release was added, having been absent from the proposal while
driving the appeals queue, the appeal success rate and a claim check. And the fourteen figures
from irregular publishers are now described as carrying no promised schedule, rather than
being covered by a vague "other sources follow as their material changes", because a schedule
nobody can predict is not a commitment.

The page also now says that an automated check ages every figure against its own source's
cycle before anything is published, and that it runs weekly whether or not anyone is working
on the site. That check was built the same day and is what makes the commitment enforceable
rather than remembered.

### Outstanding

- One figure has no publication date, documented and exempted; see above.
- Five Commons Library URLs cannot be checked automatically: the host returns 403 to every
  request, including deliberately invalid paths, with or without a browser user-agent.
  `scripts/check-sources.mjs` reports them as uncheckable rather than broken, because calling
  a live link dead trains the reader to ignore the checker. Verify them by hand.
- Three source URLs redirect, which usually means a newer release has superseded the figure:
  the Home Office data tables anchor, and two Skills for Care pages.
- Eight of the fifteen claims in foundation section 8.5.3 remain undrafted. The table gained a
  fifteenth row when the seventh published claim was found to be missing from it.
- Ten unit-qualified figures in content and four in `data/` match a live metric value and
  surface as warnings on every build. All were reviewed and are coincidences: several metrics
  share a small value. Review them; do not suppress them.
- The pre-publication human review has not happened. It is the last launch blocker. Its
  evidence is assembled in `docs/PRE-PUBLICATION-REVIEW.md`.
- Three pieces of scoped, unbuilt work, tracked in `docs/BACKLOG.md`: the release notifier and
  evidence check, citing a series point and reconciling the four figures held twice, and the
  eight undrafted claims.

