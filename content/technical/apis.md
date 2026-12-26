# Application Programming Interfaces (APIs)

> ⚠️ **Tokens are required for access to most WHG API endpoints** (see [below](#api-tokens)).
>
> Full, interactive API documentation is available
> at [https://whgazetteer.org/api/schema/swagger-ui/](https://whgazetteer.org/api/schema/swagger-ui/)
>

AI assistants can also search and fetch WHG's public place data, without a token, through the
read-only [MCP server](mcp.md).

The World Historical Gazetteer (WHG) provides two complementary APIs:

## Entity API

- Access canonical representations of our entities: **Places**, **Datasets**, **Collections**, **Areas**, and **[PeriodO](https://perio.do/) Periods**.
- Retrieve full metadata, names, types, geometries, temporal bounds, authority info, and linked resources.
- Machine-readable feature endpoints return valid **Linked Places Format (LPF) v1.1** for GIS and reconciliation tools.

### Entity Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/entity/{type}:{id}/` | GET | Human-readable detail page (redirects to web app) |
| `/entity/{type}:{id}/api` | GET | Machine-readable LPF feature (JSON) |
| `/entity/{type}:{id}/preview` | GET | HTML preview snippet |

Valid entity types: `place`, `dataset`, `collection`, `area`, `period`.

#### Distinguishing "does not exist" from "we could not ask"

```{versionadded} 2026-09-21
`/entity/{type}:{id}/api` now answers **`503 Service Unavailable`** when the upstream gazetteer service
does not respond, instead of `404`. `404` means the record genuinely is not there.
```

This matters for anyone harvesting metadata at volume. Until now both cases returned a `404` that was
byte-identical but for the echoed id, so **a transient upstream failure was indistinguishable from a
definitive "no such record"** — and because the failures cluster when the service is busy, a client
sampling quickly banked absences biased toward exactly when it was going fastest, producing a silently
thinner dataset with nothing in the output to reveal it.

A `503` carries `Retry-After` and a `gateway` object:

```jsonrelaxed
{
  "detail": "The gazetteer service did not answer, so this identifier could not be resolved. ...",
  "gateway": { "answered": false, "error": "timeout" },   // error: timeout | connection | http | unexpected
  "place_id": "gn:13274771"
}
```

```{important}
**Test for the presence of `gateway`, and treat `503` as "ask again later" — never as absence.**
The condition is recoverable by waiting: over one measured set of ids, a third attempt minutes later
answered 30 of the 36 that had failed twice back to back. If you cache negative results, do **not**
cache a `503`.
```

`gateway.answered` is a JSON boolean (`false`), not the string `"false"` — so `if (!body.gateway.answered)`
is safe.

#### When a source does not permit redistribution

```{versionadded} 2026-09-21
`/entity/{type}:{id}/api` now answers **`451 Unavailable For Legal Reasons`** for places whose source
authority is held under terms that do not permit WHG to redistribute its records. This applies to the
default LPF form and to `?variant=popup` alike
([place#269](https://github.com/WorldHistoricalGazetteer/place/issues/269)).
```

```{important}
**`451`, not `403` — and the difference is substantive.** The constraint is on the **content**, not on
your permissions. No API token, account, tier or affiliation changes the answer.

**Do not retry with credentials**, and do not treat it as an authentication problem. A client that
escalates a `451` to its own support desk as a token failure will be chasing something that cannot be
fixed on this side.
```

The response identifies the source and where to obtain the data under its own terms:

```json
{
  "detail": "<Source name> is indexed and searchable through WHG, but its terms do not permit WHG to redistribute its records. Obtain the data from the source under its own terms.",
  "namespace": "kain_par",
  "source": {
    "name": "...",
    "rights_holder": "...",
    "source_url": "...",
    "license": "<SPDX id or label>",
    "license_url": "..."
  }
}
```

**Three namespaces are affected on production today**, so a bulk harvester will meet this rather than
merely needing to handle it: `kain_par` (Ancient Parishes & Places of England & Wales), `nl`
(Native Land) and `chgis` (China Historical GIS). A further 73 registry entries are marked
redistributable and are unaffected.

```{warning}
**A `451` is not an embargo, a takedown, or a sign that the data has gone.** These namespaces remain
**fully searchable and reconcilable**, and are intended to stay that way. Search and reconciliation run
server-side and never hand a source's own records to a third party; only the record-handover surface is
closed. Do not remove these namespaces from your `namespaces` filters, and do not record their places
as absent.

This is also a different mechanism from a gazetteer **embargo**, which hides a source from discovery
surfaces entirely. The two share a word and nothing else; an embargoed source would not appear in
search results at all, whereas these do.
```

```{note}
`451` is **terminal for that identifier** — a permanent property of the record's licence, not a
transient condition. Unlike `503` it will not succeed on retry, and unlike `404` it is not evidence
that the record does not exist. If you cache API outcomes, `451` is safe to cache; follow
`source.source_url` to obtain the data under the source's own terms instead.
```

#### Atlas JSON endpoints

The Atlas web application is backed by three JSON endpoints that proxy the same upstream gazetteer
service: `/atlas/search/` (POST), `/atlas/place/?id=<place id>` and `/atlas/boundaries/?q=<name>`. They
are for the Atlas front end, **beta-gated** (a signed-in session with beta access; otherwise `403`), and
not a supported integration surface. They are listed here because they use the same status codes as the
rest of this page, with the same meaning.

| Status | Meaning |
|---|---|
| `404` | `/atlas/place/` and `/atlas/geometry/`. The upstream service answered and has no such place (`/atlas/geometry/` also uses it for a place with no stored polygon; see below). |
| `503` | The upstream service could not be reached. Carries `Retry-After: 30` and a body with `gateway: false` and `failure` naming the kind. |
| `504` | The upstream service is up but timed out on `/atlas/place/` or `/atlas/boundaries/`. Also carries `Retry-After: 30`. |
| `451` | `/atlas/place/` and `/atlas/geometry/`. The place's source does not permit WHG to redistribute its records ([above](#when-a-source-does-not-permit-redistribution)). The body names the source and gives its `source_url`. |

```{note}
`/atlas/search/` reports an upstream **timeout** differently: it returns `200` with `timeout: true` and an
empty result, because the service is up and the Atlas front end shows a "took too long" state. Only an
unreachable service gives `503`. In every case, an empty result beside `gateway: false` or
`timeout: true` is **not** evidence that nothing matches.
```

#### Exact geometry: `/atlas/geometry/` and `GET /api/geometry/<place_id>`

```{versionadded} 2026-10-09
When you select a region in the Atlas, its outline is now read from the gateway's geometry store rather
than reassembled from vector-tile fragments, which truncated any region larger than the viewport
([place#319](https://github.com/WorldHistoricalGazetteer/place/issues/319)).
```

`GET /atlas/geometry/?id=<place id>` is the beta-gated Atlas proxy (`403` without beta access; `400` for a
missing or un-namespaced id). `place:` prefixes are accepted. It forwards to the gateway's
`GET /api/geometry/<place_id>`, which returns one place's stored geometry as a single GeoJSON geometry: the
union of every geometry stored for the place, including any borrowed from another source. The proxy adds
`gateway: true` and the source's `attribution`.

The gateway accepts two optional query parameters: `tolerance` (Douglas-Peucker, in degrees, 0 to 10) and
`max_bytes` (cap on the serialised geometry; default 1,000,000, range 10,000 to 5,000,000). The Atlas proxy
sends neither.

| Field | Meaning |
|---|---|
| `place_id`, `namespace` | The place asked for. |
| `geometry` | GeoJSON geometry, coordinates rounded to 6 decimals. |
| `geometry_count`, `geometry_expected` | Stored geometries merged, and the number the index promised. They are always equal; a shortfall is a `404`. |
| `bounds` | `[west, south, east, north]` of the **full** geometry, even when `geometry` is simplified. |
| `vertex_count`, `raw_vertex_count` | Coordinate pairs returned, and stored before any simplification. |
| `bytes`, `max_bytes` | Size of the returned geometry, and the cap it was held to. |
| `simplified`, `tolerance` | Whether the geometry was simplified to fit the cap (or at your request), and the tolerance used, if any. |
| `elapsed_ms`, `source` | Server time spent, and where the geometry came from (`geom-store`). |

**Simplification.** A geometry that fits under `max_bytes` is returned as stored. A larger one is simplified
in successive passes until it fits, and the response says so with `simplified: true`. Compare `vertex_count`
with `raw_vertex_count` to see how much was lost; `bounds` always describes the full extent.

**Limits.** No request may hold the service for long. A stored geometry of more than about 1.5 million
vertices is refused without being processed, and each request has a 6 second budget. At most two geometries
are assembled at once.

| Status | `error` | Meaning |
|---|---|---|
| `404` | `not found` | No such place. |
| `404` | `no geometry` | The place is known by a point only; no polygon or line is stored. Not an error in the place. |
| `404` | `geometry incomplete` | The index promises more stored geometries than the store can produce. A partial union would be a truncated outline, so none is served. |
| `413` | `geometry too large` or `geometry budget exceeded` | Too big to assemble within the limits. The vector tiles still carry the feature. |
| `451` | `source not redistributable` | The source's terms do not allow WHG to re-serve its records, and geometry is source content. This also applies when the geometry is borrowed from such a source. Same meaning as [above](#when-a-source-does-not-permit-redistribution). |
| `451` | `source licence not determined` | Contributed (`whg:`) datasets and any namespace without a registered authority. Their visibility and licence cannot be determined here, so their geometry is withheld rather than served on an assumption. |
| `503` | | The geometry store is unavailable, or the endpoint is busy (`Retry-After: 5`). On the Atlas proxy, `503`/`504` mean the gateway could not be asked (`Retry-After: 30`). |

The proxy checks the licence from the WHG registry before asking the gateway, and honours a refusal from
either. A `404` or `413` is the answer to "what is this place's geometry"; `503` and `504` are not an answer
at all, so do not treat them as absence.

### Place Identifiers and Source Namespaces

Place identifiers include a **namespace prefix** that indicates the originating source. For example:

- `place:169687` — a WHG place (no prefix, or equivalently `whg`)
- `place:gn:745044` — a GeoNames place
- `place:tgn:7010731` — a Getty TGN place

Places served by the `/api` endpoint are returned in **Linked Places Format (LPF) v1.1**. Measured top-level keys, in order: `@context`, `type`, `properties`, `@id`, `names`, `types`, `geometry`, `links`, `descriptions`, `depictions`, `relations`, `when`, `attribution`. The examples below are abridged; `attribution` is always last. ⚠️ **Not every indexed place is served by this endpoint:** records whose source terms forbid WHG redistributing them answer [`451`](#when-a-source-does-not-permit-redistribution) instead. They remain fully searchable and reconcilable.

You can use the `namespaces` parameter on Reconciliation and Suggest endpoints to restrict which sources are searched (see [Source Namespaces](#source-namespaces)).

**Example: Fetching a GeoNames place**

```bash
curl "https://whgazetteer.org/entity/place:gn:745044/api?token=<token>"
```

```jsonrelaxed
{
  "@context": "https://raw.githubusercontent.com/LinkedPasts/linked-places/master/linkedplaces-context-v1.1.jsonld",
  "type": "Feature",
  "@id": "https://whgazetteer.org/entity/place:gn:745044/api",
  "properties": {
    "title": "İstanbul",
    "ccodes": ["TR"],
    "source_id": "gn:745044"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [28.94966, 41.01384]
  },
  "names": [
    {"toponym": "Constantinople", "lang": "en"},
    {"toponym": "Byzantium", "lang": "en"},
    {"toponym": "İstanbul", "lang": "tr"}
  ],
  "types": [{"identifier": "https://www.geonames.org/ontology#P.PPLA", "label": "P", "sourceLabel": "P.PPLA"}],
  "links": [],
  "when": {},
  "attribution": {
    "id": "gn",
    "name": "GeoNames",
    "description": "GeoNames geographical database. https://www.geonames.org/",
    "citation_text": "GeoNames geographical database, Unxos GmbH.",
    "rights_holder": "Unxos GmbH",
    "source_url": "https://www.geonames.org/",
    "license_url": "https://creativecommons.org/licenses/by/4.0/",
    "license__spdx_id": "CC-BY-4.0",
    "license__label": "Creative Commons Attribution 4.0 International",
    "license__url": "https://creativecommons.org/licenses/by/4.0/",
    "license__permits_commercial": true,
    "license__share_alike": false,
    "license__attribution_required": true,
    "license__custom": false,
    "downloadable": false,
    "redistributable": true,
    "download_blocked_reason": "volume-exceeds-cap"
  }
}
```

```{important}
**The Entity API's `attribution` block is a different shape from the one on multi-record responses,
despite the shared key name.** Here it is **flat**, describes **one** source, and prefixes licence
fields with `license__`. On `/reconcile` and the bulk endpoints it is **nested** —
`attribution.sources.<namespace>.license.spdx_id` — and keyed by namespace because those responses can
span several licences at once. Code written against one will not read the other. See
[Source Terms and Attribution](#source-terms-and-attribution) for the multi-record shape.

`redistributable` is the one field carried by **both** shapes, at the top level of each source — so
whichever endpoint you are working against, it is the field that tells you in advance whether a
record can be dereferenced at all.

Two fields here are routinely misread:

- **`license_url` and `license__url` are both present and duplicate each other.** Prefer
  `license__url`, which sits with the rest of the licence fields.
- **`downloadable: false` alongside `redistributable: true` is normal and not a contradiction.** They
  answer different questions: *may you redistribute this?* and *will WHG serve you a bulk download of
  it?* Above, GeoNames permits redistribution while WHG declines to serve it in bulk, with the reason
  in `download_blocked_reason`. Only `redistributable: false` produces a
  [`451`](#when-a-source-does-not-permit-redistribution).
```

**Example: Fetching a WHG place**

```bash
curl "https://whgazetteer.org/entity/place:169687/api?token=<token>"
```

```jsonrelaxed
{
  "@context": "https://raw.githubusercontent.com/LinkedPasts/linked-places/master/linkedplaces-context-v1.1.jsonld",
  "type": "Feature",
  "@id": "https://whgazetteer.org/entity/place:169687/api",
  "properties": {
    "title": "London",
    "ccodes": ["GB"],
    "fclasses": ["P"],
    "dataset": "Getty TGN (partial)",
    "src_id": "7011781"
  },
  "geometry": {"type": "Point", "coordinates": [-0.1275, 51.50722]},
  "names": [{"toponym": "London", "citations": [{"id": "...", "label": "Getty TGN"}]}],
  "types": [{"identifier": "http://vocab.getty.edu/aat/300008347", "label": "tgn", "sourceLabel": "getty-tgn:300008347"}],
  "links": [{"type": "closeMatch", "identifier": "tgn:7011781"}],
  "when": {"timespans": [{"start": {"earliest": "43"}, "end": {"latest": ""}}]},
  "attribution": { /* as above; for WHG-native records the terms come from the */
                   /* contributing dataset rather than a source gazetteer       */ }
}
```

### Persistent Identifiers (w3id.org)

WHG entities now have permanent identifiers under the `https://w3id.org/whg/` namespace. These identifiers resolve via
HTTP 303 redirects to the WHG Entity API and are intended to be stable, citable URIs.

```{important}
**Send an explicit `Accept` header.** These identifiers redirect according to the content type you ask
for, and a request that does not state one may not resolve at all. Every example below carries one; a
bare `curl https://w3id.org/whg/id/…` is not a fair test of whether an identifier works.

```bash
curl -L -H 'Accept: application/ld+json' https://w3id.org/whg/id/place:gn:745044   # → LPF JSON
curl -L -H 'Accept: text/html'           https://w3id.org/whg/id/place:gn:745044   # → detail page
```
```

**Canonical identifier pattern**

- Base: `https://w3id.org/whg/`
- Entity: `https://w3id.org/whg/id/{id}` → `https://whgazetteer.org/entity/{id}/api` (303 redirect)

**Content negotiation for the base namespace**

- If `Accept: application/json` or `application/ld+json`, redirect (303) to `https://whgazetteer.org/api/schema/`.
- If `Accept: text/html` or `application/xhtml+xml`, redirect (303) to `https://whgazetteer.org/`.
- Otherwise, return HTTP 404.

**Examples by entity type**

- Place (WHG): `https://w3id.org/whg/id/place:169687`
- Place (GeoNames): `https://w3id.org/whg/id/place:gn:745044`
- Dataset: `https://w3id.org/whg/id/dataset:1234`
- Collection: `https://w3id.org/whg/id/collection:5678`
- Area: `https://w3id.org/whg/id/area:9012`
- PeriodO period: `https://w3id.org/whg/id/period:3456`

>**Note on DOIs for Published Datasets and Collections**
>
>Upon publication, **Datasets** and **Collections** are also assigned DOIs. WHG DOIs use the prefix `10.83427` and
follow a hyphenated pattern (for example, `10.60681/whg-dataset-1234`), which differs from the colon-separated
w3id.org identifiers. WHG DOIs are provided through [DataCite](https://datacite.org/) with support from the University of Pittsburgh Library System.

```{warning}
**A w3id identifier for a non-redistributable source stays valid, but dereferencing it returns
[`451`](#when-a-source-does-not-permit-redistribution).** Measured 2026-09-21:

```text
Accept: application/ld+json
  https://w3id.org/whg/id/place:kain_par:100  → 303 → /entity/place:kain_par:100/api → 451
  https://w3id.org/whg/id/place:chgis:…       → 451
  https://w3id.org/whg/id/place:gn:13274771   → 200   (control)
```

The distinction matters for citation. **The identifier has not broken and has not been withdrawn** —
it still names the same place, still resolves, and remains correct in a bibliography. What changed is
that the thing it resolves to is a refusal rather than a record, for the licence reasons described
above. Anyone who cited one of these URIs still holds a working citation whose dereference no longer
yields the data; they will need to obtain it from the source named in the `451` body.
```

### Namespace Prefix (prefix.cc)

The `whg:` namespace prefix is registered at `http://prefix.cc/whg` and expands to
`https://w3id.org/whg/id/`. This is useful for compact identifiers in JSON-LD and JSON Schema contexts.

**Example usage in a JSON Schema with JSON-LD context**

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://w3id.org/whg/schema/place.json",
  "@context": {
    "whg": "https://w3id.org/whg/id/"
  },
  "title": "WHG Place Reference",
  "type": "object",
  "properties": {
    "id": {
      "type": "string",
      "format": "iri",
      "examples": ["whg:place:169687"]
    }
  },
  "required": ["id"]
}
```

## Reconciliation Service API

- Compatible with [OpenRefine](https://openrefine.org/) and implements the [Reconciliation Service API v0.2](https://reconciliation-api.github.io/specs/0.2/).
- Supports both **Place** and **[PeriodO](https://perio.do/) Period** suggestions, batch reconciliation, and property enrichment.
- Searches across **multiple source indices** simultaneously (WHG, GeoNames, Getty TGN, and others).
- Results can be **filtered** by source namespace, country code, GeoNames feature class, and AAT place type.
- **Data Extension** is supported, allowing users to enrich their tables with properties like **Geometry**, **Alternative Names**, **Temporal Range**, and **Country Codes** after reconciliation.

### What This Service Is For

```{important}
WHG reconciliation is a candidate **suggester for human review** — especially on phonetic matches —
not an **adjudicator**.

It answers *"which places in our indices could this string be?"*, not *"which place is this?"*. A
`score` of 100 is not an assertion that the candidate is correct; it means only that nothing else in
that response matched the name better. Everything below follows from that distinction, and a client
that treats a top hit as a decision will be wrong at a rate no threshold can fix.
```

### Reconciliation Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/reconcile` | GET | Service metadata manifest |
| `/reconcile` | POST | Batch reconciliation queries or data extension |
| `/reconcile/properties` | GET | Discover extensible properties |
| `/suggest/entity` | GET | Typeahead entity suggestions by prefix |
| `/suggest/property` | GET | Typeahead property suggestions by prefix |

### The Query Model

```{important}
**Hierarchy is passed as a reconciled identifier in `contained_in` — never as commas inside the
query string.** This is the single thing most likely to spoil a bulk run, and nothing about the
shape of the request will tell you.
```

`query` is matched against **name strings only**. Anything you put in it — a country, a county, a
region — is treated as *more name to match against*, not as a place to search inside. Geographic
scope is a **separate, hard filter** taking a namespaced place identifier that WHG resolves
server-side.

So this, which looks entirely reasonable, does not search Syria:

```json
{"query": "Bego, Beriut, Syria", "mode": "fuzzy", "limit": 3}
```

It searches every index for a name resembling the whole string, and returns three places called
*Bego* — in the Democratic Republic of the Congo, Turkey and Indonesia. All three are correct
answers to the question that was actually asked. What the model wants is a resolved container and a
bare name:

```json
{"query": "Bego", "contained_in": ["un:syr"]}
```

```{note}
**Scoped properly, that query returns nothing — and that is the right answer.** We hold no *Bego* in
Syria. The unscoped version returned three candidates at `score: 100`, none of them the place the
reporter was looking for.

Expect correct scoping to *reduce* your match rate, sometimes sharply. It is trading confident wrong
answers for honest empty ones, which is the trade you want: an empty result you can requeue for human
attention, whereas a wrong result at `score: 100` enters your data and stays there.
```

#### The two-pass pattern

`contained_in` takes an **identifier**; your data almost certainly holds a **string**. Bridging that
gap means reconciling twice, and there is no way around it:

1. **Resolve your containers once.** Collect the distinct container values in your data — the set of
   countries, counties or regions, not the rows — reconcile them as ordinary queries, review what
   comes back, and cache the identifier you accept for each. There are usually very few of these
   relative to your row count, they rarely change, and reviewing them by hand is affordable
   precisely because there are so few.
2. **Reconcile the place names with the cached identifier**, sending the bare toponym as `query`.

Pass 1 is the pass people skip, and skipping it produces exactly the run described above.

```{warning}
**In pass 1, do not take the top-ranked candidate as your container. Take the first candidate with
`has_geom: true`.**

A container needs a usable polygon, and the best *name* match very often has none. Reconciling
`"Syria"` ranks a GeoNames record first — and GeoNames records carry no polygons at all, so that
candidate cannot scope anything. The usable container is further down the list.

This matters because an unresolvable container does **not** fall back to an unscoped search. It
**fails closed**: no results, `scope.applied: false`, and the offending id in
`scope.containers_unresolved`. A caller who picked the top hit and does not read `scope` sees an
empty `result` and records it as *"nothing is there"*, when it actually means *"we could not apply
your region"*. That is
[place#259](https://github.com/WorldHistoricalGazetteer/place/issues/259), reported by a beta tester
whose hierarchy broke silently on a Getty TGN container.
```

**Polygon coverage by namespace**, measured 2026-09-21 — the proportion of each source's records
that can serve as a container:

| Namespace | With polygon | Records | Share | |
|---|---:|---:|---:|---|
| `un` | 247 | 247 | 100% | Countries and territories only — nothing sub-national |
| `ukhc` | 92 | 92 | 100% | UK historic counties |
| `clio` | 15,690 | 15,690 | 100% | Historical polities — **date-bounded**, see below |
| `ohm` | 755,653 | 945,156 | 79.9% | OpenHistoricalMap |
| `osm` | 10,871,752 | 20,622,228 | 52.7% | **The workhorse for sub-national containers** |
| `pl` | 5,469 | 25,561 | 21.4% | Pleiades |
| `whg` | 9,849 | 228,918 | 4.3% | Contributed data |
| `wd` | 58,610 | 11,459,393 | 0.5% | Wikidata |
| `gn` | **0** | 13,454,817 | **0%** | GeoNames — *no containers* |
| `tgn` | **0** | 2,991,143 | **0%** | Getty TGN — *no containers* |
| `tm` | 0 | 64,196 | 0% | Trismegistos |

`gn` and `tgn` together hold over 16 million records and not one usable container, yet a GeoNames
record is frequently the top-ranked answer to a place name. That is precisely why the rule above is
`has_geom`, not rank. (Namespaces not listed were not measured.)

```{warning}
**Check the name and namespace of the container you pick, not only the flag.** `has_geom: true` says
a polygon exists, not that it is the polygon you meant. Reconciling `"Syria"` resolves best to a
Cliopatria polity `clio:syria_1976_1982` — a real, correctly-flagged polygon, but one scoped to
1976–1982 rather than modern Syria. Historical-polity namespaces such as `clio` are 100%
polygon-bearing precisely because that is what they are, so they surface readily in pass 1. Read what
you are about to adopt.
```

#### Worked example

Reconciling `Ballymena, County Antrim`. Measured end to end, 2026-09-21.

**Pass 1 — resolve the container.** Reconcile the container string on its own:

```json
{"queries": {"c1": {"query": "County Antrim"}}}
```

Three candidates come back. Take the first with `has_geom: true`:

| `id` | `has_geom` | |
|---|---|---|
| `place:osm:r1119534` | `true` | ← adopt this one |
| `place:gn:2657254` | `false` | GeoNames carries no polygons |
| `place:ukhc:ANM` | `true` | also usable — a historic-county polygon |

Cache `osm:r1119534` against the string `"County Antrim"`. You will not need to do this again for any
other row in the same county.

**Pass 2 — reconcile the name inside it.** Send the bare toponym with the cached id:

```json
{"queries": {"r1": {"query": "Ballymena", "contained_in": ["osm:r1119534"]}}}
```

This returns five candidates with `scope.applied: true` and `scope.mode: "polygon"` — confirmation
that the region really was applied. **Always check `scope.applied`**, because an empty result without
that check is indistinguishable from a container that failed to resolve.

Note what pass 2 does *not* contain: the words "County Antrim". The container is expressed entirely by
its identifier.

```{note}
**If you genuinely cannot supply a scope**, we make a limited attempt to cope with a comma-bearing
string by searching head-word sub-forms of it
([place#205](https://github.com/WorldHistoricalGazetteer/place/issues/205)). That is a concession to
input nobody controls — scanned registers, legacy databases, free-text fields — and not a feature to
design against. It cannot disambiguate same-named places, because it has nothing to disambiguate
them *with*: the sub-forms are still only names. Where you can resolve a container, resolve it.
```

### Batching, Quotas and Retries

`POST /reconcile` is a **batch** endpoint, and this matters a great deal for anyone running a bulk
job. Read the numbers off the service manifest rather than hard-coding them:

```bash
curl https://whgazetteer.org/reconcile        # no token needed for the manifest
```

| What | Value | Notes |
|---|---|---|
| Queries per request | **50** (`batch_size` in the manifest) | A request carrying more is **rejected with `400`**, naming the limit and the count received. Nothing is processed — the batch does not partially succeed. |
| Query rate | **600 queries per minute** | Counts **queries, not requests**. Exceeding it returns `429` with `Retry-After`. |
| Daily quota | **5,000 requests** by default | Charged **per request, not per query**. Staff can raise it; see below. |
| Concurrency | 1 request in flight is plenty | We already fan each batch out across up to 8 workers internally. |

```{versionchanged} 2026-09-21
An over-sized batch used to be **silently truncated** to the first 50 behind a `200`, with a note in a
`messages` field. That field was unusable as a contract — omitted when empty, sitting in the same
namespace as your query ids, and appended by only one of the two code paths — so a client could lose half
its rows with nothing in the status to say so. A request above the limit is now **rejected with `400`**
and no queries are processed. Split the batch and resend.
```

```{important}
Because quota is charged per request, a client that sends one name per request spends **fifty
times** more of its allowance than it needs to. Reconciling 54,000 names one-at-a-time costs 54,000
calls and will exhaust any plausible ceiling; batched at 50, the same work costs 1,080 calls and
fits inside the default allowance with room to spare.

If you are about to ask us for a higher limit, batch first — it is usually the whole answer.
```

Fill the `queries` object with as many keys as you have names, up to 50. The keys are yours to
choose, and results come back under the same keys, so you can map them straight onto your own
record identifiers:

```json
{"queries": {
  "rec-1041": {"query": "Rio Mantaro", "limit": 3, "countries": ["PE"], "fclasses": ["H"]},
  "rec-1042": {"query": "Spednic Lake", "limit": 3, "countries": ["CA","US"], "fclasses": ["H"]},
  "rec-1043": {"query": "Volcan Tacana", "limit": 3, "countries": ["GT","MX"], "fclasses": ["T"]}
}}
```

#### Handling errors

```{warning}
**A `4xx` response is terminal. Do not retry it.** In particular, `401` with
`{"detail":"Daily API limit (5000 calls) exceeded"}` means you are out of allowance until the
counter rolls over at midnight UTC — retrying will not change that, and a tight retry loop against
a `401` is the fastest way to get a client blocked at the network layer.

Stop the run, log the response body (we say exactly what is wrong), and alert a human. Reserve
retries for `429`, `502`, `503`, `504` and connection errors, with exponential backoff, jitter, and
a cap on attempts. A circuit breaker that halts the job after N consecutive failures is worth the
few lines it costs.
```

```{note}
**`429` is now a real response**, and `400` is the one `4xx` worth acting on rather than escalating.

`429 Too Many Requests` means you have spent the query-rate budget. It carries `Retry-After` in
seconds — wait that long and carry on. Nothing was lost and the run does not need restarting.

`400` from an over-sized batch is terminal for *that request* and trivially fixable: split it to 50
queries or fewer and resend. Nothing was processed, so there is no partial state to reconcile.
```

```{warning}
**Do not answer a `429` by shrinking your batches.** The budget counts **queries**, so twenty requests
of one query cost exactly what one request of twenty costs — while burning your daily *request* quota
twenty times faster for no gain. Keep batching at 50 and slow the **rate** of requests instead.
```

Your remaining allowance for the day is shown on your Profile page.

#### Getting better matches

A few habits make a large difference to how much of a bulk run reconciles cleanly:

- **Send the context you already have.** `countries`, `fclasses`, `types`, `namespaces`,
  `contained_in` and the spatial parameters are *hard filters*, not hints, and they collapse the
  candidate space dramatically. An unqualified single word will match something almost everywhere.
- **Send names as people write them.** Many national gazetteer feeds store inverted index forms —
  `Mantaro, Rio`; `Tacana, Volcan`; `Rizeh, Kuh-e`. We match against natural-order name strings, so
  rewrite these before sending (or send both forms as two keys in the same batch and keep the
  better score).
- **Scope the query; do not try to threshold your way to the right place.** `score` is normalised
  **per query** against the best candidate for *that* query, so the top hit reads near 100 even when
  it is the best of a bad lot — and because normalisation is per query, scores from two different
  keys in the same batch are on two different scales and cannot be compared. `confidence` is an
  absolute measure and is the right cut-off for **name quality**. Neither field can tell you the
  candidate is the right *place*: see [The Query Model](#the-query-model) for the constraint that
  can.
- **Deduplicate and cache locally.** Results are stable between runs; a cache keyed on the
  normalised name saves real volume across a large backlog.

#### Repeated queries are cached

The gateway keeps a short-lived cache of reconciliation answers, keyed on the **whole** query (every
parameter, not only the name). An identical repeat inside **two minutes** is answered from the cache
in microseconds and is byte-identical to the first answer. Two things follow:

- **Staleness is bounded by two minutes.** A dataset published and then reconciled against within that
  window can still see the earlier answer.
- **Degraded answers are never cached.** If a name could not be embedded, a container failed to
  resolve, or the enrichment step failed, the answer is returned but not stored, so a transient fault
  cannot outlive itself.

The cache is per server process, so a repeat is not guaranteed to hit it. Do not design around it:
de-duplicate and cache on your own side, as [Getting better matches](#getting-better-matches)
recommends.

### Query Parameters

The following parameters can be included in each query object within a reconciliation request, or as query-string parameters for the suggest endpoint.

#### Text Search

| Parameter | Type | Description |
|---|---|---|
| `query` | string | Free-text search string. Required **unless** a spatial filter (`contained_in`, `bounds`, or circular `lat`/`lng`/`radius`) or `dataset` is supplied — in which case it may be omitted for a spatial-only query. |
| `mode` | string | Search mode: `exact`, `fuzzy` (default), `starts`, `in`, or `familysearch` (the query is a [FamilySearch `q` string](#familysearch-mode); lexical only, never phonetic). Fuzzy mode can also be specified as `prefix_length\|fuzziness` (e.g. `2\|1`). |

#### Facet Filtering

| Parameter | Type | Reconcile | Suggest | Description |
|---|---|---|---|---|
| `countries` | array or string | ✅ | ✅ | ISO 3166-1 alpha-2 country codes. Format: `["US","GB"]` or `"US,GB"`. |
| `fclasses` | array or string | ✅ | ✅ | GeoNames feature classes: `A` (administrative), `H` (hydrographic), `L` (parks/areas), `P` (populated places), `R` (roads/railroads), `S` (spots/buildings), `T` (hypsographic), `U` (undersea), `V` (vegetation). Case-insensitive. ⚠️ **In practice this also restricts results to GeoNames** — see the pitfalls below. |
| `types` | array or string | ✅ | ✅ | Place types, as AAT identifiers (e.g. `"aat:300008347"`) or a source vocabulary's own term, given as its URI (e.g. `"http://www.wikidata.org/entity/Q515"`) or its short code (e.g. `"Q515"`, `"PPLC"`). |
| `namespaces` | string | ✅ | ✅ | Comma-separated source namespace codes. `whg` = WHG, `gn` = GeoNames, `tgn` = Getty TGN. Omit for all sources. |

#### Temporal Filtering

| Parameter | Type | Description |
|---|---|---|
| `start` | integer | Start year of the window (negative = BCE). Omit for an open start. |
| `end` | integer | End year of the window. Omit for an open end. Must be ≥ `start`. |
| `undated` | boolean | With `start`/`end`: also keep places that carry no temporal metadata at all, instead of dropping them (default: false). |
| `temporal_mode` | string | Which of a place's temporal bounds the `start`–`end` window is tested against: `possibly` (default; anything its bounds do not rule out) or `definitely` (only places attested throughout). Ignored without a window. |

Sending `start` and/or `end` is what switches the filter on, and it applies to every candidate source
alike. An older `temporal: true` flag is still accepted but is not needed: until October 2026 WHG's
own legacy index applied the window only when that flag was also sent, so a query with years alone got
date-filtered gazetteer candidates mixed with unfiltered WHG ones
([place#327](https://github.com/WorldHistoricalGazetteer/place/issues/327)).

#### Spatial Filtering

| Parameter | Type | Description |
|---|---|---|
| `bounds` | object | GeoJSON geometry for spatial restriction (see formats below). |
| `contained_in` | array or string | Restrict to places spatially inside the region formed by the **union of one or more existing places' geometries**, given by namespaced place IDs. Format: `["un:ita"]` or `"un:ita,osm:r365331"`. May be used on its own (a spatial-only query, no `query` text) or combined with `query`. Only the IDs are sent — WHG resolves their geometry server-side. |
| `containment` | string | How `contained_in` / `bounds` membership is tested: `fuzzy` (default — fast, tolerant; uses an H3 cell grid) or `exact` (precise polygon geometry). Use `exact` when boundary precision matters. |
| `relation` | string | Spatial relation for `contained_in` / `bounds` / a circle: `intersects` (default — any overlap with the region) or `within` (the place's whole geometry must lie inside the region; border-straddling features are excluded). Equivalent for point places. Reliable `within` requires `containment=exact`. **Exception:** a circle with no `query` defaults to `within` (see [Circle-only queries](#circle-only-queries)). |
| `lat`, `lng`, `radius` | float | Circular search: latitude (-90–90), longitude (-180–180), radius in km. All three required together. With a `query` the circle restricts the name matches; without one it returns the places in the circle (radius at most 500 km): see [Circle-only queries](#circle-only-queries). |
| `userareas` | array | IDs of user-defined stored areas. |
| `area_only` | boolean | Return only candidates with at least one **areal (polygon)** geometry, i.e. those whose `is_area` is true. Point-only and line-only places are excluded. Use it when you are looking for a **container** (a region to pass on as `contained_in`), so the candidates you get back can all serve as one. It is a filter, not a re-rank: the `score` and `match` of the candidates that remain are unchanged, and `limit` still returns up to that many areal candidates. Default `false`; omitted, results are exactly as before. OpenRefine-style property: `whg:area_only` (`true`/`false`). When set, the legacy WHG index (which has no geometry-shape flag) is not searched; the gateway answers alone. |

The `bounds` parameter accepts two formats:

- **Plain GeoJSON geometry** (preferred): `{"type": "Polygon", "coordinates": [[[...]]]}` — any `Polygon` or `MultiPolygon` geometry.
- **GeometryCollection wrapper**: `{"geometries": [{"type": "Polygon", "coordinates": [[[...]]]}]}` — legacy format, still supported for backward compatibility.

```{note}
**`contained_in` accepts a container id with or without the `place:` prefix — both work identically.**
Measured 2026-09-21: `["un:gbr"]` and `["place:un:gbr"]` returned byte-identical result sets and the same
`scope` report (`applied: true, mode: polygon`). So you can feed a candidate's `id` straight back in as a
container without stripping anything.

This page previously described both forms in different sections without saying they were equivalent,
which read as a contradiction.
```

```{important}
**A container that cannot be resolved does not silently widen your search — the query fails closed.**
It returns no results and reports the container in `scope.containers_unresolved` with
`scope.applied: false`, rather than answering with unscoped results. So an empty `result` beside
`scope.applied: false` means *"we could not apply your region"*, not *"nothing is there"*.

⚠️ Not every place can serve as a container. A candidate needs a usable polygon — check `has_geom` on
the candidate before adopting it as a parent, and expect point-only records (many Getty TGN concepts,
for instance) to be rejected at this step.
```

**Filtering by place ID (`contained_in`)** is the most convenient way to scope results to a region you can already name — a country (`un:ita`), an administrative area (`osm:r365331`), or any other place with a polygon. For example, `{"contained_in": ["un:ita"], "containment": "exact", "relation": "within"}` (no `query`) returns the places whose geometry lies entirely within Italy. With `relation: "intersects"` (the default) a feature need only overlap the region, so large/historical polygons that straddle the border are included.

```{note}
The legacy `GET /api/spatial/` (nearby and bounding-box search) is **deprecated**. Use the spatial
filters above in a spatial-only query instead; see
[Mapping legacy spatial queries](#mapping-legacy-spatial-queries).
```

##### Circle-only queries

A query with `lat`, `lng` and `radius` and **no `query`** asks for "the places in this circle":

```json
{"queries": {"q0": {"lat": 51.5074, "lng": -0.1278, "radius": 10, "limit": 50}}}
```

- **`type` is not needed.** A batch with no `type` is reconciled against places when any query in
  it has `query` text **or** a constraint that stands on its own: a circle, `bbox`/`bounds`,
  `contained_in`, `dataset`, or the `whg:within_radius` / `whg:within_bbox` / `whg:contained_in`
  properties. Only a query with none of these (OpenRefine's type-guessing probe) gets the
  `Guessing Result` placeholder candidates. Sending
  `"type": "https://whgazetteer.org/static/whg_schema.jsonld#Place"` is still accepted.
- **"In the circle" means `relation: within` by default**: the place's geometry must lie inside the
  circle, so a country or empire that merely overlaps it is not returned as a place near its
  centre. Send `"relation": "intersects"` to get those too. A circle *with* a `query` keeps the
  general default, `intersects`.
- **The circle is approximate.** It is matched as a disc of H3 cells that covers it, trimmed to reach at most about 1.3 times the radius
  so that nothing inside the radius is lost; places just outside the radius can match.
  `containment` makes no difference to a circle.
- **The radius is at most 500 km.** A larger nameless circle is refused with a per-query `error`
  (the other queries in the batch are still answered). Use `contained_in` or `bbox` for a larger
  area.
- **Results are not ranked, and not nearest-first.** With no name there is nothing to score: every
  candidate has `score` 0 and `match: false`, and which candidates fill `limit` is not decided by
  distance. Use a smaller circle if you want the places closest to the centre, or sort on
  `repr_point` yourself.
- At most 500 candidates are returned per query, whatever `limit` asks for (see `limit` below).

Until the fix of November 2026 this documented query shape returned nothing: without `type` it got
the placeholder candidates, and with `type` the gazetteer service was never asked about the circle.

#### Other

| Parameter | Type | Description |
|---|---|---|
| `dataset` | integer or string | Only places of this one WHG dataset. See [Restricting to one dataset](#restricting-to-one-dataset). |
| `unlocated` | boolean | Include results with no spatial metadata (default: true). |
| `lang` | string | ISO 639-1 code (case-insensitive, e.g. `en`, `de`, `cy`) for the **language of the query name**. Phonetic and fuzzy matching condition the query's phonetic embedding on it, which can change which similar-sounding names rank highest. Anything that is not a two- or three-letter code is treated as unknown (`und`), never as an error, and omitting it is the same as `und`. A client-supplied query vector, where you send one, takes precedence for its own query. OpenRefine-style property: `whg:lang`. |
| `limit` | integer | Maximum results per query (default: 100, max: 1000; a larger value is treated as 1000, a value below 1 as 1). This is the standard Reconciliation API v0.2 parameter name. `size` is accepted as an alias. The gazetteer service contributes at most **500** candidates per query, so a query it answers alone (any spatially scoped query, `area_only`, `mode: "familysearch"`) returns at most 500. |
| `offset` | integer | Skip this many ranked results (default 0, max 2000): page through a long candidate list with `limit` + `offset`. The candidate pool is bounded, so very deep offsets run out. This is FamilySearch's `start`. |

##### Restricting to one dataset

`dataset` keeps only the candidates that are places of one dataset contributed to WHG:

```json
{"queries": {"q0": {"query": "Sherborne", "dataset": 1234}}}
```

- **Naming the dataset.** Give its id (`1234`, `"1234"` or `"whg:1234"`) or its label
  (`"my_dataset"`). Any other value, such as a list or `true`, is refused with a per-query `error`.
  An empty string counts as no `dataset`.
- **Only WHG places.** Every candidate has an `id` of the form `place:whg:1234:<src_id>`, whether it
  came from the older WHG index or from the gazetteer service. `dataset` implies `namespaces: "whg"`.
  If you also send `namespaces` without `whg`, nothing is searched and `result` is empty.
- **A dataset you cannot see.** A dataset that does not exist and one that is not visible to you
  (not public, under embargo, and not one you own or collaborate on) give the same answer: an empty
  `result`, with no error. Neither is confirmed to exist.
- **`dataset` may stand alone.** With no `query` it asks for the places of that dataset, taken from
  the older WHG index (the gazetteer service needs a name or a spatial constraint). They are not
  ranked, and at most `limit` are returned. Combined with a circle, `bounds` or `contained_in`, the
  gazetteer service answers and the dataset is applied to what it returns.
- **Fewer than `limit`.** The gazetteer service has no dataset filter of its own, so for a `dataset`
  query WHG asks it for its maximum of 500 WHG candidates and keeps those of the dataset. If more than
  500 WHG places rank above the dataset's own places, some of the dataset's places are missed. The
  older WHG index filters by dataset inside the search, so there `limit` counts only the dataset's
  places.

Until 18 November 2026 `dataset` was accepted but filtered nothing: the response held candidates
from every source.

### FamilySearch Mode

```{admonition} Beta
`mode: "familysearch"` is available on `POST /reconcile` with your API token. Request and response
details may still change.
```

Three things differ from the other modes on whgazetteer.org: only the gazetteer service is searched
(never the older WHG index, which cannot read this syntax); `offset` is accepted **only** with this mode
and is refused with an error otherwise, so a client can never mistake page 1 for page 2; and a client
`embedding` is ignored, because the mode is never phonetic.

A client written for FamilySearch's [Read Places](https://developers.familysearch.org/main/reference/readplaces)
API can send its query unchanged. Set `mode` to `familysearch` and put the FamilySearch `q` string in
`query`:

```json
{"queries": {"q0": {"query": "name:\"par*,france\" +date:1800/1900", "mode": "familysearch", "limit": 10, "offset": 0}}}
```

The `q` string is translated into WHG's own parameters **before anything is searched**.

```{important}
**No phonetic search runs in this mode.** FamilySearch's matching is lexical, so the translation uses
only lexical queries: an exact name, a prefix, a wildcard, or an edit-distance fuzzy match. A name
that only *sounds* like an indexed one will not match here, unlike in `fuzzy` mode. Use `fuzzy` mode
for spelling variants and cross-script matches.
```

#### Query syntax

`q` is a space-separated list of `name:value` pairs. A value containing spaces or commas is quoted:
`name:"New York, New York"`. An operator may precede the name: `+` requires the pair, `-` excludes.
A trailing `~` makes `name` fuzzy, and makes `parentId` match any descendant. `\` escapes a
character, including a literal wildcard.

| FamilySearch pair | What it does here |
|---|---|
| `name:England` | **Exact**, case-insensitive match on a place name. This is the default, as in FamilySearch. |
| `name:Baden~` | **Edit-distance fuzzy** match on the name, without phonetics. |
| `name:par*` or `name:p?ris` | **Wildcard** match (`*` any run, `?` one character). A wildcard may not start the name, and may not be combined with `~`: either is rejected with a 422, as FamilySearch itself does. `\*` is a literal asterisk. |
| `partialName:Par` | **Type-ahead** prefix match. If given, `name` is ignored. |
| `name:"par*,france"` | A name *within* a place: everything after the first comma is the jurisdiction hierarchy, **smallest first**. The country becomes a country filter and an administrative parent becomes a `contained_in` scope. A parent that cannot be resolved is reported in `warnings` and **not** applied. |
| `+date:1800/1900` or `+date:1823` | Required year window: becomes `start` and `end`. `1800/` and `/1900` give an open end. An optional `date` (no `+`) only influences ranking in FamilySearch, and WHG does not rank by date, so it is **not applied** and a warning says so. |
| `+typeId:186` | Required place type. Only FamilySearch type ids in WHG's crosswalk are understood (currently `186`, cities, becomes feature class `P`). Other numeric ids are reported and ignored. **Feature classes exist only on GeoNames records**, so this restricts the results to GeoNames places; other sources classify places in their own vocabularies. You can pass a WHG source type instead (`typeId:A.PCLI`) or an AAT id (`typeId:aat:300008347`). `typeGroupId` is not supported. |
| `+parentId:un:fra~` | Required parent: becomes `contained_in`. **The value must be a WHG place id** (`gn:…`, `un:…`, with or without the `place:` prefix), not a FamilySearch id: the two systems do not share identifiers. Without `~` FamilySearch means *direct* parents only; WHG has no direct-parent relation and applies any containment, and says so in `warnings`. `-parentId` and an optional `parentId` are not applied. |
| `latitude`, `longitude`, `distance` | Proximity search. All three are required together. `distance` is `45K` (km) or `10M` (miles); with no unit it is miles, as in FamilySearch. |
| `placeHint` | Not supported: reported and ignored. |

`start` and `count` in FamilySearch are `offset` and `limit` here. Unknown keys are reported, never
silently dropped.

#### What comes back

The ordinary [result format](#result-format), plus a `familysearch` object on the response (not on each
candidate) that shows exactly what was done:

```jsonrelaxed
{
  "familysearch": {
    "q": "name:\"par*,france\" +date:1800/1900",
    "phonetic": false,                       // always false in this mode
    "mode_applied": "wildcard",              // exactci | lexfuzzy | wildcard | starts
    "applied": {"query": "par*", "ccodes": ["FR"], "start_year": 1800, "end_year": 1900},
    "resolved_parents": [{"component": "france", "kind": "country", "code": "FR", "source": "alias"}],
    "warnings": [],                          // every parameter that could not be honoured, and why
    "ignored": []
  }
}
```

Always read `warnings`. A FamilySearch client that sends a parameter WHG cannot honour gets a result
set that is *wider* than it asked for, and `warnings` is the only place that says so.

```{note}
`confidence` is **omitted** in this mode: it measures how well a *phonetic or fuzzy* candidate's name
matches, and an exact, wildcard or prefix match has no such measure. Results are not ranked by name
quality either; they are the places that satisfy the query.
```

### Source Namespaces

WHG searches across many place indices. Each source is identified by a **namespace prefix**, which
appears in every candidate `id` and keys the response-root `attribution` object.

```{important}
**`GET /api/sources/` is the authoritative list — read it rather than hard-coding this table.**
Sources are added and retired, and the endpoint carries each one's licence and provenance. The table
below was generated from it on **2026-12-26** and is a convenience, not a contract.
```

| Namespace | Source | Core | Years covered | Compiled |
|---|---|---|---|---|
| `gn` | [GeoNames](https://www.geonames.org) | ✅ | [0, 2026] |  |
| `tgn` | [Getty TGN](https://www.getty.edu/research/tools/vocabularies/tgn) | ✅ | [-9999, 2026] |  |
| `wd` | [Wikidata](https://www.wikidata.org) | ✅ | [-10000, 2126] |  |
| `alc` | Alcedo | | [1786, 1789] |  |
| `chgis` | [China Historical GIS (CHGIS)](https://sites.fas.harvard.edu/~chgis) | | [-762, 1982] |  |
| `clio` | [Cliopatria](https://github.com/Seshat-Global-History-Databank/cliopatria) | | [-3399, 2024] |  |
| `dgsd` | Digital Gazetteer of the Song Dynasty | | [957, 1274] |  |
| `dp` | [D-PLACE](https://d-place.org) | | [-6500, 2025] |  |
| `gb` | [GB1900](https://www.pastplace.org/data/#tabgb1900) | | [1888, 1914] |  |
| `hgis` | HGIS de las Indias | | [1701, 1808] |  |
| `iv` | Index Villaris | | [1680, 1680] |  |
| `kain_par` | Ancient Parishes & Places of England & Wales (pre-1850) | | [open, 1851] | 1851 |
| `nl` | [Native Land](https://native-land.ca) | | — | 2026 |
| `ofs` | [Ottoman NFS Gazetteer](https://doi.org/10.5281/zenodo.7351936) | | [1830, 1849] |  |
| `og` | Ottoman Gazetteer (ottgaz) | | [1205, 2000] |  |
| `ohm` | [OpenHistoricalMap](https://www.openhistoricalmap.org) | | [-10000, 2050] |  |
| `osm` | [OpenStreetMap](https://www.openstreetmap.org) | | [-8000, 2119] |  |
| `osm_misc` | OSM/OHM (Miscellaneous) | | — |  |
| `pl` | [Pleiades](https://pleiades.stoa.org) | | [-9999, 2100] |  |
| `po` | [PeriodO](https://perio.do) | | [-4567998050, 3000] |  |
| `tm` | [Trismegistos](https://www.trismegistos.org) | | [-1538, 1998] |  |
| `ukhc` | [UK Historic Counties](https://county-borders.co.uk) | | [1542, 1974] |  |
| `un` | [UN Countries](https://geoportal.un.org) | | — | 2025 |
| `vob_cty` | GBHGIS Administrative Counties of England & Wales, 1911–1971 | | [1911, 1981] |  |
| `vob_lgd` | GBHGIS Local Government Districts of England & Wales, 1911–1971 | | [1911, 1981] |  |
| `vob_rc` | GBHGIS Registration Counties of England & Wales, 1851–1911 | | [1851, 1921] |  |
| `vob_rd` | GBHGIS Registration Districts of England & Wales, 1851–1911 | | [1851, 1921] |  |
| `whg` | Specialist Gazetteers | | — |  |

Candidate identifiers take the form `place:<namespace>:<local-id>` — for example
`place:whg:1319:277`, `place:gn:1004740`. The `place:` prefix is the OpenRefine entity-type marker;
everything after it is the gazetteer's own identifier. See
[Result Format](#result-format) for how to feed one back as a `contained_in` container.

When `namespaces` is omitted, all available sources are searched except those on the default
exclusion list. When specified, only the listed sources are queried, which can improve both
performance and relevance.

**Examples:**
- `"namespaces": "whg"` — search WHG specialist gazetteers only
- `"namespaces": "gn,tgn"` — search GeoNames and Getty TGN
- `"namespaces": "whg,gn"` — search WHG and GeoNames

> **Note:** The `gb` namespace (GB1900) is excluded from results by default to reduce noise. To
> include it, pass an empty `exclude_namespaces` list via the gateway API.

```{versionadded} 2026-10-09
Gateway search and reconcile responses now say which exclusion was applied, in a root-level
`namespaces_excluded` array (for example `["gb"]`), so a client can tell a user that a source was left
out. It is `[]` when you passed an explicit `namespaces` scope (which overrides the exclusion) or no
exclusion applied. It sits beside `namespaces_searched`. The WHG Atlas passes it through from its
`/atlas/search/` endpoint and shows a note under the results. The public `/reconcile` endpoint does not
forward it.
```

#### Temporal extent in `GET /api/sources/`

Each entry in `GET /api/sources/` carries `temporal_extent`: `[earliest, latest]`, in years, where a
negative year is BCE. Read it as the period a source *covers*, not the date it was compiled. When a
source is a snapshot, the date it was compiled is in `source_year`, which is otherwise `null`.

```{versionadded} 2026-12-26
`source_year`. In the table above it is the **Compiled** column: `kain_par` 1851, `nl` 2026, `un` 2025.
```

⚠️ **BCE years are astronomical** (year 0 is 1 BCE, so `-499` means 500 BCE) for `wd`, `tgn`, `pl`,
`tm`, `po`, `ohm`, `chgis` and `clio`. Other sources are served as they were supplied: contributed data
is numbered historically wherever it can be tested, and OSM has no stated convention. CE years are
unaffected.

```{versionadded} 2026-10-09
Sources that are snapshots no longer publish their compilation year as if it were their coverage.
`kain_par` (pre-1850 parishes) is `[null, 1851]`: an **open start** and an end at the 1851 census its
geometry is aligned to. `un` (UN Countries) and `nl` (Native Land) are `[]`. Previously they read
`[2025, 2025]` and `[2026, 2026]`.
```

- **`null` as the start or end** means that end is open, not that the value is missing. Test for `null`
  before doing arithmetic on it.
- **`[]`** means no coverage range is known for the source. It is not a zero-length range.
  `whg` (contributed datasets) and `osm_misc` are also `[]`.

### Result Format

Each entry in a query's `result` array is an object with the following fields:

| Field | Type | Description |
|---|---|---|
| `id` | string | Entity ID (e.g. `place:169687`, `place:gn:745044`). The namespace prefix identifies the source — see [Source Namespaces](#source-namespaces). |
| `name` | string | Canonical name of the matched entity. |
| `score` | number | Match score on a **0–100** scale (note: not the 0–1 range some Reconciliation API examples imply). ⚠️ **Relative, not absolute: normalised per query against the best candidate for that query, so the top hit is always ~100** — including when it is the best of a bad lot. Scores from different keys in one batch are on different scales and must not be compared. Use `confidence` for an absolute measure. |
| `match` | boolean | `true` if WHG considers this the best confident match for the query. When no result is flagged, treat the highest-scoring entry as the best candidate. |
| `description` | string | Short human-readable summary, typically of the form `"Country: XX"` for places, where `XX` is an ISO 3166-1 alpha-2 code. Useful as a post-hoc sanity check — see [Filter Behaviour](#filter-behaviour-and-common-pitfalls) below. |
| `alt_names` | array | Variant toponyms in any language. |
| `has_geom` | boolean | `true` if the matched place is backed by a full **polygon** geometry — i.e. it can itself serve as a `contained_in` region for a subsequent spatial query. Point/line-only places report `false`. Use this to pick valid parents when reconciling hierarchically (resolve a place, then scope its children with `contained_in: ["place:<id>"]`). |
| `namespace` | string | The source gazetteer this candidate came from (e.g. `gn`, `tgn`, `whg`). Look it up in the response-root `attribution` object to get that source's licence — see [Source Terms and Attribution](#source-terms-and-attribution). |
| `type` | array | The protocol's **entity type**: `…/whg_schema.jsonld#Place` for a place (`#Period` for a period), identical for every place candidate whatever its source. It does **not** say what kind of place this is; for that use `place_types`. |
| `confidence` | number | **Absolute** match quality, 0–100, unlike `score` which is relative to the response. ⚠️ **Measures name match only and carries no geographic term** — it cannot tell you the candidate is the right *place*. Omitted entirely when unmeasured, so "not measured" stays distinguishable from "measured badly"; test for presence before thresholding. |
| `repr_point` | array | `[lon, lat]` representative point, guaranteed to lie within the candidate's own geometry. Useful as a cheap post-filter when a containment scope is coarser than you want. |
| `ccodes` | array | ISO 3166-1 alpha-2 country codes as the source recorded them. |
| `place_types` | array | **What the place is, in the source's own vocabulary**: a list of `{"identifier", "label"}` objects. `identifier` is normally the URI of the source's own term (e.g. `http://www.wikidata.org/entity/Q515`, `https://www.geonames.org/ontology#P.PPL`), with `label` naming the vocabulary (`wikidata`, or the GeoNames feature class such as `P`). AAT concepts appear as `aat:<number>`. Some contributed records have no URI, and their `identifier` is empty or a plain term. A client that wants settlements, say, filters on this field, not on `type`. Frequently `[]`. |
| `wikipedia` | array | Wikipedia links, where known. Frequently `[]`. |

```{versionadded} 2026-10-09
About 2.7 million Wikidata (`wd`) records were ingested with a bare identifier such as `Q12345` as their
title, because the entity had no label in the extract's language. Gateway search hits, reconcile
candidates and place details now show the record's preferred toponym instead (the first English name,
else the first name), and carry the original identifier as **`qid_title`**. `qid_title` is `null`
whenever the title is as stored, so it doubles as a flag that a title was replaced. The permanent fix
is at ingest ([place#290](https://github.com/WorldHistoricalGazetteer/place/issues/290)); `qid_title` will
then become `null` for those records. The public `/reconcile` response carries the repaired name in
`name` but does not forward `qid_title`.
```

```{note}
The five rows above were absent from this table until 2026-09-21, though all five have been emitted for
some time. Verified against a live response rather than read off a specification.

⚠️ `id` carries a **`place:` prefix** — `"place:whg:1319:277"`, `"place:gn:1004740"`. See the note under
[Spatial Filtering](#spatial-filtering) on feeding one back as a container.
```

#### Keys beside `result`, and keys at the response root

Measured from a live response, 2026-09-21. **Most of these sit inside each query's object, next to
`result` — not at the top level.** Getting that wrong is the difference between reading a per-query
failure marker and never finding it.

**At the response root**, alongside your query ids:

| Key | When present | Meaning |
|---|---|---|
| `attribution` | always | Licence and rights terms for the sources searched, keyed by namespace — including [`redistributable`](#redistributable--which-matches-you-will-be-able-to-fetch), which tells you in advance whether you will be allowed to fetch a source's records. See [Source Terms and Attribution](#source-terms-and-attribution). |
| `messages` | rarely | Service-level notes. ⚠️ Omitted entirely when empty, so its absence is the normal case and presence cannot be tested for. Do not build a contract on it. |

⚠️ **A client iterating response keys as query ids must skip both.**

**Inside each query's object**, alongside `result`:

| Key | When present | Meaning |
|---|---|---|
| `namespaces_searched` | always | Which sources were actually searched for *this* query. The root `attribution` is built from this rather than from the ids returned, because a source can be searched, match nothing, and still be one whose terms you need. |
| `variants_used` | always (may be `[]`) | Name forms **you** supplied that were searched. |
| `derived_forms` | always (may be `[]`) | Name forms the service derived **on your behalf** — e.g. de-bracketing `Broxbourn (St. Augustine)`. Reported separately from `variants_used` so you can tell what you asked for from what was done for you. |
| `scope` | when `contained_in`/`bounds`/radius was requested | Whether the containment scope was applied, and how: `applied`, `mode` (`polygon` / `linked-polygon` / `none`), `approximate`, and four `containers_*` lists including `containers_unresolved`. |
| `geojson` | on an empty result | Always `null`. **Not a failure marker** — it is what the empty-result path emits. |
| `gateway` | **only on failure** | The upstream gazetteer service did not answer this query. |

```{important}
**`gateway` is a presence-means-failure key, and an empty `result` beside it is not evidence of absence.**

```jsonrelaxed
{ "q1": { "result": [],
          "gateway": { "answered": false, "error": "timeout" } } }  // timeout|connection|http|unexpected
```

Before this existed, a query whose upstream call failed came back as an ordinary empty result — so
callers recorded outages as honest misses, hardest on the largest runs, which are the ones nobody
re-checks by hand. One external client banked **78% of a 2,494-query run as misses** during a single
saturation episode.

**Retry that query; never cache it as unmatched.** And do not use the absence of
`variants_used`/`derived_forms` as a liveness test — that worked by accident and is not a defended
invariant.
```

```{note}
A scoped query that the service could not constrain **fails closed**: it returns no results and reports
`scope.applied: false` with the container in `containers_unresolved`, rather than answering with
unscoped results. An empty `result` with `scope.applied: false` therefore means *"we could not apply
your region"*, not *"nothing is there"*.
```

### Interpreting `confidence`

`confidence` is the gateway's **absolute** assessment of match quality on a 0–100 scale. Unlike
`score` it is comparable between queries, which is what makes it usable as an accept/review
cut-off.

Measured bands ([place#206](https://github.com/WorldHistoricalGazetteer/place/issues/206),
re-measured against the live gateway):

| What matched | `confidence` |
|---|---|
| Exactly as spelled | 100 (an exact match on a *variant* name: 90) |
| A derived head-word match (`Bury St. Edmunds, Suffolk`) | 87–91 |
| Lexically near (`Broxbourn (St. Augustine)` → Broxbourne) | ~32 |
| **Noise — and phonetic-only matches, correct or not** | 22–26 |

```{warning}
**A phonetic-only match scores in the noise band.** Where there is no lexical evidence either way,
a correct phonetic match and a meaningless one are not distinguishable by this number. That is a
property of the measure, not a fault in it — and it is why WHG's own interface refuses to
auto-confirm on phonetic evidence alone.
```

WHG's Map your Data uses a floor of **30**, sending everything below it to human review. That is the
gateway's recommended line, and it sits in an observed gap between **25.7 and 32.1** — real, but
narrow on the near-miss side. Treat 30 as a floor to build on rather than a setting that will sort
your data for you, and re-check it against your own corpus rather than assuming it is fundamental.

```{warning}
**`confidence` measures name-match quality only. It carries no geographic term, and it cannot
distinguish two places that share a name.**

Containment is applied upstream as a filter on which places are *eligible*; it never enters the
score. So identically-named places are separated by `contained_in` or not at all — `confidence` has
nothing to separate them with, and is **not** degraded when it cannot.

Measured on the run that prompted this page: all three US candidates for `Ireland` scored **91.7**;
all three `Bego` candidates — in DR Congo, Turkey and Indonesia — scored **80.0**. A high confidence
on a wrong-country result is not a malfunction. The name did match. The remedy for wrong-country
results is [The Query Model](#the-query-model), not a higher threshold.
```

```{important}
**Test for presence before thresholding.** `confidence` is **omitted entirely** when it was not
measured — deliberately, so that *"not measured"* stays distinguishable from *"measured badly"*.
Absence never means zero.

It is currently absent on legacy-path candidates and outside `fuzzy` and `phonetic` modes, so **a
single unscoped query can return a mix** of candidates with and without it. Code that reads a
missing `confidence` as `0` will silently discard the legacy candidates; code that reads it as `100`
will auto-accept them. Branch on presence explicitly.

Making that behaviour predictable is tracked as
[place#214](https://github.com/WorldHistoricalGazetteer/place/issues/214), which has **not** landed —
so the mix described here is the current state, not a settled contract.
```

### Deciding Whether a Result Is Ambiguous

The hard question is not *"did anything match?"* but **"can I accept this without looking at it?"**
Neither ranking field will answer it on its own: `score` saturates at ~100 for the best candidate in
every query, and `confidence` speaks only to the name.

You do not need anything we have not already sent you — the fields WHG's own Map your Data interface
uses to decide whether a match can be auto-confirmed are all present in the reconcile response.

#### The rule WHG's own interface applies

Map your Data auto-confirms a row only if it passes **all four** tests below, in order. Failing any
one sends the row to **human review** — it never rejects the candidate outright. Every field it
consults is in the reconcile response, so you can implement the same rule today.

Let `top` be the first candidate and `cands` the full list for that query.

**1. Is it a candidate at all?** `top.match === true` — the service matched the name exactly — **or**
`top.score` clears whatever threshold you have set.

**2. Is there evidence in the spelling?** This is the primary gate, and it branches on whether
`confidence` is present:

- **`confidence` present** (a finite number): require **`confidence >= 30`**. Nothing else is
  consulted.
- **`confidence` absent** (legacy path, or a mode other than `fuzzy`/`phonetic`): fall back to a
  lexical similarity of at least **0.45** between your row's own name forms — the cell value plus any
  variants you derived — and the candidate's `name` together with its first 20 `alt_names`.

  ```{note}
  Two sub-rules make that fallback more forgiving than it looks, and the second is the opposite of
  what most readers assume:

  - If `candidate.match === true`, it passes immediately. The service matched the name exactly;
    there is nothing to second-guess.
  - If **none** of your name forms shares a comparable script with **any** candidate name, it also
    passes. The guard **abstains** when it has no basis to judge rather than withholding — the
    reasoning being that there is no value to compare against, so inventing a reason to withhold
    would be arbitrary.
  ```

  The purpose of this test is to require evidence in the **spelling**. Because a phonetic-only match
  scores in the noise band (see [Interpreting `confidence`](#interpreting-confidence)), it cannot
  clear 30, and so goes to review. That is deliberate: it is a tightening for cross-script matching,
  where the lexical guard stands aside and such matches previously auto-confirmed unchecked.

**3. Does a rival tie it?** Walk the candidates from index 1 for as long as
`candidate.score >= cands[0].score`:

- **An inexact name is no rival to an exact one, however the scores tie.** If `top.match` is true and
  the rival's is not, skip it. Searching *Sherborne* turns up *Sherborne railway station* at the same
  score, and relevance scoring alone cannot separate them.
- Otherwise, if the rival's **`name` differs or its `description` differs** → **ambiguous; withhold.**
  Note that a second *exact* candidate does count: two different places genuinely called Sherborne is
  real ambiguity.
- **Identical `name` and identical `description` is the same place from two sources** — deduplication,
  not ambiguity. The comparison is exact string equality on both fields, with a missing `description`
  treated as `""`.

**4.** Otherwise, auto-confirm.

```{note}
This rule compares **names**. It will not catch the failure described next, in which the names agree
perfectly and the places do not.
```

#### Same name, different place

This is the failure that costs whole runs, and it is invisible to both ranking fields **because the
names genuinely agree**. Two response fields settle it:

- **`ccodes`** — candidates sharing a name but sitting in different countries are alternatives, not
  corroboration.
- **`repr_point`** — candidates hundreds of kilometres apart are alternatives even within one
  country.

The query `"Bego, Beriut, Syria"` returned three candidates:

| `name` | `ccodes` | `score` | `confidence` |
|---|---|---|---|
| Bego | `["CD"]` | 100 | 80.0 |
| Bego | `["TR"]` | 100 | 80.0 |
| Bego | `["ID"]` | 100 | 80.0 |

Nothing in `score` or `confidence` marks this as a problem, and nothing should: every one of those
numbers is honest. Three different places really are called *Bego*, and the name really did match
all three equally well. The disagreement lives in `ccodes`, and only `ccodes` shows it.

```{warning}
**A tie across candidates in different countries is the signature of a query that was never scoped.**
Treat it as a prompt to go back and supply `contained_in` — see
[The Query Model](#the-query-model) — rather than as a result to threshold. No cut-off on `score` or
`confidence` will separate these three, because there is nothing in either field to separate them
with.
```

```{note}
Deduplication is not ambiguity. The same physical place reached through several gazetteers will
appear as several candidates; candidates agreeing on both `name` and `description` are usually one
place described more than once, not competing answers. Compare `ccodes` and `repr_point` before
treating a cluster as a conflict.
```

### Filter Behaviour and Common Pitfalls

Because WHG aggregates several upstream sources (GeoNames, Wikidata, OSM/OHM, Getty TGN, Pleiades, contributor datasets) that differ in how completely they populate metadata, three of the filters can be unexpectedly aggressive. Understanding when each one bites makes reconciliation results far more useful, especially for historical-place workflows.

- **`fclasses` currently restricts results to GeoNames — and this is a defect, not a design.** Measured on the live index (2026-09-21): 99.96% of `gn` records carry a feature-class letter, and **0%** of `whg`, `osm`, `wd`, `tgn` and `ohm` records do. Those namespaces populate the same field with AAT type labels (`"bay"`, `"mountain"`) instead, so no feature-class letter can ever match them. Applying `fclasses=["P"]` therefore silently narrows your search to one source: `query="Venice", fclasses=["P","S"]` returns 62 hits, **all of them `gn`**.

  ```{warning}
  Contributors who supply an `fclasses` column in LP-TSV **cannot filter their own published records by
  it** — the values are stored but do not reach the search index. Tracked as
  [place#286](https://github.com/WorldHistoricalGazetteer/place/issues/286).
  ```

  **Direction of travel:** the Atlas interface is retiring feature-class filtering in favour of **AAT
  types**, which are hierarchical and can therefore be far more precise than seven single letters. Whether
  the reconciliation API follows is not yet decided ([place#286](https://github.com/WorldHistoricalGazetteer/place/issues/286)).
  Treat `fclasses` as stable for now, but prefer `types` for new integrations.

  ```{note}
  **One caveat if you are migrating today: AAT matching is currently exact, not hierarchical.** The
  `types` filter matches the concept itself, and the field that would carry ancestors (`types.aat_paths`)
  is present in the index but **not yet populated**. So asking for a broad concept does *not* return
  everything beneath it — you must name the specific concepts you want. Coverage is also uneven: AAT
  identifiers are mapped for some sources and not others
  ([place#142](https://github.com/WorldHistoricalGazetteer/place/issues/142),
  [place#273](https://github.com/WorldHistoricalGazetteer/place/issues/273)).

  Until those land, `fclasses` remains the only way to make a *coarse* feature cut — over GeoNames
  records only.
  ```

  ```{versionchanged} 2026-09-21
  An earlier version of this page said `fclasses` was "sparsely populated upstream" and advised omitting
  it, citing `query="Sardinia", fclasses=["A"]` returning 0 results. **That example no longer holds — it
  now returns hits.** The zeroes were caused by a query bug ([place#267](https://github.com/WorldHistoricalGazetteer/place/issues/267),
  fixed 2026-09-21): the filter was matched against an analysed field without lower-casing, so the
  documented upper-case letters never matched anything, for anyone, ever. The old advice described a code
  defect as a property of the data.
  ```

- **`start` and `end` are hard filters; `undated=true` is not a window-widener.** The `undated=true` flag only includes records that carry *no* temporal metadata. Records that *do* carry dates (which is the case for nearly every modern GeoNames or OSM ingestion) are still hard-excluded when those dates sit outside `[start, end]`. The practical consequence: probing a medieval-only window can silently drop the majority of valid hits. Empirical example: `query="Portofino", start=1350, end=1500, undated=true, countries=["IT"]` returns 0 results; the same query without `start`/`end` returns three valid matches. For reconciling historical names against the modern index, consider treating temporal context as a post-hoc disambiguator rather than a pre-filter.

- **`countries` trusts upstream country metadata, which is occasionally wrong or missing.** WHG forwards each source's country tagging without correction, so a legitimate hit can be filtered out when the upstream record is mis-attributed. Empirical example: *Île Sainte-Marguerite* (off Cannes, France) is tagged `Country: IT` in one upstream source and is excluded by `countries=["FR"]`. A robust pattern is to query first with the country filter, and if the result list is empty, retry without it and post-filter on the result's own `description` field — which is itself derived from the source's country tag, so this acts as a self-consistency check rather than a hard veto.

### Geometry Recovery When the Top Hit Has No Centroid

WHG indexes both **source records** (`place:gn:…`, `place:osm:…`, `place:wd:…`, `place:tgn:…`) and **WHG-native abstract entities** (`place:NNN`, no namespace prefix) that aggregate them. The native entity is what `match: true` usually returns, but it does not always carry its own geometry — `whg:geometry_centroid` may come back as an empty array even when the named place clearly has a well-known location.

When this happens, the recommended pattern is to walk through the other results in the same reconciliation response (they typically reference the same physical place via different upstream sources) and request `whg:geometry_centroid` for each until you find one populated. A typical reconciliation of `query="Portofino"` returns five candidate IDs from `gn`, `osm`, and `tgn` namespaces; if the top WHG-native ID has no centroid, the GeoNames or OSM siblings usually do.

### Data Extension Properties

After reconciliation, you can enrich your data with these properties via the extend endpoint:

**Place properties:**

| Property ID | Description |
|---|---|
| `whg:names_canonical` | Preferred/canonical place name |
| `whg:names_summary` | List of all toponyms |
| `whg:names_array` | Names as structured objects |
| `whg:countries_codes` | ISO country codes |
| `whg:countries_objects` | Country objects with code and label |
| `whg:classes_codes` | GeoNames feature class codes |
| `whg:classes_objects` | Feature class objects with label and reference |
| `whg:types_objects` | AAT type objects |
| `whg:geometry_centroid` | Centroid as "lat, lng" string |
| `whg:geometry_geojson` | Full GeoJSON geometry |
| `whg:geometry_wkt` | Geometry as WKT string |
| `whg:geometry_bbox` | Bounding box |
| `whg:temporal_objects` | Temporal data as structured objects |
| `whg:temporal_years` | Temporal range as year values |
| `whg:dataset` | Source dataset name |
| `whg:id_short` | WHG entity URI |
| `whg:id_object` | Entity ID and label as object |
| `whg:lpf_feature` | Complete LPF feature |

**Period properties:**

| Property ID | Description |
|---|---|
| `whg:chrononym_canonical` | Canonical period label |
| `whg:chrononym_variants_array` | Variant labels as objects |
| `whg:chrononym_variants_summary` | Variant labels as strings |
| `whg:periodo_identifier` | PeriodO identifier |
| `whg:period_authority_object` | Authority information |
| `whg:temporal_bounds_objects` | Temporal bounds as objects |
| `whg:temporal_bounds_years` | Temporal bounds as years |
| `whg:spatial_coverage_geometry` | Spatial coverage geometry |
| `whg:spatial_coverage_objects` | Spatial coverage objects |

### Using the WHG Reconciliation API in OpenRefine

The WHG Reconciliation Service allows you to match place names in your spreadsheet data against WHG's comprehensive
collection of historical places. This is particularly useful for disambiguating place names and enriching your data with
standardised identifiers, coordinates, and temporal information.

```{note}
**OpenRefine can reach the containment model described in [The Query Model](#the-query-model)
through the protocol's `properties` array.** A reconciliation client passes per-query filters there,
and WHG accepts these properties:

| Property | Same as the top-level parameter |
|---|---|
| `whg:namespaces` | `namespaces` |
| `whg:countries_codes` | `countries` |
| `whg:classes_codes` | `fclasses` |
| `whg:types_objects` | `types` |
| `whg:contained_in` | `contained_in` |
| `whg:within_bbox` | `bbox`, written `west,south,east,north` |
| `whg:within_radius` | `lat`, `lng` and `radius` together, written `lat,lng,radius_km` |
| `whg:area_only` | `area_only` |
| `whg:lang` | `lang` |

Each value takes the same form as the parameter it stands for; a top-level parameter, if also sent,
wins. `contained_in` ids are case-sensitive bare ids such as `ukhc:LCS`, not URIs. A malformed
`whg:within_bbox` or `whg:within_radius` is reported as an error rather than ignored.
`whg:countries_codes` filters on upstream country tagging, not containment, and inherits the problems
described under [Filter Behaviour](#filter-behaviour-and-common-pitfalls); prefer `whg:contained_in`
for anything finer than a country.
```

#### Prerequisites

1. Install [OpenRefine](https://openrefine.org/download) (version 3.0 or later recommended)
2. Have a dataset with place name columns that you want to reconcile
3. Obtain your WHG API token from your Profile page at whgazetteer.org

#### Step 1: Adding the WHG Reconciliation Service

1. Open your project in OpenRefine
![img.png](img.png)

2. Click on the selector button in the column header containing place names, and select **Reconcile** → **Start reconciling...**
![img_1.png](img_1.png)

3. In the reconciliation dialog, click **Add Standard Service** (bottom left)
4. Enter your personalized reconciliation service URL from your WHG Profile page (see [below](#api-tokens))
![img_2.png](img_2.png)

5. Click **Add Service**

The WHG reconciliation service should now appear in the list of available services.

#### Step 2: Configuring Reconciliation Parameters

After selecting the WHG service, you can configure various parameters to improve matching accuracy:

- **Reconcile each cell to**: Select "Place" (the default entity type)
- **Optional: Also use relevant details from other columns**: Check boxes for any columns containing additional context (e.g.,
  country names, dates, coordinates)
![img_3.png](img_3.png)

#### Step 3: Running Reconciliation

1. Click **Start Reconciling**
2. OpenRefine will send your place names to the WHG API in batches
3. Results will appear in your column with confidence scores
4. Results may include places from multiple sources (WHG, GeoNames, TGN) — the source namespace is encoded in the entity ID

#### Step 4: Reviewing and Confirming Matches

1. Click on cells showing multiple candidates
2. Review the suggested matches in the popup dialog
![img_4.png](img_4.png)

3. Select the correct match or choose "Create new item" if none match
4. Use **Reconcile** → **Actions** → **Match each cell to its best candidate** for bulk acceptance (use carefully!)

#### Step 5: Data Extension (Enrichment)

After reconciliation, you can add properties from WHG to your dataset:

1. Click the reconciled column header
2. Select **Edit column** → **Add columns from reconciled values...**
![img_5.png](img_5.png)

3. Choose properties to add (see [Data Extension Properties](#data-extension-properties) for the full list)
![img_6.png](img_6.png)

4. Click **OK** to add the new columns
![img_7.png](img_7.png)

> **Note:** Data extension works for places from all sources. For some sources, certain properties
> (e.g. `whg:geometry_wkt`, `whg:temporal_objects`) may return empty values if the source data does not include them.

#### Tips for Better Results

- **Pre-process your data**: clean up obvious typos, normalise formatting, and rewrite inverted index
  forms (`Mantaro, Rio` → `Rio Mantaro`) into natural order.
- **Put the place name alone in the reconciled column.** A cell reading `Bego, Beriut, Syria` is
  matched as one long name — see [The Query Model](#the-query-model). Split the container out into
  its own column.
- **Filter by country**: `whg:countries_codes` is the one geographic constraint available through
  OpenRefine, and it is worth using for common toponyms.
- **Filter by namespace**: if you know your places come from one source, restricting to it is faster
  and more relevant.
- **Be careful with temporal filters.** `start`/`end` are **hard** filters, and `undated=true` only
  admits records carrying *no* dates — it does not widen the window. Because most modern GeoNames and
  OSM records do carry dates, a medieval-only window can drop nearly every valid hit. Prefer treating
  period as a post-hoc disambiguator; see
  [Filter Behaviour and Common Pitfalls](#filter-behaviour-and-common-pitfalls).
- **Start with a sample**: test on a small subset before processing a large dataset.
- **Review auto-matches**: `score` saturates at ~100 for the best candidate in every query, so a
  column full of 100s says nothing about quality. Spot-check common place names in particular, and
  see [Deciding Whether a Result Is Ambiguous](#deciding-whether-a-result-is-ambiguous).

#### Batch Reconciliation via API

For programmatic access or very large datasets, you can use the WHG Reconciliation API directly. See
the [full API documentation](https://whgazetteer.org/api/schema/swagger-ui/) for details on query structure and response
formats.

Before writing a bulk client, read [Batching, Quotas and Retries](#batching-quotas-and-retries)
above — it covers how many queries fit in one request, how the daily quota is counted, and how to
handle errors without hammering the service.

## Genealogy Place Strings API

```{admonition} Beta
`POST /genealogy/place` on whgazetteer.org requires your API token, as `/reconcile` does. Each place in
a request counts as one query against the same per-minute budget (an over-limit request gets `429` with
`Retry-After`), and the daily quota applies. Embargoed and withheld sources are removed from the
candidates exactly as in `/reconcile`. Request and response details may still change.
```

Paths below are those of the gateway; on whgazetteer.org drop the `/api` prefix
(`https://whgazetteer.org/genealogy/place`).

Family-history services export a place as **one comma-delimited string** that carries its own
administrative hierarchy: `Ballymena, County Antrim, Ireland`. The matching model cannot use that text.
As [The Query Model](#the-query-model) explains, hierarchy has to arrive as **resolved identifiers**,
and a bare name with no country or region cannot be placed by anyone. This endpoint does the
translation for a caller that only has the service's string:

1. **Parse** the string into ordered components (see [Parsing](#parsing)).
2. **Recognise the country**, from a built-in alias table (`USA`, `Deutschland`, `Holland`, …) and
   otherwise from the index.
3. **Resolve each administrative level** from the broadest to the narrowest, each *inside* the
   previous one.
4. **Search the locality** down a [relaxation ladder](#the-relaxation-ladder) and report which rung
   answered.

### Endpoints

| Endpoint | Method | Description |
|---|---|---|
| `/api/genealogy/place` | POST | Resolve one place string or a batch (at most 25) |
| `/api/genealogy/services` | GET | The service profiles, and whether each is documented or assumed |

### Request

```json
{
  "service": "gedcom",
  "places": ["Ballymena, County Antrim, Ireland", "Brussels, Germany", "Newport"],
  "form": "City, County, Country",
  "size": 5
}
```

| Field | Type | Description |
|---|---|---|
| `service` | string | A profile from `GET /api/genealogy/services`: `gedcom`, `treealive`, `familysearch`, `ancestry`, `myheritage`, `findmypast`, `wikitree`, or `generic` (default; order is inferred). |
| `place` / `places` | string / array | One string, or a batch of at most **25**. Each string costs several index lookups, so the batch is bounded. |
| `form` | string | A GEDCOM header `PLAC.FORM`, e.g. `City, County, State, Country`. Declares each component's level. |
| `order` | string | `small_to_large`, `large_to_small` or `auto`. Overrides the profile's order. |
| `separator` | string | Overrides the separator (default `,`). |
| `mode` | string | Name matching for the locality: `fuzzy` (default), `exact`, `starts`, `in`. `familysearch` is not accepted here. |
| `size` | integer | Candidates per place (default 10, max 50). |
| `country_hint` | string | ISO 3166-1 alpha-2 country to assume when the string has none. |
| `start_year`, `end_year` | integer | Temporal filter, as for reconciliation. |
| `relax` | boolean | Walk the relaxation ladder (default `true`). `false` stops after the most specific rung. |
| `parse_only` | boolean | Return the parse and the resolved context but do not search the locality. |
| `namespaces` | array | Restrict to these source namespaces. |

### Parsing

**GEDCOM is the one convention taken from a specification.** A GEDCOM `PLAC` value is a
comma-separated list of jurisdictions, smallest first unless the file header says otherwise with
`PLAC.FORM`. TreeAlive ingests GEDCOM, so its profile follows the same rules. The Ancestry and
MyHeritage profiles are **observed**, not documented: they were checked against public sample exports
from those services (no vendor documentation exists for this), and the response says
`"basis": "observed"`. Every other profile is an **assumption** (`"basis": "assumed"`). If you know a
service's real convention, state it with `order`, `separator` and `form` rather than relying on the
profile.

- **Order.** `small_to_large` (`Town, County, Country`) is the GEDCOM default. Some conventions run the
  other way (`Country, County, Town`). With `order: "auto"` (and for the `generic` profile) the order is
  inferred from where a recognised country sits; if there is no country at either end the response says
  it assumed `small_to_large`.
- **Blank slots.** GEDCOM marks a missing level with an empty slot (`Holy Land, , Ontario, Canada`).
  Blanks keep their position for `PLAC.FORM` but are not searched.
  Real Ancestry exports contain them at the *start* too (`, , Texas, USA`).
- **Street addresses.** Leading house numbers and street names are skipped, because the gazetteer holds
  places, not addresses: `57, Caledon Road, East Ham, Essex, England` is searched as *East Ham* in
  Essex, England, and a note in the response says so. Only leading parts are skipped, and only when a
  place follows, so `St Louis`, `3 Rivers` and a lone `Park Lane` stay as places.
- **`PLAC.FORM` shorter or longer than the string.** The ends are anchored (the first component takes
  the first level, the last takes the last) and the middle components take the levels nearest the broad
  end, so `Provo, Utah, USA` under `City, County, State, Country` reads *locality / state / country*,
  not *county*. A note in the response records that this was done.
- **Cleaning.** Bracketed qualifiers (`(now Ballymena)`) are dropped, and administrative words are
  stripped when resolving a level (`County Antrim`, `Antrim County` and `Co. Antrim` all look up
  `Antrim`).

### The relaxation ladder

Family-tree data is full of the user's own mistakes (`Brussels, Germany`; `Ballymena, County Antrim,
Ireland`, when Antrim is in Northern Ireland). A **hard** country or county filter turns such a mistake
into a wrong answer or none. So the locality is searched down a ladder:

| Rung | Scope applied | Used when |
|---|---|---|
| `container` | the deepest resolved administrative area, **alone** | at least one administrative level resolved |
| `country` | the country only | a country was recognised or hinted |
| `none` | no scope | always the last resort |

The container rung deliberately does **not** also apply the stated country: a container implies its own
country, and the stated one may be the mistake, in which case the two would exclude everything.

The ladder stops at the first rung whose top candidate is a **strong** name match, a `confidence` of at
least **85** (an exact or head-word match). If no rung is strong, the **best-scoring** rung is returned
(ties go to the more specific one), with `status: "low_confidence"` if even that is under **30**, the
name-quality floor documented under [Interpreting `confidence`](#interpreting-confidence). So a loose
look-alike inside the user's stated place never beats an exact match just outside it, and a weak match is
flagged rather than promoted.

How an administrative level is resolved: the component is looked up by name under the stated country
and then anywhere (the country may be wrong), preferring a place that has a **polygon** (`areal: true`).
A GeoNames administrative unit, which is only a point, is accepted as a fallback (`areal: false`); the
gateway can still use it as a scope, and if it cannot, the rung returns nothing and the ladder moves on.
`outside_stated_country: true` marks a container found only outside the country the user wrote.

The response always says what happened. `scope.rung` is the rung that answered, `scope.relaxed` is
`true` if it was not the most specific one available, and every candidate carries `country_matches`:
`false` means the answer is **not** in the country the user wrote, which is exactly the case where a
person should look.

```{note}
**A bare name cannot be placed.** `Newport` alone matches many places and nothing in the string says
which. The endpoint searches it unscoped, returns every plausible candidate, and says in `scope.note`
that there was no context. That is the correct answer, not a failure: do not treat the top candidate
as a decision.
```

### Response

```jsonrelaxed
{
  "service": "gedcom",
  "profile": {"separator": ",", "order": "small_to_large", "basis": "gedcom-spec"},
  "results": [{
    "input": "Ballymena, County Antrim, Ireland",
    "status": "ok",                      // ok | low_confidence | no_match | parsed | empty | error
    "parsed": {
      "order_applied": "small_to_large", "order_source": "profile",   // profile | explicit | auto | form
      "separator": ",", "form_used": null, "notes": [],
      "components": [
        {"raw": "Ballymena", "norm": "Ballymena", "level": null, "blank": false, "country": null},
        {"raw": "County Antrim", "norm": "County Antrim", "level": null, "blank": false, "country": null},
        {"raw": "Ireland", "norm": "Ireland", "level": "country", "blank": false, "country": "IE"}
      ]                                  // narrowest first, whatever the input order
    },
    "context": {
      "country": {"code": "IE", "source": "alias"},                   // alias | index | hint | none
      "containers": [{"place_id": "osm:r1119534", "name": "County Antrim", "component": "County Antrim",
                      "areal": true, "outside_stated_country": true}],   // Antrim is in GB, the user wrote Ireland
      "unresolved": []                   // levels that could not be resolved, never silently dropped
    },
    "scope": {
      "rung": "container", "relaxed": false,
      "attempts": [{"rung": "container", "hits": 3, "top_confidence": 100.0, "accepted": true}],   // accepted = strong match
      "note": null
    },
    "candidates": [ /* the ordinary candidate objects, each with "country_matches": true|false|null */ ]
  }]
}
```

Errors carry a message: an unknown `service` (the message lists the known ones), no `place`, more than
25 places, or `mode: "familysearch"` (`422` from the gateway; `400` for the same faults caught on
whgazetteer.org, which also refuses any field not listed in the request table, so a misspelt
`contry_hint` cannot silently search without a country). One string failing inside a batch gives that string
`status: "error"` and does not affect the others.

### Good practice

- **State what you know.** Pass `form` from the GEDCOM header and `order` when the service's order is
  known. The profile is a default, not knowledge.
- **Pass a `country_hint`** when your whole dataset is from one country and the strings omit it.
- **Check `scope.relaxed` and `country_matches`** and route those rows to review.
- **Cache locally** on the normalised string. Context resolutions are cached for an hour on the server,
  but a repeated string is still cheaper not sent.

## Source Terms and Attribution

WHG aggregates place data from more than two dozen source gazetteers, and **they do not share a
single licence**. GeoNames is CC-BY, Wikidata is CC0, OpenStreetMap is ODbL, Getty TGN is CC0 (since December 2026; it was ODC-By),
several contributed gazetteers are non-commercial, and a few carry one institution's bespoke terms.
There is deliberately **no blanket licence over the aggregate**: each source carries its own, and
WHG's curation licence is asserted *alongside* those terms, never instead of them.

A single API response can therefore span several licences at once. So that you can comply with each
one without a second lookup, **every multi-record response carries an `attribution` object at its
root**.

### Where it appears

| Endpoint | Attribution |
|---|---|
| `/reconcile` | `attribution` at the response root; every candidate also carries a `namespace` |
| `/api/index/`, `/api/db/`, `/api/spatial/` (all **[deprecated](#deprecated-legacy-endpoints)**) | `attribution` at the response root, after the `deprecation` notice |
| `/api/place/…` (single record; **[deprecated](#deprecated-legacy-endpoints)**) | an `attribution` object on the record itself |
| `/entity/{type}:{id}/api` | an `attribution` object in the LPF body (**new, 2026-09-21** — this representation previously carried none) |
| `/api/attribution/` | standalone resolver — query terms for arbitrary namespaces or ids |

### Shape

```jsonrelaxed
{
  "attribution": {
    "sources": {                      // keyed by authority namespace
      "gn": {
        "name": "GeoNames",
        "citation": "GeoNames geographical database. https://www.geonames.org/",
        "record_count": 13378039,
        "rights_holder": "",
        "source_url": "https://www.geonames.org/",
        "license": {
          "spdx_id": "CC-BY-4.0",
          "label": "Creative Commons Attribution 4.0 International",
          "url": "https://creativecommons.org/licenses/by/4.0/",
          "permits_commercial": true,
          "share_alike": false,
          "attribution_required": true,
          "no_derivatives": false,
          "custom": false
        },
        "redistributable": true       // may WHG hand you this source's records?
      }
    },
    "datasets": { /* keyed by dataset label, same shape; present only when the */
                  /* response contains contributor-uploaded WHG data          */ },
    "whg": {                          // WHG's own curation/aggregation licence
      "spdx_id": "CC-BY-4.0",
      "label": "Creative Commons Attribution 4.0 International",
      "url": "https://creativecommons.org/licenses/by/4.0/"
    }
  },
  "features": [ /* … */ ]
}
```

Records served from WHG's own database use the pseudo-namespace `whg`; their rights live on the
contributing **dataset**, so they appear under `datasets` (keyed by dataset label) rather than
`sources`. The `datasets` key is omitted entirely when a response contains no such records.

### `redistributable` — which matches you will be able to fetch

`redistributable` answers a narrower question than the licence does: **may WHG hand you this
source's own records?** For three sources on production today — `kain_par`, `nl` and `chgis` — the
answer is `false`, and
[`/entity/{type}:{id}/api` refuses them with `451`](#when-a-source-does-not-permit-redistribution).

Check it *before* you fetch. The usual shape of a reconciliation workflow is **match, then retrieve
the matches**, so without this flag you would discover the refusal only after committing to a batch
of matches — one request per candidate, all of them failing.

```{note}
The licence does not tell you this. `custom-ukds-eul` describes the rights holder's terms; it does
not say that **WHG specifically** may not re-serve the record. Only `redistributable` does.
```

Two things it is *not*:

- **Not a statement that the source is unsearchable.** These sources remain fully searchable and
  reconcilable, and always will be — reconciliation runs server-side and never hands you the
  source's own content. Do not drop them from your `namespaces` filter, and do not read an absent
  candidate as evidence of anything.
- **Not the same as `downloadable`.** That governs the bulk-download affordance and is frequently
  `false` for reasons of volume alone. It is not reported here and predicts nothing about whether an
  individual record can be dereferenced.

### Mapping a result to its terms

Each reconciliation candidate carries a `namespace` field naming the source it came from:

```jsonrelaxed
{ "id": "place:gn:745044", "name": "Abergavenny", "score": 91.2,
  "match": true, "namespace": "gn", "…": "…" }
```

Look that up in `attribution.sources[namespace]` — or, when `namespace` is `whg`, in
`attribution.datasets`. For the other endpoints, the namespace is the prefix of each record's id
(see [Source Namespaces](#source-namespaces)).

### `namespaces_searched`

Reconciliation responses also report which sources were *searched*, not merely which returned hits:

```jsonrelaxed
{ "q0": { "result": [ /* … */ ], "namespaces_searched": ["gn", "chgis", "whg"] },
  "attribution": { /* … */ } }
```

This matters for compliance. A source can be searched, match nothing on that particular query, and
still be one whose terms govern your workflow — so `attribution.sources` is built from the searched
set, not from the candidates that happen to come back. An empty result set is not evidence that a
source was not consulted.

### The tri-state flags — `null` does not mean `false`

```{warning}
`permits_commercial` and `no_derivatives` are **`true`, `false`, or `null`**. Do not coerce them to
booleans: in most languages `null` is falsy, so a naive test silently converts *"the rights holder
has said nothing"* into *"the rights holder forbids it"*.
```

| Value | Meaning |
|---|---|
| `true` | The licence grants this. |
| `false` | The licence withholds this. |
| `null` | **The rights holder states no position either way.** |

`null` means *unstated by the rights holder*, not *unknown to WHG*. The distinction is actionable:
the first is a question you can put to the rights holder, whereas the second would be a defect in
WHG's metadata and worth reporting to us.

The live example is UN Geospatial boundary data (`un`), which is published with a
boundary-designation disclaimer and **no grant of rights at all**. Reporting
`permits_commercial: false` there would assert a restriction that the UN has not made, exactly as
`true` would assert a permission it has not given.

Test for `null` **before** treating either flag as a boolean:

```python
lic = attribution["sources"]["un"]["license"]

if lic["permits_commercial"] is True:
    ...   # cleared for commercial use
elif lic["permits_commercial"] is False:
    ...   # excluded from commercial use
else:
    ...   # no grant either way — ask the rights holder before relying on it
```

### The flags that carry obligations

- **`share_alike`** is the one most likely to affect your own work. ODbL (OpenStreetMap,
  OpenHistoricalMap) and CC-BY-SA (GB1900, Index Villaris, Trismegistos and others) permit
  commercial use but attach a copyleft obligation: broadly, a *derivative database* you distribute
  must be offered under the same terms. ODbL's copyleft attaches to the database rather than
  necessarily to an application that merely displays the data; CC-BY-SA reaches adaptations of the
  content itself. Roughly 43% of WHG's indexed records are share-alike.
- **`attribution_required`** records a *legal condition*, not a courtesy. A source that would merely
  appreciate credit reports `false`; WHG still attributes it, but you are not obliged to.
- **`custom`** marks bespoke, non-SPDX terms. Read `license.url` and the source's `rights_holder`
  before relying on such data — some forbid redistribution entirely, which is stricter than any
  Creative Commons licence. Where a source's terms forbid **WHG** redistributing its records, the
  Entity API answers [`451`](#when-a-source-does-not-permit-redistribution) rather than serving them.

### The WHG overlay

`attribution.whg` is WHG's own licence over its curation, linkage and aggregation work. It is
asserted **in addition to** each source's terms and never replaces them: it grants you nothing over
the source records themselves, and it does not restrict data whose own licence is more permissive.

```{note}
Licence metadata is verified against each upstream source and corrected at ingest, but WHG is an
aggregator rather than the rights holder for most of this data. For anything consequential, follow
`license.url` and `source_url` to the source's own terms.
```

## Deprecated legacy endpoints

```{warning}
The legacy v3 JSON endpoints below are **deprecated** and will be retired when WHG moves to v4. No
retirement date has been set. Their replacements, the Reconciliation API and the Entity API, **require
an [API token](#api-tokens)** for these uses; the legacy endpoints did not.
```

| Legacy endpoint | Replacement | Notice in the body |
|---|---|---|
| `GET /api/spatial/` | `POST https://whgazetteer.org/reconcile (spatial-only query: lat/lng/radius or bounds)` | object |
| `GET /api/db/` | `POST https://whgazetteer.org/reconcile (name search); GET https://whgazetteer.org/entity/place:<id>/api (one place by id)` | object (HTML usage hint: headers only) |
| `GET /api/index/` | `POST https://whgazetteer.org/reconcile` | object |
| `GET /api/place/<id>/`, `GET /api/place/<id>-<id>-…/` | `GET https://whgazetteer.org/entity/place:<id>/api` | object |
| `GET /api/place/<dataset label>/<src_id>/` | `to be confirmed (by WHG id: GET https://whgazetteer.org/entity/place:<id>/api)` | object |
| `GET /api/geojson/?id=` / `?coll=` | `GET https://whgazetteer.org/entity/dataset:<id>/api (datasets); collections: to be confirmed` | object (paginated `count`/`next`/`previous`/`results`) |

Where the table says *to be confirmed*, no documented API yet does the same job. `/api/place_compare/`
is an internal endpoint and is not covered here.

**How a response tells you.** Every response of these endpoints, errors included, carries two headers:
`Deprecation: @1794873600` (the date of deprecation, 2026-11-17, in the RFC 9745 form) and
`Link: <successor>; rel="successor-version", <docs>; rel="deprecation"`. There is no `Sunset` header
until a date is set. When the body is a JSON object, its **first key** is a `deprecation` notice with
the same keys on every endpoint; the `message`, `replacement` and `docs` differ per endpoint. A body
that is not a JSON object (an HTML hint, for instance) carries the headers only. Every other field is
unchanged. The notice on `/api/spatial/`:

```json
"deprecation": {
  "deprecated": true,
  "message": "This endpoint is deprecated and will be retired when WHG moves to v4. Switch to the Reconciliation API (POST /reconcile) spatial filters (lat/lng/radius or bounds), which require an API token: generate one on your profile page (https://whgazetteer.org/profile/); see https://docs.whgazetteer.org/content/technical/apis.html#api-tokens.",
  "replacement": "POST https://whgazetteer.org/reconcile (spatial-only query: lat/lng/radius or bounds)",
  "docs": "https://docs.whgazetteer.org/content/technical/apis.html#mapping-legacy-spatial-queries",
  "token_docs": "https://docs.whgazetteer.org/content/technical/apis.html#api-tokens",
  "token_required": true,
  "sunset": null
}
```

### Mapping legacy spatial queries

`/api/spatial/` searches only the places held in WHG's own database, that is
contributed datasets. It does not search the gazetteer index this service searches, so moving to
`/reconcile` returns more places, and different ones.

**Mapping the parameters.** Each old query becomes one query object in a `POST /reconcile` body, e.g.
`{"queries": {"q0": {"lat": 53.96, "lng": -1.08, "radius": 10, "relation": "within", "limit": 20}}}`.

| `/api/spatial/` | `/reconcile` query object | Notes |
|---|---|---|
| `type=nearby&lon=…&lat=…&km=…` | `"lng"`, `"lat"`, `"radius"` (km) | The circle is matched on an H3 cell disc that covers it (`containment` `fuzzy`), so places just beyond the radius can match. `/api/spatial/` used an exact circle. |
| `type=bbox&sw=W,S&ne=E,N` | `"bounds": {"type": "Polygon", "coordinates": [[[W,S],[E,S],[E,N],[W,N],[W,S]]]}` | Add `"containment": "exact"` for a precise box. |
| `match=within` / `intersects` | `"relation": "within"` / `"intersects"` | The default differs: `within` on `/api/spatial/`, `intersects` on `/reconcile`. |
| `fc=P,A` | `"fclasses": ["P","A"]` | |
| `dataset=<id>` | `"dataset": <id>` | Only that dataset's places (see [Restricting to one dataset](#restricting-to-one-dataset)). |
| `pagesize=<n>` | `"limit": <n>` | `/reconcile` allows up to 1000 and pages with `offset`. |
| `geometry=point` | each candidate's `repr_point` | There is no `bbox`. |
| `geometry=full` | none | Fetch the geometry per place from `/entity/place:<id>/api` or the gateway's `GET /api/geometry/<place_id>` (see *Exact geometry* above). |
| `collection=<id>` | none | Filter the candidates yourself. |
| `count` (response) | none | Page with `limit`/`offset`. |

**What changes in the response.** `/reconcile` returns reconciliation candidates (`id`, `name`,
`score`, `repr_point`, `ccodes`, `namespace` and so on; see [Result Format](#result-format)), not a
GeoJSON FeatureCollection of Linked Places Format Features. Candidates carry no `names`, `links` or
`whens` arrays.

**Until retirement**, `/api/spatial/` keeps working with these defaults, which date from the same
change. Each place comes back as one representative point (a point that lies on the place's geometry)
plus a GeoJSON `bbox`. `geometry=full` returns every stored geometry as before, at most 20 places per
page, and `geometry=none` returns none. By default (`match=within`) a place matches only if all of its
geometry lies inside the circle or box, so a large polygon that merely contains the centre is no longer
returned. `match=intersects` restores the earlier `nearby` behaviour. The limits are: `km` at most
500, a box at most 30 degrees each way, and `pagesize` at most 200.

**`count` on `/api/db/`.** Since 2026-11-18, `/api/db/` counts matches only up to 1,000. Below that
number, `count` is exact and the new `count_capped` field is `false`. When there are more than 1,000,
`count` is `1000` and `count_capped` is `true`: read it as "at least 1,000". All other fields are
unchanged. The endpoint has no offset, so `count` has never been usable for paging. Before this change,
an exact count of a common name such as `?name=York` took more than a second on every request.

**`count` on `/api/spatial/`.** Since 2026-11-18, `/api/spatial/` counts the same way: exact up to
1,000 with `count_capped` `false`, and `1000` with `count_capped` `true` beyond that. All other fields
are unchanged. This endpoint has no offset either. The exact count repeated the whole spatial search.
With `match=intersects` on a `nearby` circle, that search compares the distance to every stored
geometry, because no index can serve it. In a test on 2 million synthetic point geometries, the count
added about 0.9 seconds to a request that took about 3 seconds.

### At the v4 switch

One server setting, `LEGACY_API_MODE`, decides what the legacy endpoints do. It has three values, and
it can be set for one endpoint at a time.

| `LEGACY_API_MODE` | What a caller of an old URL gets |
|---|---|
| `deprecated` (until the switch) | The legacy endpoint, as described above, with the deprecation headers and notice. |
| `compat` | The **successor API** answers the old URL, through a translation of the old parameters. An API token is required: add `?token=<your token>` to the same old URL, or send `Authorization: Bearer <token>`. |
| `gone` | **HTTP 410 Gone**, with a JSON body naming the replacement and, where the old request translates, the exact request to send instead. |

**In `compat` mode.** The old URL, the old parameters and, for searches, the old envelope (a GeoJSON
`FeatureCollection`) keep working, but the data comes from the successor. It is not the legacy
endpoint's data, and parts of it differ:

| Old request | Served by | What comes back |
|---|---|---|
| `/api/spatial/?type=…` | `POST /reconcile` spatial-only query, as mapped [above](#mapping-legacy-spatial-queries) | A `FeatureCollection`. Each candidate becomes a Feature with a `Point` geometry at its `repr_point` and `title`, `place_id`, `namespace`, `ccodes`, `score`, `match` (and `confidence` when measured) in `properties`. `count` is `null`. |
| `/api/db/?name=…`, `?name_contains=…` | `POST /reconcile` name query: `fc` → `fclasses`, `ccode` → `countries`, `year` → `start` and `end`, `pagesize` → `limit` | As above. `name_contains` was a substring match on the title and is now a name match. `context` is dropped. |
| `/api/index/?name=…` | `POST /reconcile` name query: `fclass` → `fclasses`, `ccode` → `countries`, `year` → `start` and `end`, `pagesize` → `limit` (at most 1000) | As above. `area` is dropped. |
| `/api/db/?id=…`, `/api/index/?pid=…`, `/api/place/<id>-<id>-…/` | Entity API place record | A `FeatureCollection` of Linked Places Features, as `GET /entity/place:<id>/api` returns them. |
| `/api/place/<id>/` | Entity API place record | One Linked Places Feature: the Entity API shape, not the old place serialization. |
| `/api/place/<dataset label>/<src_id>/` | The place is looked up by its label and `src_id`, then served as `/api/place/<id>/` | One Feature, or a `FeatureCollection` when the `src_id` names several places in that dataset. |
| `/api/geojson/?id=<dataset id>` | `307` redirect to `/entity/dataset:<id>/api` (your `token` is carried over) | The whole dataset as one Linked Places file, not a paginated list of geometries. |
| `/api/index/?whgid=…`, `/api/geojson/?coll=…` | Nothing: these have no successor | `410`, as in `gone` mode. |

A `dataset` filter (`/api/spatial/`, `/api/db/`, `/api/index/`) is passed to `/reconcile` as
`dataset`, which keeps only that dataset's places. `/api/db/` and `/api/index/` take a dataset label,
which is translated to its id; a label that does not exist, or that names a dataset you cannot see, is
refused with `400` and the same message either way. Every `compat` response keeps the `Deprecation` and `Link`
headers and the `deprecation` member, and adds a `compat` member: `successor_request` (the request you
would send instead), `dropped` (old parameters with no equivalent, and why), `notes`, and for searches
`no_equivalent`. Without a token the answer is `401`, with that same `successor_request`. A search counts
as one query against the [query rate limit](#batching-quotas-and-retries), and every request counts
against the daily allowance of the token's account.

**In `gone` mode**, or for a request that has no successor:

```json
{
  "error": "gone",
  "retired": true,
  "endpoint": "/api/spatial/",
  "message": "This endpoint was retired when WHG moved to v4. Switch to the Reconciliation API (POST /reconcile) spatial filters (lat/lng/radius or bounds), which require an API token: generate one on your profile page (https://whgazetteer.org/profile/); see https://docs.whgazetteer.org/content/technical/apis.html#api-tokens.",
  "replacement": "POST https://whgazetteer.org/reconcile (spatial-only query: lat/lng/radius or bounds)",
  "docs": "https://docs.whgazetteer.org/content/technical/apis.html#mapping-legacy-spatial-queries",
  "token_docs": "https://docs.whgazetteer.org/content/technical/apis.html#api-tokens",
  "token_required": true,
  "profile": "https://whgazetteer.org/profile/",
  "successor_request": {
    "method": "POST",
    "url": "https://whgazetteer.org/reconcile",
    "headers": {"Authorization": "Bearer <token>", "Content-Type": "application/json"},
    "body": {"queries": {"q0": {"lat": 51.0, "lng": -1.0, "radius": 5.0, "relation": "within", "containment": "fuzzy", "limit": 20}}}
  }
}
```

A `410` body has no `deprecation` member, because the body is itself the notice. The `Deprecation` and
`Link` headers stay. When the old request was malformed, `successor_request` is `null` and
`translation_error` says why. When the request has no successor, `no_successor` says so.

#### Cutover runbook (WHG staff)

The settings are read on every request. A change needs the web process to see the new value, and no
migration or bundle rebuild.

| Setting | Values | Default |
|---|---|---|
| `LEGACY_API_MODE` | `deprecated`, `compat`, `gone` | `deprecated` |
| `LEGACY_API_MODE_OVERRIDES` | e.g. `{"geojson": "gone"}`. Keys: `spatial`, `db`, `index`, `place`, `place_src`, `geojson` | `{}` |
| `LEGACY_API_INAPP_PASSTHROUGH` | `True` / `False` (environment: `0` turns it off) | `True` |
| `LEGACY_API_COMPAT_ANONYMOUS` | `True` admits callers without a token in `compat` | `False` |
| `LEGACY_API_COMPAT_ANON_RATE` | requests per minute per IP for those callers | `30` |

`LEGACY_API_MODE` and `LEGACY_API_INAPP_PASSTHROUGH` can be set as environment variables or in
`local_settings.py`. The other three are `local_settings.py` only. A value that is not a mode is
treated as `deprecated`, logged as an error, and fails the `api.E101` to `api.E103` system checks
(`manage.py check`).

1. **Before the switch.** Count the external callers that remain. Every call logs one line, `legacy api
   call endpoint=… origin=in-app|external … mode=… served=…`, to the `api.deprecation` logger.
2. **At the switch.** Set `LEGACY_API_MODE=compat` in the production environment. The production
   `.env` is regenerated from the server's environment template on every deploy, so set it there,
   not in `.env`. Then recreate the web container (a redeploy with the current image tag), because a
   plain restart does not re-read environment variables. Check that the variable is set inside the
   container. Then check one URL with a token and one without: `/api/spatial/?type=bbox&sw=-2,50&ne=0,52&token=…`
   gives a `200` with a `compat` member, and the same URL without the token gives a `401`. Celery
   workers do not need to be restarted.
3. **WHG's own pages (passthrough).** WHG's own pages no longer call the legacy endpoints (moved
   in November 2026: the place portal's nearby places now use `/reconcile`, the place side panel uses
   `/places/<ids>/panel/`, the place page links to the Entity API, and the download progress bars use
   `/task_progress/`). `LEGACY_API_INAPP_PASSTHROUGH` is deliberately **left on** until the cutover, so
   that any WHG page still calling a legacy endpoint keeps working in `compat` and `gone`. As the first
   step at the switch, check that the log shows no `origin=in-app` calls over a few days, then set it
   to `False`.
4. **Identifier URLs in legacy responses.** The legacy API responses emit `https://whgazetteer.org/api/place/<id>`
   as `uri` / `geometry_url` (`api/serializers.py`), and WHG-hosted datasets store the default `uri_base`
   `https://whgazetteer.org/api/db/?id=` as a marker (`datasets/views.py`). Neither is called by WHG's own
   pages and neither is changed by the switch. Before `gone`, check whether any consumer treats those `uri`
   values as stable identifiers (the access log for `/api/place/` shows who still resolves them); if so,
   keep a redirect for them.
5. **Retirement.** Set `LEGACY_API_MODE=gone` the same way, or retire one endpoint at a time with
   `LEGACY_API_MODE_OVERRIDES`.
6. **Rollback** at any stage: set `LEGACY_API_MODE=deprecated` (or remove it) and recreate the
   container the same way.

## API Tokens

Registered users can generate an API token from their Profile page.
Alongside the token, the Profile page also provides a preconfigured [OpenRefine](https://openrefine.org/) reconciliation
service URL, which can be copied and pasted into OpenRefine's reconciliation dialog,
under "Add Standard Service".

![img_22.png](../images/img_22.png)

### Using an API Token

The simplest way to use an API token is to include it as a query parameter in the request URL. For example:

```bash
https://whgazetteer.org/reconcile?token=<token>
```

Otherwise, it may be included in the `Authorization` header, using the `Bearer` schema.

Requests **must** also include a `User-Agent` header, or our bot-filters will reject them. Make it
one that identifies *your* client — a name, a version, and a way to reach you:

```{important}
Do not send a literal placeholder such as `bot`, `notbot`, `client` or `test`. Earlier versions of
this page used `notbot` in the example below, and clients understandably copied it verbatim. A
generic value tells us nothing, and when a bulk job starts misbehaving it leaves us no way to warn
you before we throttle it. A good header looks like:

    User-Agent: my-project-enrichment/1.2 (+https://example.org; ops@example.org)
```

For example:

```bash
curl -X POST https://whgazetteer.org/reconcile \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "User-Agent: my-project-enrichment/1.2 (+https://example.org; ops@example.org)" \
  -d '{
    "queries": {
      "q1": {
        "query": "London",
        "mode": "fuzzy",
        "fclasses": ["A","P"],
        "start": 1200,
        "end": 2050,
        "undated": true,
        "countries": ["GB","US"],
        "namespaces": "whg",
        "bounds": {
          "type": "Polygon",
          "coordinates": [[
            [-1.0,51.0],
            [-1.0,52.0],
            [0.5,52.0],
            [0.5,51.0],
            [-1.0,51.0]
          ]]
        },
        "limit": 5
      },
      "q2": {
        "query": "Rio Mantaro",
        "countries": ["PE"],
        "fclasses": ["H"],
        "limit": 3
      }
    }
  }'
```

```{note}
Send as many queries in one request as you have names, up to the manifest's
`batch_size` of 50 — the quota is charged per request, not per query. See
[Batching, Quotas and Retries](#batching-quotas-and-retries).
```

### Suggest Endpoint Example

```bash
curl "https://whgazetteer.org/suggest/entity?prefix=Edin&limit=5&countries=GB&fclasses=P&namespaces=whg&token=<token>"
```

With **no `prefix`** the endpoint answers `{"result": []}`, except when a circle is given (`lat`, `lng` and
`radius` in km). That asks for "the places in this circle", exactly as a circle-only
[`/reconcile` query](#circle-only-queries) does: places only (periods have no location), contained in the
circle by default, radius at most 500 km (a larger one is refused with an error, not an empty list), results
unranked with `score` 0, `limit` and `cursor` page the list.

```bash
curl "https://whgazetteer.org/suggest/entity?lat=51.481&lng=-3.18&radius=3&namespaces=wd&limit=20&token=<token>"
```

### Entity API Example

```bash
# Fetch a GeoNames place as LPF
curl "https://whgazetteer.org/entity/place:gn:745044/api?token=<token>"

# Fetch a WHG place as LPF
curl "https://whgazetteer.org/entity/place:169687/api?token=<token>"

# Preview HTML snippet for a place
curl "https://whgazetteer.org/entity/place:gn:745044/preview?token=<token>"
```

## Workbench Projects API

The Workbench keeps an in-progress project — a Map your Data reconciliation, a Place Collection, or
a project from an external tool — as a versioned JSON snapshot owned by a team, with share links and
an optimistic-lock push. WHG's own pages use it with a session cookie. A browser client on another
origin, such as [PLATO Tools](https://pelagios.org/plato-tools/), may use the same endpoints with
the user's WHG API token.

All paths below are under `https://whgazetteer.org/reconciliation/`. Every response is JSON; a
refusal is `{"error": "<message>", "code": "<code>"}` with the status codes listed under
[Errors](#errors). Nothing here redirects.

### Authentication

Send the token in the `Authorization` header and nowhere else:

```
Authorization: Bearer <token>
```

The `?token=` query parameter accepted by the Entity and Reconciliation APIs is **not** accepted
here: a token in a URL ends up in browser history, referrers and server logs.

The token decides the user. A session cookie on the same request is ignored, and a wrong token is
refused (`401`) even if a valid cookie is present — the token path never falls back to the cookie.
A request without either gets `401` with a `WWW-Authenticate: Bearer realm="workbench"` challenge.

The Workbench is a beta feature: the token's account must be enrolled (`403`, code
`beta_required`, otherwise).

Token-authenticated Workbench calls are **not charged** to the account's daily API allowance (the
one that meters `/reconcile`, `/suggest` and `/entity`): saves are frequent, and would otherwise
lock the user out of reconciliation. They have their own limits, below.

### Cross-origin use (CORS)

Browser requests are allowed from an allow-list of exact origins — at present only
`https://pelagios.org`. The development server, `dev.whgazetteer.org`, also allows
`http://localhost:5173` and `http://localhost:4173` for testing a client locally; the live site does
not. For those origins, every endpoint in this section answers its own preflight
(`OPTIONS`) with the methods it accepts, including `PUT` and `DELETE`, and the request headers
`Authorization`, `Content-Type` and `Content-Encoding`; the preflight may be cached for a day. Error responses carry the
same headers, so a `401`, `409`, `413` or `429` is readable by the page, and `Retry-After` is exposed.

Credentials are never allowed across origins: the responses carry no
`Access-Control-Allow-Credentials`, and a cookie-authenticated request that arrives with another
origin's `Origin` header is refused (`401`). A token request whose `Origin` is outside the allow-list
is refused too (`403`, code `origin_not_allowed`). Send requests with `credentials: "omit"`.

### Limits

| Limit | Value | On breach |
|---|---|---|
| Request body on `POST` and `PUT` (the whole JSON body, not only the snapshot; for a gzip body, both as sent and once decompressed) | 2 MiB (2,097,152 bytes) | `413`, code `body_too_large`, with `limit` and `size` in bytes |
| Token requests per minute, per account, all Workbench endpoints together | 120 (fixed one-minute window, so a burst of up to 240 across a window boundary) | `429`, code `rate_limited`, with `retry_after` in the body and a `Retry-After` header |
| Snapshot history kept per project | the newest 25 versions | older versions are pruned |
| Daily API allowance | not charged | — |

Measure a snapshot before sending it. A project with a few work files is a few hundred kilobytes;
a large review can exceed the cap, in which case send the record without its bulkier work files.

A `POST` or `PUT` body may be sent gzip-compressed with `Content-Encoding: gzip`. No other encoding is
accepted (`415`, code `unsupported_encoding`), and a body that is not valid gzip is a `400`, code
`bad_encoding`. Compression stretches the cap only as far as the decompressed body stays within it.

### Projects

**`GET projects/`** — the caller's projects across all their teams. Projects of an opaque
`doc_type` (see below) are left out unless asked for: `GET projects/?doc_type=plato`.

```json
{"projects": [{"id": "<uuid>", "title": "…", "team": 12, "team_title": "My workbench",
               "role": "owner", "version": 7, "status": "draft", "doc_type": "plato",
               "updated": "2026-10-09T12:00:00+00:00", "shared": false,
               "is_personal_team": true, "published_collection": null}]}
```

**`POST projects/`** — create. Body `{"snapshot": {…}, "doc_type": "plato", "title": "…",
"team": <id>}`; `team` may be omitted for the user's personal team, and must otherwise be a team
they can edit. Returns `201 {"id", "version": 1, "team", "doc_type", "role"}`.

**`GET projects/<uuid>/`** — the project with its current `snapshot` and `version`.
Members of the project's team only (`403` otherwise, whatever the role).

**`PUT projects/<uuid>/`** — push. Body `{"snapshot": {…}, "base_version": <int>, "title": "…"}`;
`title` is optional. Editors and owners only; a viewer gets `403`.

- `base_version` equal to the server's version: accepted, `200 {"status": "ok", "version": <new>,
  "snapshot": null}`.
- Stale, for an **opaque** `doc_type`: nothing is stored. `409 {"status": "conflict", "reason":
  "opaque", "version": <current>, "snapshot": <current>}`. Merge on your side and push again with
  the returned `version` as `base_version`.
- Stale, for Map your Data's own `doc_type` (`reconciliation`): the server merges three ways and
  returns `200 {"status": "merged", …}`, or `409 {"status": "conflict", "conflicts": […],
  "merged": {…}}`, or `409 {"status": "stale"}` when the ancestor has been pruned.

**`DELETE projects/<uuid>/`** — owner only. `200 {"ok": true}`.

**`GET projects/<uuid>/versions/`** — the kept versions, newest first, without their snapshots. Any
member of the project's team, viewers included.

```json
{"id": "<uuid>", "current_version": 7, "kept": 25,
 "versions": [{"version": 7, "created": "2026-10-14T09:30:00+00:00",
               "saved_by": {"user_id": 41, "username": "…", "name": "…"}}, …]}
```

`saved_by` is `null` for a version whose saver's account no longer exists.

**`GET projects/<uuid>/versions/<n>/`** — one kept version, read-only: the fields above plus `id`,
`doc_type`, `current_version` and `snapshot`. A version that has been pruned, or never existed, is a
`404`. To restore one, `PUT` its snapshot with the current version as `base_version`: the restore
becomes a new version, and nothing is overwritten.

### Sharing

**`POST projects/<uuid>/share/`** — mint (or return) the project's read-only link token. Editors
and owners. `200 {"ok": true, "shared": true, "token": "<uuid>", "url": "…", "doc_type": "…"}`.
The `url` opens the snapshot in WHG's Map your Data page, which only suits that `doc_type`: for an
opaque type such as `plato` it is `null`, and the client builds its own link from `token`.

**`DELETE projects/<uuid>/share/`** — revoke it.

**`GET shared/<token>/`** — the shared snapshot: `{"title", "snapshot", "version", "doc_type",
"read_only": true}`. No authentication; the unguessable token is the capability, so treat it as a
secret. Readable cross-origin from the allow-listed origins. Check `doc_type` before opening the
snapshot: Map your Data refuses a link to any type but its own, and a client with its own viewer
should do the same.

### Teams

**`GET teams/`** lists the caller's non-personal teams; **`POST teams/`** with `{"title",
"description"}` creates one with the caller as owner. **`GET teams/<id>/members/`** lists members;
**`POST teams/<id>/members/`** with `{"identifier": "<username or email>", "role": "editor",
"project_id": "<uuid>"}` adds one (owner only; `project_id` is optional and only deep-links Map your
Data projects into the invitation email); **`DELETE teams/<id>/members/<user_id>/`** removes one.
Roles are `owner`, `editor` and `viewer`.

### The `plato` doc_type

`doc_type: "plato"` is **opaque**: the server stores the snapshot without reading it. It checks only
that the snapshot is a JSON object; it derives no title from it (send `title`), it never merges it (a
stale push is the `409` above, with the current snapshot). The client owns the document's shape and
the merge.

It returns the same JSON *value*, not the same bytes. The snapshot is stored as Postgres `jsonb`:
object keys come back in the database's order rather than yours, a duplicated key keeps only its last
value, whitespace is not kept, and numbers come back as JSON numbers (`1e2` as `100`, and a
non-integer at double precision). Strings, `null`, `true`/`false`, arrays and nesting are kept exactly.
A string or key containing U+0000 (`\u0000`) cannot be stored and is refused (`400`, code
`nul_character`). A client that needs its exact bytes back should store them encoded, for example as
a base64 string inside the snapshot.

**Live editing is off** for this type: `POST projects/<uuid>/collab-token/` answers `403`, code
`live_editing_disabled`, and the real-time service refuses the document even if presented with a
token. Whether to enable it later is a WHG decision. The service verifies the token's issuer and
audience, checks the connecting origin, re-checks membership, role and account status on connect and
again periodically while connected, caps live connections per user, and its store keeps the types of
the values it holds; but its document mapping is Map your Data's, and an opaque document would need
one of its own.

### Errors

| Status | `code` | Meaning |
|---|---|---|
| `400` | — | malformed body: `snapshot` not an object, `base_version` not an integer, unknown `doc_type` |
| `400` | `bad_encoding` | `Content-Encoding: gzip` with a body that is not valid gzip |
| `400` | `nul_character` | a JSON string or key contains U+0000 |
| `401` | `unauthenticated` | no token, a wrong token, an inactive account, or a cookie from another origin |
| `403` | `beta_required` | the account is not enrolled in the Workbench beta; to ask to join, use *Get in touch* on [whgazetteer.org/development/](https://whgazetteer.org/development/) |
| `403` | `origin_not_allowed` | the request's `Origin` is not on the allow-list |
| `403` | `csrf_failed` | cookie path only: no or wrong CSRF token |
| `403` | `live_editing_disabled` | `collab-token/` for a `doc_type` without live editing |
| `403` | — | not a member, or the role does not permit the action |
| `404` | `not_found` | no such project or team, or it was deleted |
| `405` | `method_not_allowed` | with an `Allow` header |
| `409` | — | a stale push: see `PUT` |
| `413` | `body_too_large` | with `limit` and `size` |
| `415` | `unsupported_encoding` | a `Content-Encoding` other than `gzip` |
| `429` | `rate_limited` | with `retry_after` and a `Retry-After` header |

A `4xx` is terminal: fix the request rather than retrying it, except `409` (merge and push again)
and `429` (wait `Retry-After`).

### Example

```bash
# Create
curl -X POST https://whgazetteer.org/reconciliation/projects/ \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -H "User-Agent: plato-tools/0.9 (+https://pelagios.org/plato-tools/)" \
  -d '{"doc_type": "plato", "title": "Map your data: parishes", "snapshot": {"record": {…}}}'
# → 201 {"id": "7f…", "version": 1, "team": 12, "doc_type": "plato", "role": "owner"}

# Push
curl -X PUT https://whgazetteer.org/reconciliation/projects/7f…/ \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{"base_version": 1, "snapshot": {"record": {…}}}'
# → 200 {"status": "ok", "version": 2, "snapshot": null}
# → 409 {"status": "conflict", "reason": "opaque", "version": 3, "snapshot": {…}}  if stale
```
