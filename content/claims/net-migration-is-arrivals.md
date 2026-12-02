---
id: net-migration-is-arrivals
# Published vintages of the year ending December 2024 net migration estimate: what ONS said at
# the time, not what it says now. A first-published number never changes, so no record holds
# one, and citing the live estimate would destroy the sentence, whose point is that it moved.
historical_literals: 431,000; 345,000
claim: Net migration is the number of people who entered the UK.
short_answer: >-
  No. Net migration is immigration minus emigration. It is a balance between two
  much larger numbers, not a count of arrivals.
direction: restrictionist
error_type: net flow read as gross inflow
last_reviewed: 2026-07-27
review_due: 2027-07-27
figures:
  - migration/net-migration
  - migration/total-long-term-immigration
  - migration/total-long-term-emigration
  - migration/net-migration-2
  - migration/net-migration-2023
  - migration/total-long-term-immigration-2023
  - migration/total-long-term-immigration-2024
  - migration/total-long-term-emigration-2023
  - migration/total-long-term-emigration-2024
layout: claim.njk
permalink: /common-claims/net-migration-is-arrivals/
order: 1
suppressPageHeader: true
period: year ending December 2025
source: ONS
---

## What the data says

In the year ending December 2025, an estimated {{migration/total-long-term-immigration}}
people arrived in the UK for the long term, and {{migration/total-long-term-emigration}}
people left. The difference between those two figures is
{{migration/net-migration}}, the net migration estimate.

So the headline number describes neither group of people. Far more than
{{migration/net-migration}} people arrived. A different, also large, group left.

## Why the claim is misleading

It treats a subtraction as a headcount. Nobody is "a net migrant": the figure is the
gap between two [flows](/what-the-words-mean/#flow-and-stock), and it tells you nothing on its own about the size of either.

The practical consequence is that net migration can change even when the number arriving
does not, because emigration moves independently. Between the year ending December 2023 and the year
ending December 2024, net migration fell from {{migration/net-migration-2023}} to
{{migration/net-migration-2}}. Immigration over the same period fell from
{{migration/total-long-term-immigration-2023}} to {{migration/total-long-term-immigration-2024}}.
Emigration went the other way, rising from {{migration/total-long-term-emigration-2023}} to
{{migration/total-long-term-emigration-2024}}: more people leaving, not fewer arriving.

A fall in net migration is therefore consistent with arrivals falling, staying flat, or in
principle rising. Which of those it is depends on what emigration does at the same time.
Reading the net figure as an arrivals figure hides all of that.

One further caution: these are estimates, and they are revised. The year ending December
2024 figure was first published as 431,000, revised to about 345,000, and now stands at
{{migration/net-migration-2}}, largely because ONS revised its estimate of British emigration upwards. The
estimate fell because ONS brought in new data and methods, not because the 2024 period itself
changed.

## Better questions to ask

- How many people arrived, and how many left?
- Has this changed because arrivals fell, or because departures rose?
- Is this a first estimate or a revised one?

## Source notes

Office for National Statistics, long-term international migration, provisional, year
ending June 2026 edition, published 26 November 2026. The figures used here are its
estimates for the year ending December 2025. Official statistics in development;
estimates are provisional and have been revised substantially in recent releases.

[Long-term migration](/what-the-words-mean/#long-term-migration) counts moves of 12 months or more. It does not count visits, and it
is not the same as [visas granted](/what-the-words-mean/#visa-grant).

The 2023 and 2024 comparison above uses ONS's current series, in which both years appear on the
same methodological basis. ONS rounds its figures, so the components do not always sum exactly
to the published net figure.
