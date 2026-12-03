# Loci: Citing a Group of Records

```{note}
Part of the [Draft v4 User Guide](../userguide_index.md): under review during beta testing.
```

% 2026-12-03 (place#365): the minting controls were removed from the locus page. Nothing here may offer
% minting until that issue's open decisions are made.
% Ruled 2026-10-21 (place#325): at release /places/<whg_id>/portal/ redirects to /entity/locus:<whg_id>/
% (legacy loci public); recipe loci stay beta-gated until reviewed. Re-check the wording at launch.
% Updated 2026-10-22 (place#325 Stage 5): two-column layout shared with the record page, recipe in a
% dialog, "About this cluster" cards, Wikipedia links where the index returns them, environment on demand.

In [Atlas](../../atlas.md) you can group records that seem to describe the same place, and tune how
strict the grouping is. A **locus** gives such a group an address you can link to and come back
to.

## What a locus is

A locus is **not** a list of records. It is the **recipe** that produced the group:

- the search that fetched the candidate records (what was searched for, where, with which filters,
  and how many results);
- the grouping settings you chose: how much each kind of evidence counts, and how strict the
  grouping is;
- the records that were in the group when the locus was made, which say *which* group of the
  results was meant.

Each time a locus is opened, WHG **runs the recipe again**, against the data as it stands that day,
and shows what it finds now. The records it shows can change: new records can join, and records
that have been corrected, withdrawn or relicensed can drop out. That is the design. A locus always
means the same recipe; it does not promise the same records next year.

A locus makes no claim that its records are one place. It says only that these settings, today,
group these records. To say that two records *are* the same place, make that statement as a link,
attributed to you (see [Record Pages and the Concordance](./record-pages.md)).

Records that WHG may not show (for example, because their dataset is private or under embargo) are
counted and explained on the locus page, but not listed.

## The locus page

The locus page has the same two-column layout as a [record page](./record-pages.md).

The **left column** starts with the locus's status and what it promises: a badge says
**unminted**, meaning that the page has a shareable address but no permanent identifier. Under it are
the buttons **Copy link** and **Recipe**.

Then comes the group as it stands now, in a card: each current record, with its dates and source,
marked **in recipe** if it was in the group when the recipe was made or **new** if it has joined
since. The card says how the group was picked out of the search results and how many of the recipe's
records are still among them. **About this cluster** follows (see
[About this cluster, Wikipedia and environment](#about-this-cluster-wikipedia-and-environment)).

The **right column** holds a map of the records the search returned, zoomed to the group, with the
group's records highlighted; then an **Elsewhere** card with Wikipedia links where
they are known, and an **Environment** card.

On a narrow screen the columns are stacked, with the map straight after the heading.

### The recipe

The recipe is not shown on the page itself. The **Recipe** button opens it in a dialog: the search,
the grouping settings, and the records that were in the group when the recipe was made. Every value
there is literal: these values, not whatever WHG's defaults are today, decide the answer. The
dialog also shows the list of very common names that count for less in the grouping. That list is
not part of the recipe: it is the search index's current list, taken each time the recipe is run.

## Sharing a locus

A locus has a long address that carries the whole recipe. It can be shared, and it shows the same
recipe's current results each time it is opened. It is **not** a permanent identifier.

WHG does not currently offer permanent identifiers for loci. How loci will be made citable is
[still being decided](https://github.com/WorldHistoricalGazetteer/place/issues/365).

During beta, locus pages are available to beta testers.

## Each member links to its record

Every record listed on a locus page links to its record. A record from a contributed dataset links
to its own [record page](./record-pages.md), where you can see that source's full account and its
Concordance. A record found only in WHG's search index (from GeoNames or Wikidata, for example) has
no record page; its link is its identifier, `/entity/place:<namespace>:<id>/`.

## Linking from a locus page

Signed-in beta testers see **Same place** and **Not the same** buttons on each member row. They open the
**Link** sheet described in [Linking records](./record-pages.md#linking-records-same-place-or-not), to
state that two members are, or are not, the same place. A link never merges a locus or changes who is in
it: it is a statement by a person, shown in the Concordance of the records concerned.

## Old WHG place addresses

Addresses of the form `/places/<number>/portal/` were handed out by earlier versions of WHG. WHG
can keep them working only for a limited time; no closing date has been set. Do not use them in new
citations. [What replaces them](https://github.com/WorldHistoricalGazetteer/place/issues/365) is still
being decided.

## About this cluster, Wikipedia and environment

**About this cluster** describes the group's current records using only what they say, as the same
small cards a record page uses (Sources, Names, Type, Countries, Dates, and *Not known from these
records*). Nothing is inferred. A very large group is described from the first 200 of its records,
and the page says so.

Where the group includes Wikidata records, the **Elsewhere** card lists the Wikipedia articles
that WHG's copies of those records hold, when the search index returns them. They show what Wikidata
links to; they are not a claim that WHG makes about the place.

Environmental signatures come from **EDOPS** ([Computing Place](https://computingplace.org/), Karl
Grossner), credited on the page. Nothing is sent to EDOPS when the page opens. Click **Show
environment** on the Environment card, or the small **Environment** link in the group's card, and
WHG asks EDOPS then, and shows the answer in a dialog.

Because the records in a locus can be far apart, it gives one signature for the whole group only
when the records lie within 50 km of each other (over the area they cover, BasinATLAS **level 6**),
and otherwise a signature for each record's own river basin (BasinATLAS **level 8**), for up to
eight records. Only records anyone may see are sent to EDOPS.

These sections are shown to beta testers.
