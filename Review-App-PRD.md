> This is the working PRD for neurostore.org/review (PR neurostuff/neurostore#1840). The design as built is in the repo's [docs/review/DESIGN.md](https://github.com/neurostuff/neurostore/blob/feat/review-app/docs/review/DESIGN.md), with decisions in [docs/adr/](https://github.com/neurostuff/neurostore/blob/feat/review-app/docs/adr/README.md). This page keeps the full history: decisions D1–D104, the implementation log and experiments.

# Neurostore Review — PRD & Design

As of 2026-10-17 · James Kent

## Summary

neurostore.org/review is a separate reviewer app on production where people holding the `admin-reviewer` role correct what the extraction pipeline read from each paper, with the paper's full text beside them and every claim's evidence highlighted in it.

Today a paper's extraction (its parsed paper, its coordinate parse and its extraction record) goes from the pipeline straight into neurostore's truth layer, unchecked. The label-studio prototype in ns-validate showed the review is worth doing but cost too much per paper: records had to be converted in and out, and nested entities and relationships fit its span-labeling model badly.

**Goals**

- A reviewer can accept, reject or edit every part of a paper's extraction that the schema lets carry evidence: slot values, entities, relationships between entities, coordinates and their grouping into analyses.
- Evidence highlights in the full text can be added, removed and moved per slot, entity or relationship, and stay smooth on a 100k-character paper.
- Every edit belongs to the reviewer who made it, with an optional note on why, and can be compared with the original extraction, other reviewers and other automated extractions.
- Four ways in: a guided walk through one paper, a targeted jump-and-search, an audit of one entity type across papers, and a compare view.
- Import and export in study_schema's own formats, so reviewed papers become training data without conversion.

**Non-goals for the first release**

- Changing what the public neurostore or neurosynth-compose apps show; reviewed edits stay inside /review until a separate promotion step exists.
- Editing the paper's text itself, or re-running extraction from inside the app.
- Reviewer management beyond the role and self-assignment (no assignment queues, quotas or payments).

## Users, roles and access

Only a neurostore user with the `admin-reviewer` role can open /review or call its API; everyone else gets the sign-in page or a 403, and nothing reviewers write is visible outside it.

| Who | Can | Cannot |
| --- | --- | --- |
| Reviewer (`admin-reviewer`) | Open any paper loaded for review, write their own review of it, assign themselves a paper, see who else has edited it, see other reviewers' reviews and notes, export | Change another reviewer's review, change the public truth layer |
| Lead reviewer (`admin-reviewer` + `admin`) | Everything a reviewer can, plus load papers and runs for review, assign papers to reviewers, mark a review as the reference one, promote it | — |
| Anyone else | Nothing in /review | See that a review exists |

- **Per-user edits.** Each reviewer's work on a paper is one review, owned by them, saved as they go. Two reviewers never overwrite each other; they are compared instead.
- **Same sign-in as neurostore.** /review signs in through neurostore's Auth0 tenant, so a reviewer's account is their neurostore user, and the role is granted in neurostore's `roles` table like `admin`.
- **Production only for real work.** /review runs on neurostore.org against production data; staging runs the same app for testing, with its own reviews.

## Assumptions

The design rests on these; each one that turns out wrong changes the section named beside it.

| Id | Assumption | Basis | If wrong, revisit |
| --- | --- | --- | --- |
| A1 | A paper under review is three study_schema documents of one schema version: the parsed paper (paper-parse 0.6.0), the coordinate parse, and the extraction record (extraction 0.5.0) | The contract neurostore's ingester and pondie already share, pinned to study_schema `2cc7bec` | Backend design |
| A2 | Reviewers edit the extraction schema's shapes, not the storage schema's | Records arrive and leave as extraction records; the ingester maps them to storage | Backend design, export |
| A3 | Every evidence offset indexes the parsed paper's text, whose sha256 the record carries | All 100 Astra records matched their text's hash | Highlighting |
| A4 | neurostore does not keep that text today; it goes in a new shared fulltexts table, intended to replace BaseStudy.pubget_fulltext and ace_fulltext (the columns are still there and still read; see the migration note under Full text) | The ingester keeps only `text_sha256`; `BaseStudy.pubget_fulltext` is a different rendering with different offsets | Backend design (full text) |
| A5 | A coordinate edit is a revision of the coordinate parse, expressed with the schema's existing verdicts (accept, relabel, split, merge, omit, add), derived from the reviewer's analyses (D54–D56) | `CoordinateParse.revision_of` and `verdicts` exist and the ingester already applies them | Coordinate editing |
| A6 | A paper has 150–300 slot values, 35–50 entities, 4–40 analyses, 160–2,000 evidence spans and 25–100k characters of text | ns-validate's 3 papers; the Astra 100 (422 analyses, up to 40 in one paper) | Performance targets |
| A7 | Reviewers are a small trusted team, tens of people at most, each mostly on their own papers | The role is admin-granted | Concurrency, compare |
| A8 | Review data stays out of the public API until promoted; promotion writes ordinary user-origin claims into the truth layer. Entities and relationships are promoted the same way as slots. Each one records whether a person edited it, and separately whether a person verified it, even when nothing changed. | `FieldClaim` and `FieldClaimEvidence` already have `origin='user'` and `origin_user_id` | Promotion |
| A9 | The neurostore.org root path is free; nginx sends `/` to neurostuff.github.io and nothing serves `/review` | `store/nginx/nginx.conf` | Deployment |
| A10 | The app is a new React + MUI front end reusing compose's theme, not a page inside the compose app | Your brief: separate from the main front end, compose branding | Workgraph |

## Functional requirements

Each requirement has an id the design and the workgraph refer to; P0 ships in the first release, P1 follows.

| Id | Requirement | Priority |
| --- | --- | --- |
| **Text and evidence** | | |
| R1 | Show the paper's full text, with its sections and tables, exactly as the extraction addressed it (the parsed paper's text, same offsets) | P0 |
| R2 | Highlight in the text every span cited as evidence by the selected slot, entity or relationship; show all evidence for the paper at once on demand. Selecting a slot, entity or relationship scrolls the text to its first piece of evidence. The reviewer can step to the next and previous pieces from there. | P0 |
| R3 | Add, remove and move evidence spans for anything the schema lets carry evidence, by selecting text or table cells | P0 |
| R4 | Mark a slot as not reported, with the schema's reason, and an evidence status of absent or not applicable | P0 |
| **Entities, slots, relationships** | | |
| R5 | Accept, reject or edit each extracted slot value; edited values are validated against the schema (types, enums, ranges) as typed | P0 |
| R6 | Create, update and delete entities of every class in the record (groups, tasks, acquisitions, analyses and the rest) | P0 |
| R7 | Create, update and delete relationships between entities (the record's reference slots), with dangling references shown, never silently dropped | P0 |
| R8 | Edit coordinates (x, y, z, space, statistic values, cluster size) and their grouping into analyses: move points between analyses, split, merge, add, remove | P0 |
| R9 | Attach a note to any decision: why it was rejected, what was changed, the reviewer's reasoning | P0 |
| **Modes** | | |
| R10 | Guided mode: step through one paper analysis by analysis, then the entities each analysis needs, then their slots, then the relationships, with accept or reject at each step | P0 |
| R11 | Targeted mode: jump to any entity, slot or text passage by click, search or keyboard, outside the guided order | P0 |
| R12 | Audit mode: review one entity class (groups, tasks, …) across many papers in one queue | P1 |
| R13 | Progress: per paper and per reviewer, what is reviewed, what is left, what was changed | P0 |
| R21 | Assignment: a reviewer assigns themselves a paper (and can release it), and a lead reviewer can assign or reassign a paper to any reviewer; the paper list shows who is assigned to each paper and lets reviewers filter to their own | P0 |
| R22 | Edit history by person: for each paper, show every reviewer who has edited it, when they last did, and how much they changed, in the paper list and inside the paper | P0 |
| R23 | Provenance and verification: every slot, entity and relationship shows whether it is unchecked, verified unchanged, edited by a person, added by a person or removed, and by whom. Accepting without a change marks it verified, so what was checked and left alone can be told apart from what nobody has looked at | P0 |
| R24 | Non-coordinate analyses: analyses without coordinates are kept, marked non-coordinate and hidden by default. Hiding also covers every entity, relationship and slot reachable only through them. A toggle shows them. When shown they come last in guided order, and progress counts them separately | P0 |
| **Compare** | | |
| R14 | Diff a review against the extraction it started from | P0 |
| R15 | Diff two reviewers' reviews of one paper, and adopt the other side's value for a slot | P1 |
| R16 | Diff a review against another automated extraction of the same paper (another model, another pondie run) | P1 |
| **Import and export** | | |
| R17 | Load papers for review from study_schema files (parsed paper, coordinate parse, extraction record) or from a pipeline run already in neurostore | P0 |
| R18 | Export a review as study_schema files: the parsed paper, a revised coordinate parse, and the edited extraction record, singly or in bulk | P0 |
| **Working speed** | | |
| R19 | Every common action has a keyboard shortcut; a whole guided pass can be done without the mouse except for selecting text | P0 |
| R20 | Work is saved continuously; closing the tab loses nothing; undo and redo within a session | P0 |

## Non-functional requirements

| Id | Requirement | Target |
| --- | --- | --- |
| N1 | A paper opens ready to review | under 2 s for a 100k-character paper with 2,000 evidence spans |
| N2 | Selecting an entity or slot highlights its evidence and scrolls to the first span | under 100 ms, no layout shift in the text |
| N3 | Typing in the text pane stays smooth with every highlight shown | 60 fps scrolling; highlights never re-render the whole text |
| N4 | A save reaches the server | within 2 s of the edit, retried offline, never blocking the reviewer |
| N5 | Every write is attributable | who, when, from which value to which, with the note, kept forever |
| N6 | Keyboard-first and accessible | all actions reachable by keyboard; WCAG 2.1 AA contrast; highlights distinguishable without colour alone |
| N7 | Looks like neurosynth-compose | the compose theme, fonts and components, so a reviewer who knows compose knows the controls |
| N8 | Lossless round trip | importing study_schema files and exporting them unchanged gives equal JSON (same keys, values, order of lists; key order and whitespace may differ, D37). Not true today: on ingestion neurostore keeps only analyses with coordinates and drops the rest. To make the round trip lossless, every analysis is kept and those without coordinates are marked non-coordinate (R24). |
| N9 | Isolated from public data | no review write touches the tables the public API reads until an explicit promotion |
| N10 | Paper list | a 20-paper page answers in under 500 ms; the list never loads a source's record or parse |

## What exists today

The pieces /review edits already exist as files and as neurostore tables, but nothing reads them for people: no endpoint serves claims or evidence, no table records a reviewer's verdict, and the text the evidence points into is not stored.

**The extraction record (study_schema `neuroimaging-study-extraction`).** One `Study` holds lists of entities; the 22fv2dADxHqR record has 1,012 slot values, 743 extracted and 269 not reported.

| Entity | Slots | References it holds (the relationships) |
| --- | --- | --- |
| Analysis | 23 | regions, defines_regions, measure, acquisitions, tasks, assessments, tables, model_estimation, inference_settings, mirror_of; groups (via AnalysisGroup); effect cells → model terms; details → regions, conditions, assessments |
| Group | 40 | arm, diagnostic_instrument |
| Task (with Conditions) | 16 | acquisitions |
| Acquisition | 6–14 by modality | device |
| ModelEstimation (with ModelTerms, FactorLevels) | 12 | preprocessing, inputs_from; terms → assessment, region, interaction_with; levels → conditions, groups, timepoints, arms, regions |
| InferenceSettings | 16 | correction_regions |
| CoordinateSet | 7 | analysis, regions |
| StudyDesign (with Arms, Timepoints) | 6 | — |
| Assessment, Region, Device, Measure, Table, Preprocessing, ExternalDataset | 2–8 | none |

**Evidence.** Every source-derived slot is a wrapper: `extraction_status` (extracted or not_reported), `value`, `value_source` (reported or generated), `unreported_reason`, and `evidence` {status present, not_found or not_applicable; `sets` of `spans`}. Sets are alternatives, each sufficient alone; spans within a set support the value together. A span's `text` equals the paper text at `[start_char, end_char)`.

- Only slot values carry evidence. Entities, `local_id`s and references carry none: the schema says a local id “is not a source-derived value and carries no evidence”.
- A list slot is one wrapper with one evidence record for the whole list.
- Records are immutable by rule: a correction is a new extraction version or a separate correction record, and no correction-record schema exists.

**The parsed paper and coordinate parse.** The parsed paper holds the text's hash, sections, tables row by row with each row's span, and the bibliography. The coordinate parse groups points into analyses keyed by content (`analysis#` + 16 hex of name, space and points), each with a role and its cells or text spans. A revision is a whole new parse naming the one it revises, with a verdict per original analysis: accept, relabel, split, merge, omit, add.

**neurostore's truth layer.** The ingester stores each paper's parse whole, its record whole, and one `FieldClaim` per value given to a field, with `FieldClaimEvidence` spans. Both already have `origin` ('extraction' or 'user') and `origin_user_id`. There is no verdict, vote or draft table, no API over any of it, and the parsed paper's text is kept only as its hash.

**ns-validate (label-studio).** Three papers, five projects, seven task kinds; 210–300 one-field tasks per paper. What it taught:

- Reviewing one field per task was the main cost: 95% of tasks were single-field judgements; grouping by entity would have cut them to 48–70.
- A project's form cannot change once answers exist, entries of a list cannot be added or removed, and a new entity's fields are typed as prose.
- Highlights started off screen with no auto-scroll; `Alt+.` cycling was the only navigation.
- Exporting meant decoding control names like `entities_row_0_3` back to local ids; rebuilding a corrected record was designed but never built.
- Two-reviewer adjudication (take left, take right, synthesize, escalate) and agreement on sorted canonical forms worked and are worth keeping.

**Compose branding.** React 19, Vite, TypeScript, MUI v5, TanStack Query, zustand and Auth0. Theme inline in `compose/neurosynth-frontend/src/index.tsx`: primary `#0077b6` (light `#0096c7`, dark `#023e8a`), secondary orange `#ef8a24`, error `#ff6b6b`, warning `#dfc23a`, success `#4caf50`, Roboto 300.

## Backend design

A review is one reviewer's append-only log of typed edits on one paper's extraction, kept beside a materialized copy of the edited documents; the original documents and the public truth layer are never changed by it.

**Why an edit log and not edited documents or truth-layer claims.** Three ways were weighed:

| Option | Per-user | Audit and notes (N5) | Compare (R14–R16) | Export (R18) | Isolation (N9) | Verdict |
| --- | --- | --- | --- | --- | --- | --- |
| Save each reviewer's edited documents whole | yes | no: the why and the order are lost | by diffing JSON trees, noisy on list reorders | direct | yes | rejected |
| Write reviewer claims straight into `FieldClaim` (origin user) | yes | partly: no notes, no rejections, no entity or link edits | yes for slots only | needs a rebuild | no: public tables change | rejected for drafts; used for promotion |
| Typed edit log + materialized documents | yes | yes: every op has who, when, before, after, note | by comparing ops keyed by entity and slot | from the materialized copy | yes | **chosen** |

The log is the truth; the materialized documents are a cache rebuilt from the original plus the log, validated against study_schema's JSON Schema after each batch, so an export is always a valid record.

**Tables (new, in neurostore's database, never exposed by the public API)**

| Table | One row per | Holds |
| --- | --- | --- |
| `review_sources` | extraction of a paper loaded for review | base study, the original parsed paper, coordinate parse and extraction record, where it came from (pipeline run and config, or an upload), schema versions |
| `reviews` | reviewer × source | owner, state (in progress, submitted, set aside, reference), the materialized record and coordinate parse, a progress summary, the last applied op |
| `review_ops` | edit | review, sequence number, client op id (so a retried save is applied once), op type, target, value before, value after, note, time |

**Full text (new, shared by all of neurostore).** One `fulltexts` table holds every rendering of a paper's text, unique per (base study, sha256), and is meant to replace `BaseStudy.pubget_fulltext` and `BaseStudy.ace_fulltext` (see Migration below). /review offsets index one exact row of it (fixes A4).

| Column | Holds |
| --- | --- |
| id, base_study_id | the paper it renders; several rows per base study |
| source, source_version | which ns-pond-ingestion-workflow source produced this processed text (one of pubget, pmc, europepmc, elsevier, springer, ace, pdf), and its version. neurostore receives only that processed text, never the XML, HTML or PDF behind it |
| sha256 | hash of the text, unique per base study (D11); the key the extraction record's text_sha256 points at, and the row a review source points at |
| text | the text itself |
| created_at | when it was added; breaks ties within a source preference (newest wins) |

- **Best rendering.** `BaseStudy.fulltext_id` points at the best row: the most preferred source, then the newest, then the smaller id. The preference lives in code, not in a column (`FULLTEXT_SOURCE_PREFERENCE` in `models/fulltext.py`, D73): publisher XML (pubget, pmc, europepmc, elsevier, springer), then ace, then pdf. The pointer is recomputed only when a fulltexts row for that study is added or removed (one indexed query on `(base_study_id, created_at)`), so reads never rank anything. A new source needs an entry in the preference before it can be ingested.
- **Review offsets are exact, not best.** A review source points at the row whose sha256 its record carries, even if a more preferred source arrives later; switching renderings would move every offset.
- **Kept off BaseStudy's hot path.** The text lives in its own table, so BaseStudy rows stay narrow and the ORM relationship is lazy (`lazy="raise"`, D12); listing, searching or serializing base studies never touches text. Text is fetched by id or sha256 only where it is shown or exported, and only through /api/review to the research group (admin-reviewer); no public endpoint returns text (Q5).
- **Migration.** Not built. The plan (D6) is a CLI backfill run after deploy: rows from `pubget_fulltext` (publisher XML) and `ace_fulltext` (ace) with their hashes, every `fulltext_id` set, the readers of the two columns switched to the pointer, and the columns dropped in a following release. Today the table is filled by review import only, `cli.py` has no backfill command, and `BaseStudy.pubget_fulltext` and `ace_fulltext` are still the columns everything else reads. No workgraph unit tracks it; it is follow-up work after #1840, tracked in #1844 (D6).

**Op types.** Each targets something the schema names, so ops from different reviewers line up for comparison.

| Op | Target | Notes |
| --- | --- | --- |
| `verdict` | slot, entity, relationship or coordinate analysis | accept or reject, with an optional note. Accepting without an edit records the target as verified unchanged. Rejecting without an edit is allowed |
| `set_value` | slot | new value, extraction status, value source, unreported reason; validated against the slot's range |
| `set_evidence` | slot | the whole evidence record after the change (status, sets of spans), so add, remove and move are one op type |
| `create_entity` / `delete_entity` | entity of a class | a new entity gets a reviewer-minted local id; delete lists the references it leaves dangling |
| `link` / `unlink` | reference slot on an entity | target local id; the op stores the reason note when given |
| `coordinate` | coordinate analysis | relabel, split, merge, add, or a point edit (accept and omit go through verdict); recorded as the schema's revision verdicts |
| `note` | anything, or the paper | free text with no change |

**Provenance and verification (R23).** Whether a person changed something and whether a person checked it are two separate facts, kept for slots, entities and relationships alike.

| State | Set by | Meaning |
| --- | --- | --- |
| unchecked | nothing yet | as extracted; no person has looked |
| verified | an accept verdict with no edit | a person checked it; the value is still the extraction's |
| edited | set_value, set_evidence, link / unlink or a coordinate edit | a person changed it; also counts as verified |
| added | create_entity, or a link to a new target | a person created it; also counts as verified |
| removed | a reject verdict or delete_entity | a person removed it |

- **In a review**, each target's state is derived from the op log and kept in the materialized copy, so progress (R13), compare and the UI read it without replaying ops.
- **In the truth layer**, entities and relationships get claim rows beside FieldClaim, `EntityClaim` (class, local id, extraction version) and `ReferenceClaim` (source entity, reference slot, target) (planned with promotion, P1; none of the three tables below exists yet except FieldClaim, and an entity's stable id lives on StudyEntity, D64), each with the same `origin` ('extraction' or 'user') and `origin_user_id`. So `origin` says who produced a value, for every kind of target.
- **Verification** (planned with promotion, P1; no such table exists yet) is its own table, `ClaimVerification` (claim kind and id, user, review, time). It is written for verified and edited targets, so an extraction-origin claim with a verification row means checked and unchanged, and a claim with no row means unchecked. Several reviewers can each verify the same claim.

**Identity.** Entities are addressed by `local_id` within a source, coordinate analyses by their content key. A point edit changes an analysis's key, so the materialized coordinate parse becomes a revision whose verdicts map old keys to new ones, exactly as the ingester expects. There is only ever one revision, of the original parse; ops target an analysis by its key in that revision (D54, D55).

**Non-coordinate analyses (R24, N8).** The ingester stops dropping analyses without coordinates. It keeps them, and `Analysis.has_coordinates` is false for them. The flag is not set at load from the parse: `services/has_media_flags.py` sets it from whether the analysis has points, and never by hand. /review does not read it for hiding: `hidden()` derives the hidden set from the record, parse, revision and provenance.

- **Hidden set.** Non-coordinate analyses, and every entity reachable only through them, are hidden. The rule lives in `review/core/bundle.py` `hidden()`. It is recomputed for every bundle and returned with every op result, so the client never holds a stale set after `create_entity` or `link` (D28).
- **In /review.** Hidden items are left out of guided order, audit queues and progress totals until the reviewer turns on "show non-coordinate analyses" (Shift+H). When shown, they sit after every coordinate analysis, greyed and labelled.
- **Elsewhere in neurostore.** The public API and meta-analysis tools keep today's behaviour by filtering on the flag, so nothing downstream starts seeing these analyses unasked.
- **Export.** Always includes them, so the round trip is lossless whether or not they were shown.

**API.** Routes under `/api/review/`, served by the existing neurostore app and allowed only to `admin-reviewer` (D25–D28, D69, D82). The table is `REVIEW_HANDLERS` in `resolver.py`:

| Route | Does |
| --- | --- |
| `GET /review/sources/` | lists sources, each reviewer's progress and the assignees |
| `GET /review/sources/{id}/bundle` | one paper's bundle for the caller: text, documents, the caller's review and op log, the entity index, the hidden set and the other reviewers |
| `PUT /review/sources/{id}/review` | starts the caller's review (201, or 200 when it exists) |
| `GET /review/reviews/{id}` | reads any review |
| `PATCH /review/reviews/{id}` | changes its state (the owner: submit, reopen, set aside, resume; a lead marks the reference, which is terminal, D27) |
| `POST /review/reviews/{id}/ops` | applies a batch of the owner's ops |
| `GET /review/reviews/{id}/export` | exports one review as a study_schema layout |
| `POST /review/exports/` | bulk export for a filter |
| `POST /review/imports/` | loads papers from a zip (lead reviewers only) |
| `POST /review/imports/pipeline` | loads papers from a pipeline run read from neurostore, with the parsed papers and texts as an uploaded layout (lead reviewers only; D84) |
| `GET /review/schemas/{name}` | serves the pinned study_schema JSON Schemas (D77) |
| `GET /review/base-studies/{id}/assignments` | lists a paper's assignees |
| `PUT` / `DELETE /review/base-studies/{id}/assignments/{user_id}` | assigns or releases a reviewer |
| `GET /review/reviewers/` | lists reviewers |
| `GET /review/me` | the caller's id, name and whether they are a lead |

`DELETE /base-studies/{id}` answers 409 with `under_review` (the number of papers loaded for review that read its text) instead of deleting a reviewed paper. Comparison between reviewers and between extractions (R15, R16) is not built; the diff against the original (R14) is. A `user_has_role` helper generalizes `is_user_admin`.

**Promotion (later, P1).** A lead reviewer marks one review as the reference and promotes it: the ingester receives the materialized documents as a new extraction version. Every slot, entity and relationship the review edited or added lands as an `origin='user'` claim with the reviewer's id. Everything it verified gets a `ClaimVerification` row, including claims it left unchanged, which keep their extraction origin.

## UX iterations and decisions

Six questions decide how the app feels; each was worked through in two or three versions against the 22fv2dADxHqR record (1,012 slot values, 11 coordinate analyses, 3 tables) and ns-validate's lessons. None has been tested with reviewers yet: the first unit of the workgraph is a clickable prototype of the chosen versions, and this section is the hypothesis it tests.

**The principles every decision below is judged by**

1. Keep the claim and its evidence in view together; a reviewer should never scroll away from one to check the other.
2. Settle structure before detail: do not ask anyone to polish a value on an entity that will be deleted.
3. Judge each thing once, where it is first met.
4. Make the easy cases one keystroke and spend attention on the doubtful ones.
5. One focus at a time; colour means something, never decoration, and never carries meaning alone.
6. Edit in place; a separate screen for an edit is a context switch.

**Iteration 1: the screen layout**

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. Three panes: entity tree, text, form | Everything reachable at once | The text gets about 40% of a 1440 px screen; the tree repeats what the form shows | rejected |
| B. Form first, text in a popup or below (label-studio's shape) | Familiar | Evidence off screen; ns-validate's main complaint | rejected (principle 1) |
| C. Text left (60%), inspector right (40%), a 48 px outline rail that opens over the text on demand | Text readable; claim and evidence side by side; navigation one key away | Outline hidden by default | **chosen**; the rail opens with `O` and stays open if pinned |

![Chosen layout C, wireframe in guided mode](https://github.com/neurostuff/neurostore/wiki/images/review/layout-c-wireframe.svg)

The focused slot's evidence is filled in blue with its set number, a new selection in the second colour with its action bar, and other evidence only underlined; in the inspector, each slot shows its status as a small shape with a short text label, never colour alone, in colours that pass 3:1 on white (D21): evidence not found, value generated, not reported (ambiguous), not reported, evidence present, or a reference.

**Iteration 2: the guided order** (you were unsure; this is the central call)

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. Slots, then entities, then relationships | Starts with the most numerous items | Values get polished on entities later deleted or merged | rejected (principle 2) |
| B. Entity inventory, then relationships, then slots (ns-validate's staged plan) | Structure first | Entities met without the analysis that needs them, so whether one is right is hard to judge | rejected |
| C. Coordinates first, then every analysis entity and its content, then outward to the entities the analyses use, each judged once, then leftover entities and a final relationship audit | Follows how the paper is read and what neurostore users consume; each entity judged once, in context | Groups, tasks and the like wait until every analysis is done | **chosen**; the analyses are settled first, so every other entity is judged against analyses already known to be right |

**Iteration 3: the unit of a judgement**

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. One slot per step (ns-validate) | Simple | 210–300 steps a paper, 95% one-field judgements | rejected |
| B. One entity card per step, every slot on it with its own status; `A` accepts the focused slot, `Shift+A` accepts every untouched slot that has evidence | 35–50 steps a paper; doubtful slots still judged one by one | Easy to over-accept | **chosen**, with doubtful slots sorted first: no evidence found, then generated, then ambiguous, then the rest |

**Iteration 4: showing evidence**

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. All evidence always, one colour per entity class | Shows coverage | 743 highlighted values overlap into noise | rejected (principle 5) |
| B. Only the focused item's spans, strong; everything else as a faint underline; ticks in the scrollbar for the focused spans | One focus; coverage still visible; jumping is easy | Faint underline can be missed | **chosen**, with a toggle to show all |
| C. Evidence only in a margin list | Clean text | Breaks principle 1 | rejected |

**Iteration 5: editing relationships**

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. A matrix of sources against targets (ns-validate) | Whole picture at once; good for audit | Away from the entity being reviewed | kept for the final audit step |
| B. Chips on the entity card, added with a type-ahead | Edited in place (principle 6) | No overview | **chosen** for guided and targeted modes |
| C. A node-link graph | Pretty | A hairball at 40 analyses | rejected for editing; maybe a read-only overview later |

**Iteration 6: rejecting and notes**

| Version | What worked | What did not | Decision |
| --- | --- | --- | --- |
| A. Free-text note required on every reject | Rich reasoning | Slow; notes left as “wrong” | rejected |
| B. A reason chip (wrong value, not in text, wrong entity, duplicate, other) plus an optional note | Fast; reasons countable for training and for pipeline fixes | Fixed reasons may not fit | **chosen**; the note becomes required only with `other` |

## Review modes

All four modes are views over the same review and the same op log, so a reviewer can leave the guided walk to fix something and come back to the step they left.

**Guided: one paper, start to finish** (R10)

1. **Coordinates.** Each table's points, grouped into analyses as the coordinate parse proposed, sit beside the table in the text. The reviewer checks three things:
    - **Split.** Are the points split into the right analyses? Move points between groups, split, merge.
    - **Complete.** Was every coordinate extracted? Add missed points and omit ones that are not coordinates.
    - **Roles.** Does each analysis have the correct role (result, anchor, …)?

    There is no separate triage stage. A paper that turns out to be unusable can be set aside with a reason from any step.
2. **Analyses.** Every analysis entity first, one card each: its name, its content (contrast, statistic, model terms, inference settings and its other slots) and its evidence. Analyses hidden by R24 are left out unless shown.
3. **Entities, outward from the analyses.** Then the entities the analyses use (groups, tasks, measures, acquisitions, regions and the rest), ordered by how many analyses use them. Each card shows the analyses linked to it, so its links are checked here too. Each entity is judged once, and ones already reviewed show as done.
4. **Leftover entities.** Entities no analysis uses: keep, link, merge into another, or delete.
5. **Relationship audit.** A matrix of analyses against each entity class, to catch a link that is missing everywhere or set where it should not be.
6. **Submit.** A summary of what changed, the open notes, and anything still unreviewed; submitting marks the review done; a submitted review takes no ops until its owner reopens it.

**Targeted: jump to anything** (R11)

- `Ctrl+K` opens a command palette that searches entities, slots, values and the paper text together; choosing a result focuses it in the inspector and scrolls the text to its evidence.
- Clicking a highlight in the text focuses the item it supports; a span supporting several items lists them.
- The outline rail lists every entity by class with its review status; filters show only unreviewed, changed, noted or doubtful items.

**Audit: one entity class across papers** (R12, P1)

- Pick a class (for example Group) and a set of papers; the queue shows one entity at a time with its paper's text, always the same slots in the same place, so the reviewer builds a rhythm.
- Suited to fixing a systematic extractor error, such as ages reported as ranges, across 100 papers at once; each edit still lands in that paper's review.

**Compare** (R14–R16)

- A side-by-side of the review against the original, another reviewer or another extraction, item by item; see the comparison section.

## Highlighting and evidence editing

The text is rendered once and never re-rendered for highlighting: highlights are drawn with the browser's CSS Custom Highlight API over ranges, so switching focus between items changes only which ranges are registered (N2, N3).

**What a reviewer sees**

| Item | Look | Why |
| --- | --- | --- |
| Focused item's spans | primary blue fill, with a small set number (1, 2, …) at each span's start | sets are alternatives; numbers, not colours, tell them apart (principle 5, N6) |
| Span being added or moved | secondary orange fill with drag handles | the one thing in motion stands out |
| Every other piece of evidence | faint dotted underline | coverage stays visible without competing |
| Text no evidence uses, inside Methods and Results | nothing | the reviewer's eye goes to what is claimed |
| Focused spans' positions | ticks in a strip beside the scrollbar; `]` and `[` jump to the next and previous | ns-validate's highlights started off screen with no way to reach them |

**Jump to evidence (R2).** Clicking or keying onto any slot, entity or relationship scrolls the text to the first piece of its evidence in reading order. It is centred and briefly pulsed, and the text pane does not move otherwise. A counter in the text pane's header (for example "evidence 1 of 4") has next and previous arrows, the same as `]` and `[`. Those wrap at the ends and cross sections and tables.

- **Slot:** its own spans, all sets, in reading order.
- **Entity:** the spans of all its slots, merged in reading order.
- **Relationship:** any spans attached to the link itself (see Q1), else the evidence of the reference slot that holds it.
- **No evidence:** the text stays where it is and the counter reads "no evidence", or "not reported" with its reason.

**What a reviewer does**

- **Add.** Select text; a small bar appears at the selection: `E` adds it to the focused slot's first set, `Shift+E` starts a new set, `Esc` cancels. Selections snap to word edges; hold `Alt` for exact characters.
- **Remove.** Click a focused span, then `Backspace`; or the × on its row in the inspector, which lists every span with its text.
- **Move.** Drag a handle at either end of a focused span; it snaps to word edges as well.
- **Find who cites a span.** Click any underline: the items it supports open in a small list; choosing one focuses it.
- **Mark absent.** `N` sets the focused slot to not reported, asks for the reason (ambiguous, outside the text, cited elsewhere, undetermined) and clears its evidence, as the schema requires.

**Tables.** The parsed paper's `tables` hold only `table_id`, `label`, `number`, `caption` and `footer`; no row or cell spans. The app finds a table in the text as a line equal to its `label` (an optional `.` allowed), followed by lines containing tabs. Each such line is a row, and its cells are split at tabs, so cell offsets are exact. A table whose label line is not found is shown as paragraphs. Section headings come from `#` markers, plus a first line equal to the title; R1's "sections" are these headings.

**Every span is checked.** Before a span is saved, its `text` is taken from the paper text at its offsets, so `text == source[start:end]` always holds; there is no way to type a span's text.

## Keyboard shortcuts

Single keys act whenever the focus is not in a text field; they are mnemonic where possible, and `?` shows this table in the app. No shortcut overrides a browser shortcut except `Ctrl+K` and `Ctrl+Z`, which the app owns.

| Key | Action | Where |
| --- | --- | --- |
| `J` / `K` | next / previous slot on the card | inspector |
| `Shift+J` / `Shift+K` | next / previous card within the current step (analysis or entity) | guided steps 2–4 |
| `Alt+Shift+J` / `Alt+Shift+K` | next / previous guided step (matched by key position, so it works on a Mac) | guided |
| `,` / `.` | move the focused evidence span's end a word back / on (one edit and one undo step per press) | record |
| `<` / `>` | move the focused evidence span's start a word back / on | record |
| `Backspace` | remove the focused evidence span; in coordinates, remove the focused point | record, coordinates |
| `A` | accept the focused slot, entity or link | anywhere |
| `Shift+A` | accept every untouched slot on the card that has evidence | card |
| `R` | reject: opens the reason chips (`1`–`5` pick one) and an optional note; in coordinates, relabel the focused analysis | anywhere |
| `Enter` | edit the focused value; `Enter` again saves, `Esc` cancels | inspector |
| `N` | mark not reported, with its reason | slot |
| `E` / `Shift+E` | add the selection to the focused slot's set / as a new set | text selection |
| `]` / `[` | next / previous piece of the focused item's evidence (wraps; the counter shows which) | text |
| `L` | add a link: type-ahead over entities of the right class | card |
| `C` | create an entity of the focused class; in coordinates, add an analysis to the focused analysis's table | outline, card, coordinates |
| `Shift+Backspace` | delete the focused entity (confirms, listing dangling links); in coordinates, omit the focused analysis (confirms) | card, coordinates |
| `M` | move the focused point to another analysis | coordinates |
| `S` | split the focused analysis at the selected points | coordinates |
| `G` | merge the analyses selected for a merge into the focused one (confirms, listing the Analysis entities removed) | coordinates |
| `P` | add a point to the focused analysis | coordinates |
| `Space` | select or unselect the focused point; on an analysis, select it for a merge (also Shift+click) | coordinates |
| `J` / `K`, `Shift+J` / `Shift+K` | next or previous point; next or previous analysis | coordinates |
| `;` | add or edit a note on the focused item | anywhere |
| `O` | open or close the outline rail | anywhere |
| `Shift+H` | show or hide non-coordinate analyses and what only they reach | anywhere |
| `D` | toggle the diff against the original | anywhere |
| `Ctrl+K` | command palette: search entities, slots and text | anywhere |
| `Ctrl+Z` / `Ctrl+Shift+Z` (Cmd on a Mac; `Ctrl+Y` also redoes) | undo / redo one user intent | anywhere but a text field, where they stay the field's own text undo |
| `?` | show the shortcuts | anywhere |

## Comparison

Every comparison lines items up first, then classifies each pair; lining up is exact within one extraction and proposed (then correctable) across extractions.

| Compared with | How items line up | Typical use |
| --- | --- | --- |
| The original extraction (R14) | Same source, so the same local ids; the op log already says what changed | `D` in any mode; the submit summary |
| Another reviewer, same source (R15) | Same local ids; entities either side created are matched by class, name and overlapping evidence | Adjudication: keep mine, take theirs, write a third value, or flag for a lead reviewer |
| Another automated extraction (R16) | Coordinate analyses by content key, exactly; other entities proposed by class, normalized name and evidence overlap, and the reviewer confirms or fixes the pairing | Which model to trust; pondie run against run |

**How a pair is classified:** same; value changed; same value, different evidence; only on one side; status changed (extracted against not reported). Evidence agreement is measured by character overlap of the spans (intersection over union), so a span moved by one word still counts as nearly the same.

**What the view shows:** the inspector splits into two columns with differences marked and the same items collapsed; the text shows both sides' spans for the focused item, one as fill and one as outline. Taking the other side's value is one key and is recorded as an op with the source named, so adopted values stay traceable.

**Agreement numbers** (per paper, per class, per reviewer pair): share of slots with the same value, mean span overlap, and entities matched; exported with the reviews for training-data quality checks.

## Import and export

Import and export use study_schema's own file layout (`study_schema.layouts`), so a reviewed paper goes back into pondie, the ingester or a training job without conversion.

**Import (R17).** Two ways in, both validated before anything is stored:

- **Files.** A zip in the layout's two trees: `corpus/<id>/parse/{parsed_paper.json, coordinate_parse.json}` with the text at the parsed paper's `text_path`, and `run/records/<id>.extraction.json`. The 100 Astra papers were converted to exactly this layout this week (`pondie/scripts/astra_to_study_schema.py`).
- **From neurostore.** A pipeline run already ingested: its stored parse and record, plus the text, which must be uploaded once because neurostore does not keep it (A4).
- **Checks:** each file against its JSON Schema; the parse and the paper share a text hash; the text's sha256 matches; every span's text equals the text at its offsets. A paper that fails is listed with its reasons and not loaded.
- **Positional keys (D34, D92).** Import refuses a positional coordinate key (`prose#N`, `<table>#N`). Only Astra's records ever held them, and the Astra converter moved those to content keys; pondie now writes content keys, so there is nothing else to migrate.

**Export (R18).** Per review, or in bulk for a filter (papers, reviewers, state):

| File | Contents |
| --- | --- |
| `corpus/<id>/parse/parsed_paper.json` and the text | Unchanged from import |
| `corpus/<id>/parse/coordinate_parse.json` | The original parse, unchanged |
| `run/revisions/<id>.coordinate_parse.json` | Only when coordinates changed: the revision, with a verdict for every original analysis |
| `run/records/<id>.extraction.json` | The edited record as a new extraction version, keyed to the parse it read |
| `run/provenance/<id>.json` | The provenance wrapper beside the record (D46): the record's path, its source (a review, or a source as loaded), the source record it derives from by sha256, whether it was reviewed and whether edited, the last edit time and the producer. Written for every exported paper, reviewed or not |
| `review/<id>.ops.jsonl` | The op log: every decision, rejection, reason and note, with reviewer and time; rejected values are kept here as negative examples for training |

Exporting an unedited review gives back the imported documents unchanged as JSON (key order and whitespace may differ) and the text byte for byte (N8, D37); a test round-trips the 100 Astra papers.

## Open questions

- Delete dialog (W11b): should it stay open until the server answers? **Answered (the user, 2026-10-15): close at once; a notice afterwards names any links left dangling (D67).**
- The front end's slot-class walk copied the backend's list of keyed nested classes (Cell, AnalysisGroup, ModelTerm, FactorLevel). **Answered and done (W24): the backend reads the keys from the storage schema's x-unique-keys, so nothing is copied.**

The table below holds questions that could not be settled from the code or the schema; all eleven are now answered. Each names the work it blocks and the answer this design assumes until told otherwise.

| # | Question | Options | Assumed for now | Blocks |
| --- | --- | --- | --- | --- |
| Q1 | Relationships and entities carry no evidence in study_schema. Should reviewers still attach spans to them? | (a) add evidence to reference slots and entities in study_schema; (b) keep such spans only in the review's op log, not in the exported record; (c) no evidence for them | (b) now, (a) proposed to study_schema if reviewers use it. **Answered:** confirmed, (b) now. | Highlighting, export |
| Q2 | Is the guided order (coordinates, analyses, then entities outward from them, leftovers, relationship audit) the one you want? | as designed; slots before entities; relationships before entities | as designed. **Answered:** confirmed, as now designed (coordinates, analyses, then entities outward, leftovers, relationship audit). | Guided mode |
| Q3 | Should a review ever reach the public truth layer? | never (reviews are training data only); promote a reference review as `origin='user'` claims; promote only after two reviewers agree | never in the first release; promotion designed but not built. **Answered:** confirmed. No promotion in the first release; it is designed but not built. | Promotion |
| Q4 | Who settles two reviewers' disagreements? | a lead reviewer (`admin` + `admin-reviewer`); either reviewer; nobody, both kept | a lead reviewer. **Answered:** confirmed, a lead reviewer. | Compare, roles |
| Q5 | May production store and serve full article text to reviewers? | only open-access papers; any paper, reviewers only; only offsets plus a link | open-access only (PMC licence checked at import). **Answered:** any paper may be served, but only to the research group (holders of `admin-reviewer`). There is no open-access check. | Text storage, import |
| Q6 | How is a human-reviewed record marked inside the exported file? | a new `extraction_metadata` field for reviewer and review id; a separate correction-record schema; only in the op log | ask study_schema for a reviewer field in `extraction_metadata`. **Answered:** confirmed, a reviewer field in `extraction_metadata`. | Export |
| Q7 | Which papers are reviewed first, and does anyone assign them? | the Astra 100; a queue per reviewer; free choice | **Answered:** reviewers assign themselves (R21) and see who else has edited a paper (R22); start with the Astra 100. Reviewers mostly assign themselves; a lead reviewer (admin) can also assign a paper to any reviewer (R21). | Queue |
| Q8 | How many reviewers per paper? | one; two on a sample for agreement; two on all | one, with two on a 10% sample. **Answered:** confirmed, one reviewer, with two on a 10% sample. | Compare |
| Q9 | When study_schema's version changes, what happens to open reviews? | freeze each review at its version; migrate reviews forward | freeze; export in the review's version. **Answered:** confirmed, each review freezes at its version. | Backend |
| Q10 | Which “other automated extractions” must compare work against? | other pondie runs; other models' records in the same schema; anything else | records in the same schema only. **Answered:** confirmed, records in the same schema only. | Compare |
| Q11 | Who creates the production Auth0 application for /review and grants the role? | you; an ops owner | you, before the first deploy. **Answered:** confirmed. You create the Auth0 application and grant `admin-reviewer` through neurostore's existing admin panel, so no role-management UI is needed. | Deploy |

- **fulltexts.tier (from the #1840 review):** drop the column? Recommended: the stored tier only mirrors a fixed source-to-tier map, and each new source (springer, D72) has to be given one. **Answered (the user, 2026-10-15): drop it (D73).**
- **Pipeline coordinate revisions (from the #1840 review):** store a pipeline's coordinate revision on the source, so a review starts from it, with per-analysis authorship (model or reviewer)? **Answered (the user, 2026-10-15): yes (D74), unit W26.**
- **Schemas from the backend (from the #1840 review):** serve study_schema's schemas from the backend instead of the front end's synced copies? **Answered (the user, 2026-10-15): yes (D75), unit W25.**
- **Several levels on one side of a contrast (from the Astra 100, 2026-10-19):** cells hold one level of one term with a sign, so "CS+VISC and CS+AUD > CS−" (two positive levels of one term against one negative) cannot say whether the two are averaged, summed or tested as a conjunction; the analysis name says ∩, the cells cannot. Options: (a) a combination field on Effect (mean, sum, conjunction); (b) one analysis per pair plus a conjunction analysis; (c) leave it to the name. Assumed for now: the card's headline says "and" and claims nothing more. Blocks nothing; a study_schema change if (a).

- **Storage `id` (from SS5):** extraction-to-storage.map.yaml says a storage `id` is a deterministic hash of the source location for Analysis (and others), but a minted UUID for Group. D64 says a stable id is never a hash. Should storage `id` be the minted UUID for every class, so `stable_id` can map onto it, or stay as it is with `stable_id` extraction-only (D83)? **Answered: D83 stays; the storage id is the store's own key.**

- **Authorship in the export (from W26):** study_schema's coordinate parse has no slot saying whether an analysis's current form came from the model or a reviewer. Add one (a study_schema PR, like SS1–SS5), or leave authorship to neurostore's bundle and UI? **Answered in part (W26): not exported (`review/app/exports.py` TODO); still open.**

## Workgraph

The workgraph began as twenty-one units in six phases (the diagram below shows that plan); the implementation log now runs to W42 and the units added since are listed there. The review model and its op types (W3) come first because the database, the API, the export and every editor are generated from or validated against it, so a change lands in one place.

![Workgraph: the original 21 units in 6 phases](https://github.com/neurostuff/neurostore/wiki/images/review/workgraph.svg)

Each phase needs the one above it in the same column; the one cross-lane need is the op client (W12), which waits for the backend's op endpoint (W7).

Two units came out of review:

- **W21 Migrate existing pondie records to content keys:** dropped (D92). Only Astra's records held positional keys, and the Astra converter already moved them; a pondie rekey script was built and not shipped (unmerged worktree pondie-rekey).
- **W20 Authenticated AWS database backups** (before W18 stores full text in production). Require authentication on the backups, create their credentials with the AWS CLI, and copy them to your laptop, the neurostore.org server and the neurostore.xyz server. The credentials never go in the repository or this doc.

**Rules that keep each thing edited once**

- The prototype (W2) settles layout and guided order before any production code, so W10, W11 and W14 are built once.
- Slot editors are generated from study_schema's JSON Schema (W11), not written per class, so a schema change needs no front-end edit.
- Compose's inline theme moves to a shared package in W9, so compose and /review take it from one place; compose is touched once.
- The API spec (W4) lands in neurostore-spec once, after W3; the SDK is generated from it, never hand-edited.
- Import (W6) and export (W8) share one layout reader and writer from `study_schema.layouts`, tested together on the Astra 100.

## Risks

| Risk | Likelihood | Effect | Mitigation |
| --- | --- | --- | --- |
| The guided order feels wrong to reviewers once they use it | medium | rework of the guided mode | the prototype (W2) tests it on 3 papers with 2–3 reviewers before the real app is built |
| `Shift+A` makes over-accepting easy, so reviewed data is no better than extracted | medium | training data with silent errors | doubtful slots sorted first and never bulk-accepted; per-reviewer accept rates shown to the lead; a 10% double-review sample |
| Records keep positional keys, so coordinate sets do not line up with parse analyses | high today | links between analyses and their coordinates lost on import | **Decided:** a one-time migration moves every existing pondie record to content keys before /review imports anything, so import needs no mapping (see Import). |
| study_schema changes under open reviews | medium | reviews that no longer validate | reviews frozen at their schema version (Q9); export names the version |
| Storing full text on production raises licensing questions | medium | papers that cannot be reviewed | text served only to the research group (admin-reviewer) through /api/review, never by the public API (Q5). Database backups on AWS now hold full text too, so they must require authentication, with no public or anonymous access. The backup credentials go to three places only: your laptop, the neurostore.org server and the neurostore.xyz server. They are kept out of the repository and this doc. |
| The materialized documents drift from the op log | low | an export that disagrees with the history | rebuilt from the original plus the log in a nightly check; any mismatch is reported, the log wins (not built: no code runs this check) |
| One worker blocked by a heavy request, as /admin did on staging | low | the whole API stalls | review endpoints page and stream; no endpoint loads unbounded related rows |

## Implementation log

Work is on branch `feat/review-app`, cut from neurostore master at `961d0f0e`; draft PR [neurostuff/neurostore#1840](https://github.com/neurostuff/neurostore/pull/1840). Each unit is committed and pushed as it lands, and this log is updated with it.

**Units**

| Unit | State | Where |
| --- | --- | --- |
| W1 Open questions | done | Open questions above |
| W3 Review model and op types: the contracts | done | `review/schema/review-ops.schema.json`, `review-bundle.schema.json` (references.json, once listed here, was replaced by x-reference in W24) |
| W3 / W7 Op application, entities, paths, provenance | committed (5e1d5ce1), with the shared helpers (d6ffbb01). Three fix rounds: shared helpers on Opus ($2.35); local fixes and test gaps on Haiku ($0.05, then $0.12). The tests review's blocker (undo restoring at the wrong position) is fixed by D19. 478 tests pass in the gate | `store/backend/neurostore/review/`, `neurostore/study_schema_tools.py` |
| W5 Review tables, fulltexts, admin-reviewer role | committed (27e9fae9) after two Haiku fix rounds. 48 tests, and 280 with the API suites | `models/review.py`, `models/fulltext.py`, `models/fulltext_listeners.py`, one migration, `resources/utils.py` |
| W6 / W8 Layout reader and writer (no database) | committed (36c31d03): the Opus version from E5, plus one Haiku fix round. 53 tests | `review/core/layout.py` |
| W2 Prototype, slice 1: shell, text pane, highlights, inspector | committed (3e3d99d3), after a fix round on both sides: backend D20, D22–D24 on Haiku ($0.08, 2fbebaa9), front end on Opus. 111 tests, all 29 mutants killed; the golden ops apply in the backend (12 passed). Focus takes 5–13 ms per slot and about 45 ms per entity on the largest paper. Slice 1 leaves out: the pulse on jump, the counter's arrows, Alt for exact characters, Esc to cancel, set numbers at span starts, scrollbar ticks, click-a-highlight to focus, outline pinning and filters, and the guided order for Shift+J/K | `store/review-frontend/`, `packages/neurosynth-theme/` |
| W4 / W7 API: spec paths and endpoints (sources, bundle, start review, ops, state, base-study delete 409) | committed (f3cbd920); spec PR neurostuff/neurostore-spec#110 (2546357, 94e5922). Built on Opus ($4.52), then two Haiku fix rounds: D28–D30 and the shared helpers ($0.12); the test gaps, with all 16 targeted mutants killed, and a response-against-spec test ($0.26). 504 backend tests and 110 front-end tests pass | `resources/review.py`, `review/app/service.py`, `review/core/bundle.py`, spec `feat/review-api` |
| W6a Import from study_schema files (CLI and `POST /review/imports/`) | committed (7786d969); spec commits 62e840f and 4df68f8 on #110. Built on Haiku ($0.12), reviewed for structure (2 major) and tests (1 blocker, 7 major, 20 of 41 mutants survived), then fixed on Haiku ($0.18) with D35 and D36: all 40 mutants killed. 557 backend tests pass. The Astra 100 load in 44 s against a copy of a local database, and a re-import skips all 100 | `review/app/imports.py`, `neurostore/base_studies.py`, `cli.py` |
| W8 Export and the Astra 100 round trip | committed (fc211a02); spec commits f8e5ba9 and 487d008 on #110. Built on Haiku ($0.10), reviewed for structure (1 blocker, 2 major) and tests (3 blockers, 7 major, 22 of 54 mutants survived), then two Haiku fix rounds ($0.09, $0.13; D41, D42) killed all 57 mutants. 595 backend tests pass. The Astra 100 round trip passes: exporting the 100 loaded sources from a copy of a local database (6 s, 54 MB) gives back every parsed paper, coordinate parse and record equal as JSON, and every text byte for byte | `review/exports.py`, `review/core/layout.py`, `cli.py` |
| D43/D44/D46 backend round | committed (96486c3d); spec 0e39d45. Structured 422s, golden op scenarios for the front end, and provenance wrappers beside exported records (D40 withdrawn); jsonschema declared. Haiku ($0.10). 601 backend tests; the Astra round trip passes with 100 wrappers | `review/core/ops.py`, `review/app/exports.py`, `review/schema/record-provenance.schema.json` |
| W12 (with W9 auth) Front end on the real API: Auth0 sign-in, an HTTP ReviewApi, and an op client that saves continuously (R20) and recovers from 409, 422 and network errors | committed (d0412f9d). Built on Opus ($6.17); reviewed for structure (4 major) and tests (8 major, 23 of 76 mutants survived); fixed on Haiku in three parts (golden extension $0.07, code $0.21, tests $0.20; D43–D47, E11). 245 front-end tests (15 todo), with typecheck, lint and build clean; the client replays all 21 recorded op-endpoint scenarios | `store/review-frontend/src/api/`, `src/store/opClient.ts` |
| W11a Front-end apply for the ops the editors emit (D49, D50) | committed (8aa5a5a4 backend, 812aba60 front end). Built on Opus ($5.53, after a stopped first run of $1.51); reviewed for structure (2 major) and tests (3 major, 11 of 61 mutants survived); fixed on Haiku in three parts (backend $0.03, code $0.17, tests $0.20), which found and fixed a create sent before its id was minted. 37 golden entries both sides reproduce; 593 backend and 299 front-end tests | `store/review-frontend/src/model/`, `src/store/` |
| W11b Editing in the inspector: slot editors generated from the extraction-record JSON Schema; verdicts (A, Shift+A, R with reasons), notes, not reported (N); link (L), unlink, create (C) and delete (Shift+Backspace) | done. Built on Opus ($7.78); reviews structure 0/4/6/4 and tests 0/5/9/3 (Opus, $2.36 for tests); fix round on Haiku in three parts ($0.09 backend, $0.28 code, $0.43 tests). 434 front-end tests, 79 of 79 mutants killed; backend replays the inspector's own emitted batches (7 golden entries) and pins every slot's schema class (D53, 190 rows). Bundle 1,147 → 983 kB (D52) | `store/review-frontend/src/inspector/` |
| W13a Coordinate revisions in the core: edit_points, split, merge, add; verdicts derived from the analysis set (D54–D56), the record following (D58), restore (D59) | built on Opus ($11.04); reviews: structure 0/5/14/5, docs 0/5/8/3, tests 3/11/18/4, performance 2/3/4/1. Haiku fix ($0.43): record_follow.py and lists.py split out, D61 refusals, contract refusals moved into review-ops.schema.json, 50 of 51 backend mutants killed (the survivor is unreachable on a valid record). N4: apply_batch now copies state once per batch (replaying applied ops only on a refusal) and rebuilds the entity index only after record changes; a 100-op coordinate batch on a 40-analysis paper went from 2.37 s to 0.33 s, pinned by test_coordinate_batch_speed.py. 646 review and ingest tests pass | `store/backend/neurostore/review/{coordinates,record_follow,lists}.py` |
| W13b The coordinates step: analyses beside their tables, point editors from the coordinate-parse schema, A/R/omit, M, S, G merge, P, C add (D57, D60) | built on Opus ($15.54); fix round on Haiku: code ($0.21: shared toolbar, dialogs and card head with the inspector, coordinates/focus.ts, emitBatch for moves, split-link notices, memoised layout) and tests (D63; all 33 front-end mutants killed, an integration test driving the screen on the backend's recorded linked bundle, the fromPoint offset blocker fixed, toRange 7–10x faster). 563 front-end tests | `store/review-frontend/src/coordinates/` |
| W22 Op throughput: validate only what a batch changed (entity parts by item identity, created and changed entities, list membership, the revision diffed against the one it replaced), each owner checked for its own keywords, full validation kept as the oracle (`ops.VALIDATION`; since W36 only `test_incremental_validation.py` compares incremental against full validation) | committed as 8a8b6c01 after reviews (structure 0/1/6/6, tests 0/0/5/1) and a Haiku fix round; D70 adds the source check. One op 0.87 s to 0.03 s; refused 100-op batch 93 s to 0.6 s; 1433 backend tests pass | `store/backend/neurostore/review/core/validation.py` |
| W23 The doc answers of 2026-10-15: (1) one way to judge: accept and reject on a coordinate analysis go through the verdict op only, the coordinate op keeps relabel, split, merge, add and point edits, and export writes a coordinate reject as omit; (2) export takes each analysis's verdict from review provenance, fixing the "not judged" bug; (3) a key-changing point edit becomes the new edit verdict once study_schema has it (ask before opening that change), staying a one-replacement split until then; (4) a replaced single-valued link is marked removed; (5) the wrapper records reviewed separately from edited; (6) connexion's 400s become ErrorResponse, without echoing the batch; (7) 401 and 403 carry ErrorResponse bodies; (8) the ingest import leaves neurostore/__init__.py; (9) jsonschema is declared; (10) make-fixtures.py and import fail without schema_version or article_id; (11) client_op_id allows 128 characters, unlink refuses index; (12) /review/ reuses the main site's session, served through the main app's dev origin, with interaction_required added to the sign-in codes; (13) a SHA-256 and UUID fallback outside secure contexts; (14) hidden-page flushes under 60 KiB (the browser caps a keepalive body at 64 KiB), never splitting a group of ops; (15) request bodies capped before they are read; (16) review-import requires --user-id; (17) D65: dedupe re-imports on record plus wrapper; (18) D66: block on a refused save, structural edits as one batch, 422 paths in the reviewer's terms, undo from the banner; (19) D68: progress column in the paper list; (20) D64: stable entity ids on EntityClaim, after SS5 | front-end half (W23-FE) committed in 07c60596: the secure-context fallbacks, the hidden-page keepalive split (groups kept whole), D66's blocked save (banner by card and slot, Discard, Download, Undo; real backend paths resolve to the slot), D67's delete test, D68's percent reviewed, and the interaction_required sign-in code. Reviews: structure 0/2/6/2, tests 2/6/5/1, fixed on Haiku; 615 front-end tests pass. Only the coordinate move emits several ops for one intent, so D66(d) has nothing else to batch yet. Backend items split in two, run one after the other (both touch the core, and memory is tight): W23a, items (1)–(5) (judging semantics, which change what W13 built), committed in b8390872 with spec ed90548: built on Opus ($16.96), reviewed (structure 0/2/4/1, tests 0/2/3/2; 26 of 29 backend mutants killed, the rest equivalent), fixed on Haiku; gate 1477 backend passed, 14 skipped, with study_schema's check_revision running (pyarty pinned to main d63f772, which includes jdkent/pyarty#2); 618 front-end passed. Export now derives coordinate verdicts (D76); then W23b, committed in 64b06d7f with spec 6eabcb7 (gate: 1528 backend passed, 14 skipped; 623 front-end passed), split in three. W23b-1: review 400s, 401s and 403s carry ErrorResponse (a 400 never echoes the batch; active when DEBUG is off), `import neurostore` no longer loads the ingester, review bodies are capped at 2 MiB before they are read (413; the import route keeps its own 200 MB cap), review-import requires --user-id, a re-import of the same review wrapper is skipped (D65: a review wrapper's digest covers record plus wrapper, a pipeline or unreviewed wrapper's covers the record), client_op_id allows 128 characters and unlink refuses index; the pyarty pin moves to main d63f772. W23b-2: fulltexts.tier is dropped and review_sources.judgeable_keys is stored at import; the pointer ranks sources by a preference kept in code (D73: publisher XML, then ace, then pdf; newest within a preference; the smaller id on a tie),; list_sources reads only the stored keys, so the 20 largest papers went from 817 ms and 13.45 MB to 7.4 ms and 1.38 MB of decode and walk (N10 met; DB time not measured); make-fixtures refuses a header without schema_version or article_id; export fails without article_id (D38, no fallback; the single and bulk routes both answer 422); the docs wording. Reviews: W23b-1 structure 0/3/8/1, tests 0/5/10/3; W23b-2 structure 0/1/2/2, tests 0/5/4/2; all fixed on Haiku, every listed mutant killed. W23b-1's fix round raises the cap to 8 MiB, so the schema's largest batch (500 ops with 10,000-character notes) fits; review-only 401 bodies; one 400 shape in both DEBUG modes. W23b-3: the main dev server proxies /review/ (http and HMR websocket) to the review dev server; store/review-frontend/README.md says how to run both. Item (20) follows SS5 | several |
| W24 Answers to the user's #1840 review: drop `fulltexts.length` (never read) and `review_sources.origin` (derived: pipeline_run exactly when both pipeline_config_id and run_id are set, otherwise upload; a run_id-only import stays upload); rename the export's `_source/` to `unreviewed/`; bump study_schema to c60f05f (main after SS3; ada6c38 lacks the edit verdict) and read references and declared keys from `study_schema.jsonschema.references()` and `unique_keys()`, deleting references.json and its generator; DECLARED_KEYS stays, derived from x-unique-keys. The three questions it raised (fulltexts.tier, pipeline coordinate revisions, schemas from the backend) are under Open questions | committed in 07c60596 with spec 7b9dfa7 on #110: fulltexts.length and review_sources.origin are dropped (derived: pipeline_run exactly when both pipeline_config_id and run_id are set); the export uses unreviewed/; study_schema is at c60f05f and references and keys come from its x-reference and x-unique-keys (references.json, its generator and check_manifest deleted); the front end reads references from its synced extraction schema; the full-text source springer is tier 1. D68 percent: `total` is the source's judgeable targets (each extracted slot plus each coordinate analysis; entities excluded) and each review's `reviewed` counts its judged keys within that set. Reviews: structure 0/0/4/2, tests 0/1/4/3, fixed on Haiku. Gate: 1434 backend passed, 14 skipped; 615 front-end passed. | several |
| W25 Schemas from the backend (D75): an endpoint serving study_schema's extraction-record and coordinate-parse JSON Schemas from the pinned package, with their commit; the front end fetches them at load instead of src/contract copies; one test copy under src/test/golden/schemas/ is kept equal to the endpoint by a backend golden test (no build-time types come from these schemas) | committed in 96ded9d9 with spec 579c737: built on Opus, structure review 0/1/5/2, fixed on Haiku (one memo rule for every value derived from a schema); 101 backend and 624 front-end tests pass. ETag is a sha256 of the body, Cache-Control `private, no-cache` (one 304 per reload, never a stale schema after a pin moves). Both schemas load in parallel with the bundle (about 12 KB gzipped; 186 KB of JSON left the JS bundle) | W24 |
| W26 Pipeline coordinate revisions (D74): a source from a pipeline run stores the pipeline's coordinate revision; the review starts from it, with per-analysis authorship (model or reviewer) shown in the coordinates step (not kept in export: `review/app/exports.py` has a TODO(W26) until study_schema has a slot) | committed in 423f3d3c with spec 39f83fe: built on Opus; reviews structure 0/2/9/3 and tests (read-only) 0/3/7/1; fixed on Opus. review-import-run and POST /review/imports/pipeline (lead only); a revised source keeps the original parse plus the pipeline chain folded into one revision (core coordinates.from_chain; each original keeps the reason of the last revision that changed it); the review starts there and the diff compares against it; the ingester accepts a revision of the original whose inputs name the current parse as read (D89), so the export round-trips through ingest_upload; stored-parse lookups in neurostore/stored_parses.py; PARSE_PIPELINE in models/data.py; one front-end verdict derivation (model/coordinateDiff.ts); authorship chip (model/authorship.ts). A chain-0 record equal to a file-loaded one is skipped as that source. Open: authorship isn't exported (no study_schema slot); a refused revision upload writes its parse row before the refusal, and only the request's rollback removes it | W23a, W6b |
| W27 One migration for the review tables: the branch is undeployed, so c5d8e2f4a6b1 creates the review tables and fulltexts in their final shape (no length, origin or tier; judgeable_keys from the start), replacing the follow-up migrations b4e1f7a9c2d6 and e8a2c6d4f1b9, their backfills and the frozen schema snapshot; a test compares the migrated tables with the models | done; schema changes before merge edit c5d8e2f4a6b1 in place | W23b |
| W28 Undo and redo within a session (R20): the ops response carries each stored op's inverse; a session stack undoes one user intent at a time with Ctrl+Z and redoes with Ctrl+Shift+Z | committed in 59540012 with spec 4f1ca4d: built on Opus ($7.04); reviews structure 0/2/5/2 and tests 0/4/7/2 (16 of 33 mutants survived); three fix rounds (Haiku twice, then Sonnet; $1.82); all 19 mutants of the final check killed; 371 targeted backend and 692 front-end tests pass. Accept and reject are undoable (a verdict's inverse restores the provenance entry and a coordinate analysis's reason); recorded golden undo rounds keep the test server's inverses equal to the backend's | W25 |
| W29 Text, outline and command palette (W30 merged in): clicking a highlight focuses its item (listing them when a span supports several), a show-all-evidence toggle (R2), the R24 toggle button with non-coordinate analyses counted separately and index.visible following it, outline status badges with unreviewed, changed, noted and doubtful filters (R11, R23), and Ctrl+K searching entities, slots, values and the paper text, a result focusing its item and scrolling the text (R11) | committed in de8fc8e7: built on Haiku ($0.16), structure review 0/3/4/2, fixed on Haiku ($0.04); 726 front-end tests pass. Show all evidence is Shift+V. Relationships have no evidence spans, so a highlight click or a palette result reaches slots and entities only. Clicks on highlights are tested in jsdom with a stubbed caretRangeFromPoint; a real-browser check is still due | W28 |
| W31 Guided steps 2–5 (R10): analysis cards; entities ordered by how many analyses use them, with their links; leftovers with keep, link, merge and delete; the relationship matrix; keys between steps; setting a paper aside with a reason | committed in 3e68b099 with spec bc39928: built on Opus ($13.86); reviews structure 0/2/6/2 and tests 0/6/11/4 (a merge left hidden analyses' links dangling; fixed); fixed on Sonnet ($2.21), every listed mutant killed; gate 1597 backend passed, 14 skipped; 783 front-end passed | W29 |
| W32 Diff against the original (R14) and the submit summary: the original rebuilt from the bundle, each item same, changed or one-sided, two columns in the inspector, both span sets in the text, the D key; submit lists changes, open notes and unreviewed items | committed in d969de2e: built on Opus ($10.94); reviews structure 0/2/6/2 and tests 3/9/12/3 (38 of 58 mutants survived); fixed on Sonnet ($5.16), all 72 mutants killed; a backend-built golden bundle with record and coordinate edits checks the front end's diff against the export's verdicts; 185 targeted backend and 870 front-end tests pass. J/K follow what is shown, as the summary does | W31 |
| W33 Assignment and edit history (W34 merged in): assign, release and (lead only) reassign through ReviewAssignment, the assignee in the paper list and a "mine" filter (R21); last edit time and how much changed per reviewer, in the list and inside the paper, and who made each change on the provenance badges (R22) | built on Haiku, structure review 0/3/4/3, fix round running; small unit | W25 |
| W35 Stable entity ids (D64, W23 item 20): bump study_schema to 8e15224; on review import an entity's stable_id is the StudyEntity id its run's ExtractionEntityLink points to, else a minted lowercase UUID; create_entity mints one server-side; export carries it; ingest links an entity carrying stable_id to that StudyEntity directly instead of by identity hash, so a rename no longer splits its claims | committed in 2d51a0ba: built on Opus; reviews structure 0/3/7/3 and tests with mutants (62 run, 18 survived; two mislinks: a file import borrowing a run's ids for a different record, and links read from another run's config); fixed on Opus, every non-equivalent survivor killed. study_entities.stable_id (f2b4d6e8a0c3, one-transaction backfill); import mints in _build_source; the server always mints for entity-adding ops (core/stable_ids.py Guard; ENTITY_ADDING_OPS); export carries ids; the ingester links by stable_id before hash (_match_level). A renamed entity keeps its old hash (option a; answered 2026-10-17: D90). 1053 targeted backend and 1070 front-end tests pass | SS5, W26 |
| W36 Backend layering (D86): review/core and review/app, typed errors mapped in one place, the validator passed in; also one error shape and one path prefix, commits through `_commit`, a repeated client_op_id refused with 422 (review minors 1–3, 6) | built on Opus; reviews structure 0/2/7/2 and tests 0/1/4/2 (61 mutants); fixed on Sonnet: path constants in the leaf neurostore/paths.py, LayoutError is an Unprocessable so one handler maps every review error, the layering test resolves relative imports and parent __init__s, [A, A] with A stored is a 422; review/schema/ stays put (the front end and spec read it by path); the import 422's detail now names the problems; I1, I3, I5 and I11 are equivalent mutants (no entity list has a length keyword; a test fails if one appears); tests/review 394 s to 243 s; committed in 614a4c58; gate 1648 passed, 14 skipped (the last full run until every unit is done) | W33 |
| W37 Store split (D86): session store and view store, panels built in the UI, no store↔actions import cycle; pure layout and the schema walk move into model/ (review minor 9) | committed in 3ba2174c: built on Opus; reviews structure 0/3/5/5 and tests 0/1/4/1 (28 store and 8 layering mutants); fixed on Opus: the session index is canonical (doubt, then record position), and the view derives the held slot order, the hidden filter and the focused spans (viewSelectors.ts); the one crossing left is the session's published confirm/rebase result; ReviewState and reviewState() are gone; the panels' lists recompute on document changes (a bug since W31); guided and steps moved to model/; a layering test over store/, model/ and api/; 961 front-end tests pass; whole diff about 64 to 73 ms (budget 100). Open: a local rename's display name lags until the index rebuilds | W36 |
| W38 Hardening: drop the whole-table op aggregate (op_count is last_seq; a last_edit_at column written in post_ops, checked with EXPLAIN); stream bulk export; cap the import body before parsing plus nginx `client_max_body_size`; indexes on base_studies.fulltext_id and review_assignments.assigned_by_id; a CHECK on fulltexts.source (review M4, M6, minors 4, 5) | committed in 845259dc: built on Opus; reviews structure 0/3/6/2 and tests (read-only) 0/1/7/2; fixed on Sonnet. op_count is last_seq and reviews.last_edit_at is set in post_ops, so the paper list never reads review_ops (EXPLAIN on 200 sources and 50k ops: cost 3162 to 12, 18-22 ms to 0.17 ms). Bulk export streams (review/app/zip_stream.py; under 4 MiB while sending against about 21 MB before), with cleanup in one finally. The 200 MiB import cap is in the body-limit middleware, before the route reads, and in its own nginx location (test_nginx.py guards drift; an include was rejected because compose mounts nginx.conf as one file). Indexes on base_studies.fulltext_id (d4b7e1f9a3c2, CONCURRENTLY) and review_assignments.assigned_by_id; CHECK ck_fulltexts_source; the dead except in _note_slot_change is gone. 462 targeted tests pass | W36 |
| W39 Contracts and CI (review M1, B3, minors 7, 8): required fields in the spec and every API type generated; JSON Schemas referenced by published URL, not repo path; a CI job for store/review-frontend; timing tests marked and run apart; one documented golden target | committed in 552fa828 with spec 9f34edf: built on Opus; reviews structure 0/2/6/2 and tests (read-only) 0/1/6/4; fixed on Sonnet. Every API type is generated from the spec (required lists moved into it; gen-types patches nothing and emits BATCH_MIN_OPS/BATCH_MAX_OPS for opClient); the spec points at the served review-bundle and review-ops contracts (GET /api/review/schemas/{name}) instead of repo paths, and leaves the batch bounds to them, so an empty or oversized batch is a 422 from the core; check:types fails on stale or untracked generated files; a review_frontend CI job; timing tests run apart (npm run test:perf; backend --performance, the house option), with their functional checks kept in the default suites; one documented golden command. Follow-ups: the served review-bundle's relative $ref; the test server has no model of the core's batch-size 422s | W37 |
| W40 Offline queue (D87) | committed in ff80b769: built on Opus; reviews structure 0/3/8/4 and tests 0/4/7/3 with mutants (61 run, 15 survived, two of them losing edits: a blocked restore kept stale evidence ops, and an edit made in the last 250 ms before close was never kept); fixed on Opus. Pending ops, groups and intents live in IndexedDB per review (store/deviceQueue.ts), written at most every 250 ms and at once on hide or close; restore is one pure replay in store/keptOps.ts shared with the 409 rebase; one edit guard (whileEditable) covers every mutator; a Web Lock gives one tab the review and another opens read-only, browsable, with edit controls disabled and edit panels unopenable; base_last_seq dropped; 1010 front-end tests pass. Open: undo history isn't kept across a reload; focus after a reload doesn't follow an entity whose create was kept before its mint | W37 |
| W41 Scrollbar ticks and jump pulse (R2), and moving a span by its drag handles (R3) (D88) | committed in 5185464e: built on Opus; reviews structure 0/2/6/2 and tests (read-only) 1/2/5/1; fixed on Opus. Scrollbar ticks (text/SpanTicks.tsx), a 600 ms jump pulse (rv-pulse; none under reduced motion), drag handles snapping by word (text/SpanHandles.tsx, snap.ts withEdge), and evidence removal (R3's missing remove); a move or remove is one set_evidence edit built from a replace_span intent (keptOps.evidenceFor), refused when another tab took the span away; keys , . < > and Backspace (Alt+arrows rejected: browser Back/Forward); the W37 rename lag fixed; 1059 front-end tests pass. Open: focus leaving a span mid-drag leaves the rv-moving preview until the next pointer event | W37 |
| W42 Docs (D85): DESIGN.md, the ADRs and CONTEXT.md in the repo; the PRD to the wiki | not started; last, before the final pass | all |
| W43 Coordinate analyses a reviewer can edit and find (UX study 2026-10-17, A1, A2, B1–B6): an Edit analysis action (name, coordinate space, role; Relabel becomes Change role) from the card, the inspector and a key; the card links to the record Analysis entity that names it, and a rename of one offers the other in the same intent; a text analysis with no spans finds its sentence (its coordinate_sets[] evidence, then the naming entity's spans, then the point's x/y/z in the text) and its card sits beside that paragraph, or says the sentence is unknown; toolbar actions that don't apply to the focus are disabled with a reason; a new text analysis from a selection; the space on the card; focus scrolls into view; the non-coordinate toggle explained. From the user's feedback (review-work/feedback.md): starting the Coordinates step, or focusing an analysis, scrolls the text to that analysis's table or sentence, never the top of the paper; Add analysis shows what it made (the new card opens, focused); points are edited in a spreadsheet grid of all the analysis's points (x, y, z, value, cluster size…; paste, fill, add and delete rows) like compose's CBMA points editor (Handsontable 18, `EditStudyAnalysisCBMAPoints`), each committed edit or paste one `edit_points` op and one undo step | committed in d90d053b: built on Opus; reviews structure 0/5/5/2 and tests (read-only) 0/1/15/1; fixed on Opus. Edit analysis form and inline rename; one name across the coordinate analysis and its record Analysis (renamePair, one undo step); a text analysis highlighted from the record's evidence (one span chain); the step scrolls to the analysis; availability with reasons from one table (coordinates/availability.ts); Add an analysis from text or a table, incl. a null whole-brain one (two undo steps until the server takes record values in add). Points: a read-only table that opens into a Handsontable grid on engagement (packages/coordinate-table, hidden not unmounted; rowsDiff, minRows, stretchH for compose's switch); focus settles at 60 ms (no grid 51), first engagement about 255 ms, later about 130 ms. Playwright e2e on the real grid (9 checks, in CI). 1245 front-end tests pass | W26 |
| W44 Review UX pass (UX study 2026-10-17, C1–C7, D1–D2, E1–E2, F1–F3, G1–G4, H1–H2, I1–I3): visible editing (a pencil and double-click on a slot, not only Enter); a group's analysed n shown read-only from the analyses that use it; readable slot labels and entity names (schema titles, else a humanized path; display names, not local ids); a status legend and tooltips; plainer value editor; accept-all per card; lists rendered as values, not JSON; the selection bar names its target slot; move evidence to another slot; notes leave a mark and the outline's Noted filter finds slot notes, with a Save button; one progress count; a first-run hint per step; leftover table cards scroll to the table; a matrix with sticky labels and no meaningless pairs, whose progress can be completed there; a readable refusal banner; Submit confirms with what is left unreviewed, and says it is done; polish (paper list truncation and link affordance, heading markers and ??? in text, the text pane's focus ring). From the user's feedback: the paper list's "Assign me" becomes "Add to my list"; a paper row's highlight covers its assignment control; the lead's picker is labelled "Reviewer assigned" with a placeholder ("e.g. Sam") instead of "Assign <title>" | committed in 37089360: built on Opus; reviews structure 0/4/7/3 and tests (read-only) 0/2/7/1; fixed on Sonnet. Field actions beside the focused field (D97), double-click edit, a Help button and a hint on every control naming its key (MUI Hint for once-mounted controls, native title per focus: 5–8 ms saved); labels from model/labels.ts (items named by label or referenced entity, position only on collision); fields in the schema's order (D96; the served order fixed upstream in study_schema#45, pinned at 2b19144); one step count (review/stepCount.ts, never counting hidden analyses), Next when a step is done; a calmer header; group analysed n; Move to…; note marks; a matrix with sticky labels, leaving out list-item and analysis-to-analysis pairs; Submit confirms when items are unreviewed; Enter no longer fires shortcuts inside dialogs; paper-list wording. 1360 front-end tests, 11 e2e | W43 |
| W45 Adopt study_schema main (D98–D100): bump the pin to #41's merge; identifiers read from their 0.8.0 places (header.neurostore_base_study_id, header.identifiers with publication_status) in find_base_study, the review import and the ingester (0.8.0 only); fulltexts keep text_copy; schema goldens and generated types regenerated; the Astra 100 upgraded by a one-off review-work script and re-imported into review_dev; preprint ids as a matching fallback, with the version of record preferred for both matching and the base study's fulltext (D101) | committed in 9d8fc859: built on Opus; reviews structure 0/2/6/4 and tests (read-only) 0/2/4/1; fixed on Sonnet. Pin b314eb3 (#41); identifiers from their 0.8.0 places; searched_identifiers (neurostore id, VoR ids, then each preprint DOI, preprint pmid, pmcid; oldest within a step); only VoR ids create or lock a base study (D102); the ingester and import refuse a header not at the pinned version (SCHEMA_VERSION); fulltexts.text_copy (a3c5e7f9b1d4, a new revision since dev has c5d8e2f4a6b1); pointer ranks COPY_VERSIONS (vor, unstated, am, submitted) before source; a reused text keeps the first copy; exports include every text; the app bar names the copy. Astra 100 upgraded outside the repo (review-work/astra100-0.8; route pmc, licence assumed all-rights-reserved) and imported into a fresh review_dev08 (the delete that would clear review_dev was refused by the permission check). 1083 targeted backend and 1256 front-end tests pass | W43 |
| SS1–SS4 study_schema PRs, one at a time (the user, 2026-10-15): SS1 exports foreign keys into the JSON Schema (`x-reference: <Target>` on each reference property, plus a `references(name)` helper), so neurostore drops references.json; SS2 exports declared keys; SS3 adds the edit verdict; SS4 ships the LinkML file with a path constant; SS5 adds the optional stable-id slot (D64) | SS1 merged as neurostuff/study_schema#34 (03ea08e). SS2 open as neurostuff/study_schema#35 (declared keys as x-unique-keys): reviewed for structure (0/1/3/2) and tests (0/2/2/1), fixed on Haiku, all 9 mutants killed. SS2 merged (ada6c38). SS3 open as neurostuff/study_schema#36 (edit verdict; check_revision refuses no, several or self replacements): reviewed (structure 0/0/6/2, tests 0/2/2/2), fixed, all 6 mutants killed. SS3 merged (c60f05f). SS4 open as neurostuff/study_schema#37: the LinkML moves to src/study_schema/linkml/ with path constants; pondie's generator must write there. SS4 merged (aafea02). SS5 merged as neurostuff/study_schema#39 (8e15224): an optional lowercase-UUID `stable_id` on all 18 extraction entities, declared in extraction-deviations.yaml's required_additions; 132 tests pass, and current pondie (d722f69) generates the same `stable_id` attributes (main's existing drift in three files is unchanged). neurostore's use of it is W35 | study_schema |

**How each unit is built and reviewed.** One implementer agent builds a unit test-first. Up to four read-only reviewers then check it, and only the reviews that apply to the change run. The agents live in the neurostore checkout's `.claude/agents/`, which is local and not committed.

| Agent | Job | Covers |
| --- | --- | --- |
| `tdd-implementer` | one acceptance criterion at a time: a failing test through the public interface (red for the right reason), then the least code to pass (green), then refactor. Reasoning goes in its report for this doc, not in comments | building |
| `review-structure` | duplication, modularity, names and control flow, concision, fit with the surrounding code | your factor 1 |
| `review-docs` | reasoning and history go in this doc; comments, docstrings and schema descriptions hold only what a reader needs. Lists what this doc should gain | factor 2 |
| `review-performance` | first decides whether the change is on a measured path. If it is, static checks, then benchmarks or profiles at Astra-100 size against N1–N4 | factor 3 |
| `review-tests` | maps each criterion to its test, mutation-checks that the tests fail when the feature breaks, and rules on whether integration tests are needed | factors 4 and 5 |

| A change that… | Gets |
| --- | --- |
| touches any code | `review-structure`, `review-tests` |
| adds or edits comments, docstrings, schema or API descriptions, or makes a design decision | + `review-docs` |
| touches op application, materialization, validation, bundle loading, text rendering or highlighting, queries, or a migration on a large table | + `review-performance` |
| crosses a boundary (route and auth, migration and models, import and export, front end and bundle) | `review-tests` must name or confirm the integration test |

Every reviewer labels each finding blocker, major, minor or nit, and ends with a tally. The implementer fixes findings before a unit is committed, and the decisions it reports land in the table below.

**Running agents on the laptop.** The laptop has 23 GB of RAM, shared with VS Code and Chrome.
- At most two agents that start containers run at once, and only one of them may use `store_test_db`.
- Containers are short `docker compose run --rm` runs; no long-lived containers.
- Reviewers that only read run alongside.
- The compose service mounts the worktree at `/store`, so mutation runs copy the package to `/tmp` inside the container.
- `MIGRATIONS_DIR` is hard-coded to `/migrations`, so a mutated migration in a copy is applied only if that copy's config is rewritten.

**Which model builds which unit.** Each unit is rated for difficulty before it is handed out. It goes to the cheapest model and thinking level expected to finish it, and a blinded review plus one fix round catch the rest. Reviewers run on Opus 5.5 at high effort, so their findings measure the work, not the reviewer.

| Difficulty | What it looks like | Model and effort | Example |
| --- | --- | --- | --- |
| D1 mechanical | the spec names the interface and every case; one file; no judgement about design | Haiku 5.5, medium | fixture scripts, a generated manifest, lookup tables, review fix rounds |
| D2 moderate | one module against a contract, a few edge cases to find, conventions to follow | Haiku 5.5, medium, then a blinded Opus review and one fix round (E5) | the layout reader and writer, a migration, R24's hidden set |
| D3 hard | several invariants at once, cross-module semantics, performance targets | Opus 5.5, high, for the build; its fix rounds on Haiku 5.5, medium (E11) | op application and provenance, coordinate revisions, the highlight layer |

**How a unit is measured.**
- **Cost** is in dollars, from per-call usage in each agent's transcript: cache writes, cache reads and fresh input at list prices. Output tokens are estimated from message length, because transcripts log only the first streamed chunk.
- **List prices** per million tokens, input / output: Opus 5.5 $4 / $20, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 / $0.50.
- **Reviewer findings** are counted by severity, and weighted 8, 4, 1 and 0.25 for blocker, major, minor and nit.
- **For E5 only:** a hidden oracle test suite the implementers never saw.
- **What decides** is the cost per finished unit, fix rounds included.

**Process experiments.**

| # | Tried | Result | Keep? |
| --- | --- | --- | --- |
| E1 | Launching a custom agent type (`review-docs`) written during the session | refused: only built-in types exist until the next session starts | no. Launch `general-purpose` told to follow the agent file; the custom types load in later sessions |
| E2 | That fallback for a read-only reviewer | works, but the file's tool allowlist no longer applies, so read-only is only an instruction | yes, with "do not edit" repeated in the prompt and the worktree checked after each review |
| E3 | Three implementers at once in one worktree, each owning its own files, only one running database tests | overtaken by E7 | — |
| E4 | A reviewer loading an existing skill (`pruning`) instead of restating it | works: the skill's rule to check prose against the code found two factually wrong schema descriptions | yes. Keep agent files short and point them at skills |
| E5 | The same D2 unit (the layout reader and writer, one spec, one hidden 15-test oracle) built by Opus high, Sonnet medium and Haiku medium in separate worktrees, then reviewed the same way | all three passed 15/15. After one fix round Opus led on quality (5 weighted findings), and Haiku came close (7.5) at 1/42 of the cost ($0.08 against $3.38) | yes: D1 and D2 go to Haiku with a required review and fix round; D3 stays on Opus until measured |
| E6 | One blinded reviewer grading all three versions side by side (labelled A, B, C), instead of a separate review per version | the separate reviews were noisy: two rated the same duplication a nit and a major. The side-by-side review held one standard, for $0.67–1.29 covering all three | yes, whenever versions are compared |
| E7 | Nine background agents at once, each starting its own Docker test containers | the laptop ran out of RAM and VS Code crashed. The session process from before the crash kept the agents and containers running | no. See "Running agents on the laptop" |
| E8 | Where agent cost goes, from per-call usage in each agent's transcript | starting an agent costs $0.02–0.10. Re-reading the agent's accumulated context is 22–54% of its cost, more the longer it runs | yes: a fresh agent per unit, resumed only for that unit's fix rounds |
| E9 | Haiku doing fix rounds on code it did not write (the Opus layout version, W5, the review core cleanup) | each round cost $0.03–0.05. Every change that altered behaviour was shown failing first. One latent bug was spotted by reading (`inverse` on an absent slot) | yes |
| E10 | One Opus agent for the front end's whole fix round (10 items, 29 mutants) | worked: every mutant killed and the golden ops accepted. But it cost $11.87, the most of any unit, with 110 tool calls and its context growing to 286k tokens. The slice itself was built for $4.27 | split a large fix round into 2–3 agents by area (model and store, text pane, inspector and keyboard) so that no context passes about 100k |
| E11 | Haiku on a D3 fix round: the W12 front end's code fixes (D43–D47, the retry policy, the save state machine, a two-tab merge), on code Opus wrote | done: all eight items, each behaviour change shown failing first, 159 tests, typecheck, lint and build clean. $0.21 for 91 calls, against $11.87 for the comparable Opus round in E10 (about 1/57) | yes: review fix rounds go to Haiku at every difficulty level; the build of a D3 unit stays on Opus, and the reviews catch what the fix round misses |
| E12 | What do reviews cost against the build on a hard (D3) unit? | W13: build $26.58 (Opus, two parts in parallel); reviews $25.94 (structure $1.81, docs $0.26 on Sonnet, tests $8.06, performance $15.81); Haiku fix rounds $1.13. Total $53.65. The performance review was the dearest single agent, and it found the two blockers no other review saw (wrong offsets beside cards, 44 s batches); a later one should be told to stop at a measured cost, since it ran 2 h before being asked to wrap up | keep the performance review on units it is triggered for, but cap it: brief it with the targets to measure and a stop point |

**E5 results.**

| Model | Build | Fix round | Total | Weighted findings, before → after the fix | Mutants surviving of 26, before → after | Blinded score /10, before → after |
| --- | --- | --- | --- | --- | --- | --- |
| Opus 5.5, high | $2.07 | $1.31 | $3.38 | 20 → 5 | 4 → 0 | 8 → 8 |
| Sonnet 5.5, medium | $0.55 | $0.36 | $0.91 | 15.5 → 11.5 | 1 → 0 | 7 → 5 |
| Haiku 5.5, medium | $0.04 | $0.04 | $0.08 | 30.5 → 7.5 | 8 → 0 | 5 → 7 |

- **Review cost:** the four blinded reviews cost $3.82 in all, about $1.27 per version. Review is now most of the cost of a Haiku unit.
- **What the scores mean:** before the fix, a score means "mergeable after one small round"; after it, "merge as is".
- **Sonnet's fixes:** Sonnet started with the fewest findings, but its fixes added generality nothing needs, such as extracting zips to disk.
- **Sample size:** this is one unit, so the rubric gets re-checked on the next D2 unit.

**One long-running agent or fresh ones (E8).**
- **Why one agent doing unit after unit costs more:** each call re-reads the agent's whole context. The longest agents (Opus, 58–67 calls, ending at 175–182k tokens) spent over half their cost doing that. One agent doing unit after unit would add about $1.30 per earlier unit on Opus.
- **What a fresh agent costs:** $0.02–0.10 to start, plus a one-time read of the 20–40k tokens of code it needs.
- **A long-lived reviewer:** it pays to rewrite its context after an hour idle, and it anchors on its earlier verdicts.
- **So:**
  - each unit gets a fresh implementer, resumed for its fix rounds and then retired;
  - units that touch the same files may share one implementer while its context stays under about 100k tokens;
  - reviewers are fresh each time, from the lean custom agents, which start at 8k tokens of context against 35k for a general-purpose agent.

**Layout base.** The Opus version went onto `feat/review-app` after one more fix round, done by Haiku for $0.045. That round:
- guards `text_path` against `..` and absolute paths;
- gives problems one label scheme;
- allows a single top folder only for zips.

**Op semantics as built (review core).** The reviewer-facing rules, so the code holds none of the reasoning.

| Op | `before` / `after` in the stored op | Effect |
| --- | --- | --- |
| set_value | the slot's wrapper before and after | writes extraction_status, value, value_source and unreported_reason as a group. `not_reported` drops the value and sets the evidence to not_applicable. `extracted` with absent or not_applicable evidence sets it to not_found. Other wrapper fields are kept. Setting an absent slot creates it |
| set_evidence | the evidence before and after | span text is filled from the paper. On an entity or relationship, the evidence goes to the review's annotations. `{"status": "not_applicable"}` there clears the annotation |
| create_entity | null / `{parent, list, entity}` | appends to the list. A missing local_id is minted as `rv_` + sha256(client_op_id)[:12], with `_2`, `_3` on collision |
| delete_entity | `{parent, list, index, entity}` / `{references}` | removes the entity and every descendant. References to them stay in the record and are listed in `after.references` |
| link / unlink | the slot's value before and after | link on a single-valued slot replaces the target. Unlinking the last reference removes the attribute rather than leaving `[]`. Both also mark `slot:<entity>:<path>` as edited |
| verdict | the provenance entries | accept never downgrades edited or added to verified |
| coordinate | what the op removed and inserted: `{analyses: [{index, analysis}], reasons: {key: reason or null}, entities: [{index, entity}]}`, each side listing only what the other lacks, at its index in that side's list, and only changed reasons; a split's `after` adds the `links` left on its first part, a merge's the `references` left dangling | Provenance: accept → verified, relabel → edited, omit → removed, add → added; an edit, split or merge marks the replaced keys edited and the new keys added (edited when the key is an original's). The record's Analysis entities follow (D58): created ones added, deleted ones removed, re-pointed ones' `source_table_analysis` edited. A verdict's reason is the note of the last op that changed it (default "reviewer <action>"); an untouched original gets accept with "not judged by the reviewer". The revision is None while the analyses equal the original's and nothing was judged; otherwise its parse_id is the sha256 of canonical JSON of revision_of, analyses and verdicts, and its header names producer neurostore-review v1 with parsed_paper and coordinate_parse as inputs. A merge concatenates points target first and unions cells, text_spans and derived_from |
| note | null / null | changes no document |

- **Idempotency:** a batch retried after a lost response is applied once, because `(review_id, client_op_id)` is unique.
- **Reference slots:** study_schema's extraction-record JSON Schema marks each reference property with `x-reference: <Target>`. The backend reads them with `study_schema.jsonschema.references("extraction-record")`; the front end reads the same annotations from the schemas it fetches from the backend (D75, D77; `src/contract/references.ts`).
- **Field paths:** review paths use raw local_ids and allow `[#n]` on any list. Ingester claim paths use names and reject unkeyed lists. Promotion will need a mapping between them (question below).

**Decisions made while building**

| # | Decision | Why |
| --- | --- | --- |
| D1 | The prototype (W2) is built in the production stack (Vite, React, TypeScript, MUI with the compose theme) at `store/review-frontend/`. It reads static bundles in the exact shape the bundle endpoint will return | the text pane, inspector and guided order are then built once, not twice, and the reviewer test still happens before the backend is wired (confirmed by comment) |
| D2 | Paper text used by the prototype's fixtures stays outside git | the articles are copyrighted; only synthetic text is committed, for tests |
| D3 | An op addresses a slot by its entity's `local_id` plus a field path (`effect.statistic`, `groups[group=grp_x].n`). The client sends a positional selector (`groups[#0].n`) on every list; the server also accepts key selectors (`groups[group=grp_x].n`) | ops can be mapped to `FieldClaim.field_path` for promotion, and lists the truth layer rejects (sex distributions and others) stay editable. Review paths use raw local_ids where claim paths use names (new question below) |
| D4 | Undo appends the inverse op; the log is never rewritten | keeps N5 (every write attributable) true for undone work too |
| D5 | Assignment (R21) is per paper (base study), not per loaded extraction | a reviewer takes a paper; which extraction they review is chosen inside it |
| D6 | The fulltexts backfill from `pubget_fulltext` and `ace_fulltext` is a CLI command run after deploy, not part of the migration. **Not built; tracked in neurostuff/neurostore#1844 (see Migration under Full text).** | about 64k base studies of text would make the migration slow and the deploy risky |
| D7 | Which slots are references comes from study_schema's `x-reference` annotations in the extraction-record JSON Schema (41 slots), read through `references()` in the backend and the synced schema in the front end. Superseded the generated `references.json` manifest in W24 | the JSON Schema used to show references as plain strings; study_schema#34 exports the foreign keys |
| D8 | Compose's theme options are copied once into a new shared package, `packages/neurosynth-theme`, which /review imports; compose switches to it in W9 | compose is edited once, and /review never holds its own copy of the palette |
| D9 | The bundle (what the app loads for one paper) has its own JSON Schema beside the op schema, and the front end generates its types from both | one contract for both sides; a field added on one side fails the other's type check |
| D10 | Obsolete since W13a (D54–D57 define these ops). Until the coordinates editor defined them, split, merge, add and edit_points ops are refused with a clear error rather than stored unapplied. A target key is the target's kind then its fields (`coordinate_analysis:<key>`) | an op stored but not applied would make the log and the materialized documents disagree; one key rule for every kind fixes the coordinate key mismatch the docs review found |
| D11 | `fulltexts` is unique per (base study, sha256), and a review source reaches its base study only through its fulltext. `Fulltext` lives in `models/fulltext.py`, and `BaseStudy` declares `fulltext_id` itself | duplicate base studies of one paper must each be able to store the text, and two paths to the base study could disagree |
| D12 | `BaseStudy.fulltext` is `lazy="raise"` and view-only. Listeners on insert, update and delete are the only writer of `fulltext_id` | a forgotten eager load fails loudly instead of reading as "no text", and listings never read text |
| D13 | Deleting a base study that has a review source is refused (RESTRICT). Its fulltexts, its assignments and, with a review, its ops cascade | reviews are human work that must not vanish with a paper. The DELETE route answers 409 with `under_review`, and there is no admin force |
| D14 | Role checks are memoized per user per request only, never on the User object | a probe showed that a role granted on a cached user stayed invisible, and /review grants and revokes the role |
| D15 | A layout's `text_path` must be relative with no `..`; `read_paper` refuses it otherwise | layouts are uploaded by users, and the schema does not restrict the field |
| D16 | W5 got no performance review | listings cannot read text (D12, tested), and the pointer listener runs one query per text written, so nothing grows with the number of papers |
| D17 | Undoing a `set_value` on a slot that was absent leaves it `not_reported` (fixed: it used to raise TypeError). Undoing one on a `not_reported` slot restores it exactly | the inverse cannot delete a slot the record schema may require |
| D18 | Helpers shared by ingest, the review core and the layout reader live in `neurostore/study_schema_tools.py`, which does not import the database: cached schema validation, the content key, canonical JSON and its hash, class resolution, the ExtractedValue value, and the CHILD_LISTS walk (`entity_lists`). The ingester's leaf walk and review's reference walk stay separate | three reviews found these copied two or three times, already drifting. The two walks collect different things and treat lists differently, so a shared walker would need several callbacks |
| D19 | create_entity and link take an optional `index` (appended when absent), and the inverses of delete_entity and of unlinking a list item pass the recorded position | an undo has to restore the record exactly. Without a position, undoing the deletion of a group that was not last put it back at the end (blocker found by the tests review) |
| D20 | A `set_evidence` op carries each set's `source` and the evidence's `unlocated_quotes` (which study_schema puts on Evidence, not on a set), the backend keeps them, and an undo restores them. A set the reviewer adds leaves `source` absent; an explicit null stays null. Bundle annotations get their own schema, because their spans carry `text` | adding one span used to strip machine provenance from every set on the slot, and that provenance is training data. The golden bundle test found that annotations could not validate before |
| D21 | A slot's status is shown as a shape plus a short text label, never colour alone. Status colours pass 3:1 on white (WCAG 2.1 1.4.11), using darker shades where the palette's own fail. Orange is kept for "span being added" | N6. Error, warning, secondary, success and grey all measured 1.8–2.8:1 on white |
| D22 | Evidence can be added only to a slot whose extraction_status is extracted. The backend refuses `present` evidence on any other slot, and the selection bar says "set a value first" | evidence for a value the record says is not reported would leave the slot self-contradictory |
| D23 | The bundle carries the backend's entity index (`entities`: local_id, entity_class, schema_class, parent, list_path), built by `review.entities.index`. The front end's own class map and its LinkML walk are deleted | one rule for what is an entity and its class; the front end's own rule already disagreed (subclass versus entity class) |
| D24 | The front end applies ops through one `applyOp` reducer over the record. The store holds the record and the op log (seeded from `bundle.ops`), with no side maps of edits. A golden file of ops, emitted by the real store on a synthetic bundle, is applied by the backend's `apply_batch` in a pytest, so the two implementations cannot drift | each new op type would otherwise need another side map merged by every reader, and the schema alone cannot tell whether a path resolves |
| D25 | The /review routes go in neurostore-spec (branch `feat/review-api`). ~~With explicit operationIds~~ **(the operationId part is superseded by D69: the spec names no implementation.)** The bundle and op bodies stay JSON Schema 2020-12 files in neurostore (`review/schema/`), the ops validated by the backend at runtime and the bundle checked against its schema by the tests; both generate the front end's types; the OpenAPI 3.0 spec names them but cannot hold them | the spec repo is where routes land (workgraph rule), but OpenAPI 3.0 schemas cannot express the 2020-12 contracts. Moving the whole spec to 3.1 is out of scope (question below) |
| D26 | Posting ops takes `expected_last_seq`: a mismatch answers 409 with the current last_seq. A batch whose client_op_ids are all stored replays as 200 with no change, while a partial overlap is 409. The review row is locked for the write. A replay returns the review's current record, provenance and last_seq, not the documents as they were after the original batch | R20: a retried save after a lost response must not double-apply, and two tabs must not interleave edits silently |
| D27 | A reviewer may read anyone's review but write only their own. Only an admin (lead reviewer) may mark a review `reference`, at most one per source, from in_progress or submitted. Reference is terminal: the owner cannot reopen it and nobody can unmark it | the roles table under Users, roles and access |
| D28 | The op result returns the hidden set beside the record, provenance and annotations | entity and link ops change what is reachable, and the client should not have to refetch the bundle to stay right |
| D29 | At most one `reference` review per source is enforced by a partial unique index (`reviews(source_id) WHERE state = 'reference'`), added to the unreleased W5 migration; the source-row lock stays as the clean 409 path | the tests review showed that dropping the lock let two concurrent marks both succeed; the database is the last guard |
| D30 | /review errors use neurostore's `NeuroStoreException` payload: a new 409 `ConflictError` carries extras (`last_seq`, `under_review`), and a refused batch is a 422 through `abort_unprocessable` with each problem as an error entry | one error shape across the API, which the front end and SDK already parse |
| D31 | A full replay returns 200 with the stored ops whatever the review's state, so a retry after a lost response followed by a submit still succeeds. A shown top-level entity stays shown, and so do its children, when hidden analyses also reach the children: a shown entity's descendants are shown | pins two rules the tests review found unpinned |
| D32 | Import matches each paper to an existing active base study, by `neurostore_base_study_id` and then by doi, pmid or pmcid, and never creates one. A paper with no match fails with its identifiers | creating base studies is the ingester's job; a review needs a paper neurostore already has |
| D33 | Import is per paper: `check_paper`, then a SAVEPOINT. A failure is reported with its reasons and the other papers still load. A known text is reused per (base study, sha256), and a record already loaded is skipped as "already loaded". The text's source comes from `parsed_paper.source`; the tier it once set is gone (superseded by D73). One service function serves the CLI (`neurostore review-import`, for bulk loads such as the Astra 100) and `POST /review/imports/`, which is lead reviewers only and takes a zip of at most 200 MB | R17: a paper that fails is listed with its reasons and not loaded. A bulk load of 100 papers should not stall the single staging worker, hence the CLI |
| D34 | Import refuses positional coordinate keys (`prose#N`, `table#N`) and points to the W21 migration | after W21, import accepts content keys only (Import section) |
| D35 | Import reads each paper on its own: a malformed or unreadable file fails only its paper. Only a source with no `corpus/` tree, or one that is not a directory or zip, fails as a whole | R17. The tests review showed that one malformed `parsed_paper.json` made all 100 papers of a bulk load fail |
| D36 | One read-only `find_base_study` (neurostore/base_studies.py) matches by neurostore_base_study_id, then doi, pmid and pmcid, and creates nothing. Import uses it with active base studies only and falls through when a named id is unknown. The ingester uses it for its identifier loop but keeps its named-id 404, its identifier lock and its create branch | one lookup for both paths; import and ingestion legitimately differ on what to do with no match |
| D37 | Export writes every JSON document as indent=1 JSON (`_dumped`). An unedited export equals the imported documents as JSON, not byte for byte, and the text file is byte-identical. No raw bytes are stored | the user ruled that key order does not matter, so N8 means equal documents. Keeping raw bytes would have doubled the stored size for nothing |
| D38 | A paper's id in an exported layout is its `parsed_paper.header.article_id`, which import requires. There is no fallback to the base study id: an export of a source without one fails with 422 naming the source (W23b-2) | a paper keeps the id it was imported with |
| D39 | Export of one review is a plain layout, with the ops as `review/<id>.ops.jsonl` in seq order. Bulk export writes one layout tree per reviewer under `<user_id>/`, and sources without a review (when asked for) under `unreviewed/` as loaded (named `_source/` before W24) | two reviewers of one paper must not overwrite each other, and the round trip needs the sources as loaded |
| D40 | Withdrawn by D46: an exported record is never touched, and review provenance goes in the wrapper | the user prefers the record left alone |
| D41 | In one layout tree, the first source of a paper takes the paper's id; any later source of the same paper gets `<article_id>~<source_id>`. The manifest records each actual path | import keeps several sources of one paper (a second pipeline run, a re-imported edit), and the structure review found the second silently overwrote the first |
| D42 | For bulk export filters, an empty list means no filter, in the route and in the CLI alike. `include_unreviewed` together with a user or state filter is refused (422, or a CLI usage error) | the two entry points disagreed, and the combination was silently ignored |
| D43 | A backend pytest runs op-endpoint scenarios (fresh batch, full replay, partial replay 409, stale 409 with last_seq, closed 409, 422, set_state transitions) against the real `post_ops` and `set_state`, and writes their request and response pairs to a golden file. The front end's test server must reproduce that file exactly. The in-memory backend moves into the tests; fixture mode keeps only a trivial save | the two-tab test otherwise checked the client against a TypeScript copy of the backend's rules that could drift from the Python without any test failing |
| D44 | A refused batch's 422 names each failing op in a structured field: each error's `context` carries `op_index` and `client_op_id`. The client reads those instead of the message text. A 422 that names no op keeps the ops pending and stops with a failed state | the client parsed `op N:` out of free text, and an unnamed 422 silently dropped every op in the batch |
| D45 | The op client retries only network errors, 5xx and 429, with backoff to 30 s. A 401 (or a token failure) asks the user to sign in again, a 403 shows the role message, a 404 says the review is gone. Each of these stops saving and keeps the ops pending, and `stop()` clears every timer | retrying 401, 403 and 404 forever under "offline" hid the real state, and an unmounted client kept posting |
| D46 | Records stay as extracted or as edited, never annotated. Provenance lives in a wrapper document beside each exported record, `run/provenance/<id>.json`, defined by `review/schema/record-provenance.schema.json`. It names the record path, its source (`{kind: review, review_id, user_id, state}`, or `{kind: source, source_id, origin, run_id}`), the source record it derives from (by sha256), the last edit date and the exporting producer. Reviewer-added evidence sets leave `source` empty in the record; the wrapper and the op log say who added what | the user wants the record left alone, with provenance in a separate schema that can carry the source and more. One open question is whether the wrapper schema belongs in study_schema |
| D47 | The op client keeps each pending evidence edit as an intent: add this span to set k, or start a new set with it. When a stale 409 makes it rebase, it rebuilds the `set_evidence` from the fresh record, so evidence another tab added to the same slot survives. A value edit stays last-writer-wins | the tests review showed two tabs adding evidence to one slot lost one tab's span with no notice |
| D48 | The front end's contract test replays all 21 recorded op-endpoint scenarios through the client. The test server reproduces only the 6 the app's own ops exercise; the other 15 (verdict, link and coordinate ops, provenance, the hidden set, Python message text, owner and role checks) are listed as todo with reasons, not ported to TypeScript | porting the backend's rules into the test server would rebuild the drift D43 removes; the client side is fully pinned |
| D49 | The front end applies `set_value`, `set_evidence`, `verdict` and `note` optimistically, with the core's rules for those ops and its provenance rules, pinned by golden entries both sides check. `create_entity`, `delete_entity`, `link` and `unlink` are applied only by the server: the client sends them at once, shows them pending, and takes the record, provenance, hidden set and entity index from the op result, which now carries `entities` The delete dialog previews the dangling links from the record, labelled as a preview; the server's answer is authoritative | porting delete's dangling references, keyed selectors and class resolution into TypeScript would duplicate the core, the drift D43 removed. Structural edits are rare enough that a round trip is acceptable |
| D50 | Character offsets are Unicode code points everywhere in the contract (study_schema, the bundle and ops). The front end converts them to and from UTF-16 code units at the boundary, when it reads a bundle and when it sends an op | Python indexes code points and the browser indexes UTF-16 units, so any character outside the Basic Multilingual Plane would shift every highlight and span after it |
| D51 | Slot editors are chosen from the extraction-record JSON Schema (served by the backend from its pinned study_schema at `GET /api/review/schemas/{name}`, loaded once at start beside the bundle; the front-end tests use one copy under `src/test/golden/schemas/`, which a backend golden test keeps equal to what the endpoint serves): a closed enum is a select, an open vocabulary a text field with the schema's values offered, and string, number, integer, boolean and lists of them each have their own editor. Status, reason and source sit beside every value. Constraint messages are worded by the app from the schema's keywords, and an empty value is refused in favour of "not reported" | the workgraph rule: a schema change needs no front-end edit |
| D52 | The inspector lists every slot the schema gives the entity's class, including slots absent from the record, so an absent reference slot can be linked. C builds a new entity with the schema's required slots set to not_reported, and on a polymorphic list (acquisitions: MRI, EEG, ...) it first asks which subclass. Accept, Reject and Note also have buttons, for pointer users. The runtime schema copy drops descriptions | W11b's open points: absent slots were unreachable, an empty entity failed validation, the actions were keyboard-only, and the schema added 238 kB to the bundle |
| D53 | The front end resolves a slot's schema class as the backend does: it ports `study_schema_tools.pick` (the subclass whose required keys and properties fit the value) and `is_extracted` (a wrapper has `extraction_status` and `evidence`). The backend writes every slot path of the golden bundle, with its schema class, to a golden file that the front end's schema walk must reproduce. Reference slots use one rule, `record.ts`'s (top level by class, nested by slot name) | the first walk took the first `anyOf` branch, which is only right while no subclasses share a slot name (`Analysis.details` has 8, `Study.acquisitions` 5); pinning it the way D24 and D43 pin ops keeps the two sides from drifting |
| D53a | Amends D53: `pick` honours a subclass's discriminator. A branch is rejected when the value holds a key that the branch fixes to one value (a `const`, or an `enum` of one member: `acquisition_type`, `details_type`) and the value's key differs; and when exactly one branch fixes that key to the value's own value, that branch wins even if required keys are missing (a record under review is often incomplete, and validation reports missing keys separately). Neither side names the discriminator; the rule is generic | the W11b slot-classes walk showed the key-only rule resolving every bare EEG, PET and FNIRS to MRI, and every sparse details object to MassUnivariateDetails, so their slots and editors were wrong |
| D54 | The coordinate revision is held as the reviewer's current set of analyses, each with `derived_from` naming the original analyses it comes from. Every original's verdict is derived from that set, never stored: no replacement means omit; one replacement with the original's own key means accept, or relabel if its role changed; one replacement shared with other originals means merge; otherwise split, with `replaced_by` the replacements' keys. There is one revision of the original parse, so chained edits collapse (a split part edited again still splits the original) | the schema's verdicts are relative to the parse revised; deriving them from the set means a split, a move and a point edit can be combined in any order and the revision still passes the ingester's checks (`_check_verdicts`) |
| D55 | Coordinate op shapes. A coordinate op targets an analysis by its key in the current revision, which is the original key until the analysis changes. `edit_points` replaces the analysis's whole point list (`payload.points`, ParsedPoints), optionally with `name` and `coordinate_space`. `split` takes `payload.parts`, lists of point indices that partition the points, with an optional name each; unnamed parts get the original name with " (part n)" and `name_is_printed: false`. `merge` takes `payload.with`, the other keys, and concatenates their points after the target's. `add` targets the parse (`{kind: "coordinate_parse"}`) with `payload.analysis` lacking a key. The server computes every key with study_schema's `keys.analysis_key`, and the op result carries the materialized revision | whole-list point edits follow the user's whole-list-claim preference; the client never computes keys, so the NFKC and rounding rules exist once |
| D56 | Moving points (M) is one batch of two `edit_points`: the source without the points, the destination with them. Each keeps its own `derived_from`, so claims about the source are not copied to the destination. Removing a point is an `edit_points` without it. A point edit that leaves the key unchanged (a cluster size, a label) keeps the analysis's verdict | a move is a change of content, not a merge; batches are atomic, so a move never half-applies |
| D57 | Coordinate ops are applied by the server only, like structural ops (D49). The front end shows the result's revision. The coordinates step's point editors are generated from the coordinate-parse JSON Schema's ParsedPoint and PointValue, as D51 does for slots. The record follows the revision (D58) | one implementation of the key rule and the verdict derivation; the workgraph rule holds for coordinates too |
| D58 | Amends D57 (the user, 2026-10-15): the extraction record follows the coordinate revision, inside the same coordinate op, so the downloaded record shows the reviewer's analyses. Adding a `result` analysis creates its Analysis entity (minted local_id, name, `source_table_analysis` set to the new key, other required slots not reported, as C does). A key-changing point edit or move re-points every Analysis whose `source_table_analysis` names the old key. A split keeps the Analysis entity on the first part, and copies it for each other part with a minted id and that part's key; links into it stay on the first part and are reported. A merge keeps the target's Analysis entity, re-pointed to the merged key, and deletes the other merged analyses' entities, reporting them and the links they leave dangling (D49). Omit keeps the entity, which becomes non-coordinate and hidden (R24). Each change is part of the op's before/after, so its inverse restores the record too | the user: "when I download the edited record, I want the analyses I made to be reflected in the record"; creating an entity is what every other add does |
| D59 | The inverse of a coordinate op is a server-given `restore` (target `{kind: "coordinate_parse"}`, payload `{remove, insert, reasons, record: {remove, insert}}`: the op's `after` removed, its `before` inserted). Clients never author it. A restore is refused when an analysis or entity it removes has changed since, a local_id it inserts is taken, an inserted key is not the one its name, space and points give, an inserted `derived_from` names a non-original key, or the result would hold two analyses with one key. Accept or relabel on an omitted original brings it back in parse order; omit on it again only updates its reason | an undo must never overwrite later work; a refused restore says what changed instead |
| D60 | The coordinates step in the front end. Analysis cards sit in the text pane after the block they belong to (a table's block, or the paragraph of a text analysis's first span; otherwise at the end), in guided order; the text index skips them, so offsets and highlights are unchanged. A point's evidence is its own text span, else the table row printing its x, y, z. A new analysis takes the table's stated space and the schema's first role. While a coordinate op is pending no other coordinate action is sent, since keys are the server's; when the result lands, focus follows the analysis that replaced the focused one (itself, else the first new analysis sharing its originals, else the one now in its place). A merge takes the selected analyses into the first in guided order. Point fields that record where a point was read (row, column group, text span) are kept as read, not edited | W13b's choices, recorded so the next units build on them |
| D61 | W13 review decisions. A split needs at least two non-empty parts and a merge distinct keys other than its target; both are refused otherwise. Every analysis or point an op carries is validated against coordinate-parse before use, and an invalid one is a 422 naming its path, never a 500. A move is sent through an explicit one-batch emit, not by debounce timing. The links a split leaves on its first part are shown as notices, like a merge's dangling references | the tests review found each accepted, timing-dependent or invisible |
| D62 | Subagents follow audited third-party pattern rules where they fit: Vercel's react-best-practices and composition-patterns, and Supabase's postgres-best-practices, installed outside git in `.claude/skills/` with an INDEX.md of the 93 rules that fit this stack. Briefs name the rule files for their unit; implementers and the structure and performance reviewers read them. The codebase's own idiom and the PRD outrank a rule. The local async-SQLAlchemy, FastAPI, Starlette and uvicorn skill zips were not installed | the user asked for well-accepted, performant patterns; the async SQLAlchemy skills contradict the sync session model the backend uses |
| D63 | The first focus of a coordinate analysis builds a range for each of its points. jsdom builds a range in about 5 ms where headless Chrome takes well under 1 ms, so the jsdom timed test for it guards regressions at 200 ms, and N2's 100 ms is to be checked in a real browser (an E2E timing check, still to build). The timed vitest project runs its files one at a time, and the two whole-screen UI test files allow 15 s per test | the jsdom figure measured jsdom, not the app: the same work took 0.6–2.3 ms for 264 ranges in Chrome |
| D64 | Entities get a stable id minted by neurostore (a UUID, never a hash), the first time an entity appears, and kept as `study_entities.stable_id` on StudyEntity (no EntityClaim exists). Later extractions are matched to existing entities by stable_id, then by identity hash; matching by class, name and evidence overlap, with the reviewer confirming doubtful pairs, is not built. study_schema gains an optional stable-id slot, so exported records carry it and a re-import keeps it. Promotion maps review edits to FieldClaims through it, not through names | the user, 2026-10-15; a local_id is unique only within one record, and a rename or a pipeline re-run would otherwise split an entity's claims |
| D65 | A re-imported review loads as a source of its own even when its record is unchanged: sources deduplicate on the record together with its provenance wrapper (reviewer and review), not on the record alone, so an unedited, reviewed paper keeps who reviewed it | the user, 2026-10-15: otherwise accepting unchanged looks the same as never reviewing |
| D66 | A refused save that names no op blocks saving: the save indicator turns red and a banner lists the pending edits, to discard or download. Three protections keep it rare and clear. (1) Prevent: editors refuse invalid values before an op is emitted (D51), and every structural edit that passes through an invalid middle state (replacing a link, deleting an entity and relinking what pointed at it, swapping or adding entities) goes out as one batch, so the server only checks its end state, the way a move does (D61). (2) Explain: the 422's schema path is translated into the reviewer's terms (the entity's card and slot label, with a link that focuses it), never a raw JSON path. (3) Recover: the banner offers to undo the edits that caused it, not only discard all | the user, 2026-10-15: block, but protect against invalid edits, say clearly what needs fixing, and expect messy middle states while relinking, deleting or adding entities |
| D67 | The delete dialog closes on confirm; links the server finds left dangling arrive as a notice afterwards (as built in W11b) | the user, 2026-10-15 |
| D68 | The paper list shows each reviewer's state and percent reviewed, `reviewed / total` from the source list, or "—" when total is 0. `total` is the source's judgeable targets: each extracted slot (`slot:<entity>:<path>`) and each coordinate analysis, entities excluded. A review's `reviewed` counts its keys in that set that are verified, edited, added or removed, so the percent never passes 100%; its `edited` and `verified` count every provenance key | the user, 2026-10-15; the denominator rule chosen in W24 |
| D69 | The OpenAPI spec names no implementation: no operationId. neurostore maps each operation to its handler with connexion, through MethodResolver or a resolver table in neurostore code, and a test checks that every spec operation resolves at startup | the user's review on neurostore-spec#110, 2026-10-15: the schema is general purpose and not attached to any one codebase |
| D70 | A stored source that no longer validates (for example after a study_schema upgrade) is caught once, when a review starts: `PUT /review/sources/{id}/review` validates its record and parse in full and refuses with 409 `source_invalid`, listing the problems and asking for a re-import. `apply_batch` then relies on a valid starting state (W22) | the W22 tests review: incremental validation would otherwise accept batches on a document whose untouched parts are invalid; one full check per review costs about 0.7 s, not one per save |
| D71 | A source's origin is derived, not stored: `pipeline_run` exactly when it names both a pipeline config and a run, otherwise `upload` (a run_id-only import stays upload). fulltexts.length is dropped | the user's #1840 review; nothing read either column |
| D72 | The full-text source `springer` (Springer Nature Open Access API, publisher JATS) is a publisher-XML source, like pubget and pmc (called tier 1 when this was decided; tiers were dropped by D73) | ns-pond-ingestion-workflow#111 |
| D73 | fulltexts.tier is dropped. The source preference lives in code, not a column: publisher XML (pubget, pmc, europepmc, elsevier, springer) beats ace, which beats pdf. A base study points to its most preferred full text, the newest within a preference, then the smaller id | the user, 2026-10-15: drop the column, and publisher XML still beats a PDF |
| D74 | A source from a pipeline run can carry the pipeline's coordinate revision. The review then starts from that revision instead of the raw parse, and each analysis records who made its current form (model or reviewer) | the user, 2026-10-15 |
| D75 | The backend serves study_schema's JSON Schemas (extraction-record, coordinate-parse) from the pinned package. The front end fetches them instead of keeping synced copies | the user, 2026-10-15 |
| D76 | Export derives each coordinate analysis's verdict from review provenance at write time (W23a): an accept is accept, a reject leaves the original out (omit), and an edited or added analysis keeps its kind (relabel, edit, split, merge, add). The reason is the reviewer's last note on that analysis, else the op's own reason ("reviewer accept", "reviewer reject (<code>)", "reviewer relabel"…). A key-changing point edit with one replacement is `edit`. The stored revision is the core's working state; only the export is the record of the review | the user's "one way to judge" and edit-verdict answers; a note must never be lost |
| D77 | The study_schema schemas are served at `GET /api/review/schemas/{name}` with an ETag and `Cache-Control: private, no-cache`, not `immutable`: the URL carries no version, so a revalidation per reload is the price of never keeping an old schema after the pin moves | W25 |
| D78 | Undo works on the session's own edits, one user intent (one emit or emitBatch) per step. The ops response carries each stored op's inverse; Ctrl+Z sends a step's inverses as one batch, last op first, and redo sends the inverse of that undo (D4: the log is only appended). An undo while the edit is unconfirmed waits for the server. A refused undo drops its whole batch, keeps the step and shows the reason. Accept and reject are undoable too (W28 fix) | R20, D4, D59 |
| D79 | Guided steps 2–5 (W31): an analysis reaches the entities that link to it and, from them, everything outward through reference slots and nesting; step 3 orders entities by how many analyses reach them, then class, then name; leftovers are the entities no analysis reaches, the Study root excluded. A card is done only when its entity is judged. Merging a leftover is one batch (re-point each reference, copy the chosen empty slots, delete), so it undoes as one step. The step is kept in the store, not across a full reload | R10 |
| D80 | A review can be set aside, with a reason (no_usable_text, out_of_scope, no_results, duplicate, or other with a note), only from in_progress, and resumed back to it, which clears the reason. While set aside its ops and submit are refused. A submitted review is reopened before it can be set aside | R10 |
| D81 | The diff against the original (W32): the bundle carries `original {record, entities, hidden}`, the source's record as loaded (about doubling the bundle: 1.1 to 2.1 MB on the largest fixture, inside N1). Items are lined up by local_id, entity and path, and (entity, slot, target); each is same, changed, added, removed or rejected, a verdict reject counting as rejected for record items as for coordinates (D76). The outline's "changed" filter is the diff or provenance. D toggles it, J/K step between changed items, Esc or D leaves; the original's spans are dashed, the review's solid. The coordinates inspector has no two-column diff yet (follow-up) | R14 |
| D82 | Assignment (W33): `PUT`/`DELETE /review/base-studies/{id}/assignments/{user_id}` (a reviewer for themselves, a lead for anyone; idempotent; the assignee must hold admin-reviewer), `GET` for a paper's assignees, `GET /review/reviewers/` for the lead's picker and `GET /review/me` for the caller and whether they lead. The paper list's "Assigned to me" filter is `assigned=me`; `mine` still means reviewed by me. Every reviewer sees assignee names, as with edit history | R21, R22 |
| D83 | (Schema side merged as study_schema#39; neurostore side built in W35: ingest refuses repeated ids (STABLE_ID_REPEATED) or another paper's or class's (STABLE_ID_MISMATCH) on any item; dedupe digests leave stable_ids out.) study_schema's `stable_id` (SS5, D64) is an optional extraction-only slot on every entity, lowercase UUID, declared in extraction-deviations.yaml's required_additions so pondie's generator keeps it. Storage `id` stays the store's own key | the user's D64 |
| D84 | Import from a pipeline run (W6b, W26): neurostore holds a run's records and coordinate parses and revisions (PipelineStudyResult), but not the parsed paper or the text, so `review-import-run` and `POST /review/imports/pipeline` read the run from neurostore and take the parsed papers and texts as an uploaded layout, refusing a text whose hash differs from the run's. The source keeps the raw parse and the pipeline's revision (`review_sources.coordinate_revision`), and the review starts from that revision. Authorship is derived, not stored: reviewer if the review touched an analysis, model if the pipeline's revision changed it, else original; shown in the coordinates step, not yet exported | R17, D74 |
| D85 | Where the design lives (the user, 2026-10-16, after the architecture review): this PRD moves to the neurostore GitHub wiki, not the repo. The repo gets a trimmed, corrected design doc of the current design (docs/review/DESIGN.md), about ten ADRs in docs/adr/ (context, decision, consequences) and a glossary (docs/review/CONTEXT.md) | architecture review B1, M8, M9 |
| D86 | Layering (the user, 2026-10-16): neurostore/review splits into `core/` (pure: ops, coordinates, entities, paths, validation, references, lists, defs, targets, record_follow, bundle, layout) and `app/` (service, imports, exports) raising typed ReviewError subclasses that one place maps to ErrorResponse; the validator is passed into apply_batch, not a module global. The front end's reviewStore splits into a session store (documents, pending, save, undo) and a view store (focus, step, panels, toggles); panels are built in the UI layer. Both before W26 and W35 | architecture review M2, M3 |
| D87 | Offline durability (the user, 2026-10-16): pending ops persist in IndexedDB per review, keyed by review id; an entry holds version, review_id, saved_at, ops, groups and intents (W40 dropped base_last_seq, so there is no expected_last_seq in the entry), and replay through the rebase path on load, so R20 and N4 hold offline | R20, N4; architecture review M5 |
| D88 | P0 gaps (the user, 2026-10-16): R2's scrollbar ticks and jump pulse and R3's moving a span by its drag handles are built in #1840; compose's switch to the shared theme (D8) moves to a follow-up PR | R2, R3, D8; architecture review M7 |
| D89 | A review's export from a pipeline-revised source is a revision of the original parse whose header inputs name the pipeline's revision as the parse it was read from. The ingester's NOT_CURRENT rule, which refuses stale work, accepts such a revision when the parse it names as read is the paper's current one, instead of requiring `revision_of` to be the current parse. Rebasing the export onto the pipeline's revision was rejected: `derived_from` can name only originals, so it would lose where each analysis came from (coordinator, 2026-10-16; reversible, since nothing is deployed) | D74, D84, W26 |
| D90 | A reviewer's rename keeps the entity's old identity hash (the user, 2026-10-17): an entity linked by stable_id is not re-hashed, so later pipeline runs naming the old name still match it; a different entity a reviewer gives the old name is held as a duplicate (a rename candidate). An alias table matching both names is a possible follow-up | D64, W35 |
| D91 | W21's migration of positional coordinate keys is a pondie script, run over pondie's run outputs on disk, writing new record files with content keys (originals kept); neurostore re-ingests them through its normal upload path, and holds no positional-key migration of its own (the user, 2026-10-17) | D34, W21 |
| D92 | W21 is dropped (the user, 2026-10-17): only Astra's outputs ever used stage-1 positional keys, the Astra converter already moved them to content keys, and pondie's current ingestion workflow writes content keys, so no general migration is needed. Supersedes D91. Import still refuses a positional key (D34) | D34, D91 |
| D93 | The point editor is a spreadsheet grid shared with compose (the user, 2026-10-17): compose's CBMA points table (Handsontable 18, `EditStudyAnalysisCBMAPoints`: columns, validation, toolbar) moves into a shared package under packages/, as neurosynth-theme did; /review uses it in W43, and compose switches to it in a follow-up PR so #1840 leaves compose unchanged | W43, R4 |
| D94 | One name for one analysis (the user, 2026-10-17): when a coordinate analysis is linked to the record Analysis entity that names it, renaming either renames both in one intent (one undo step), so the two never drift | W43 |
| D95 | W43 and W44 are built in #1840, before reviewers start, re-reading review-work/feedback.md before each (the user, 2026-10-17) | W43, W44 |
| D96 | Field order follows the LinkML (the user, 2026-10-17): the inspector lists a class's slots in study_schema's declared order, never alphabetically; no extra group headings for now | W44 |
| D97 | Per-field actions only on the focused field (the user, 2026-10-17): Accept, Reject, Note and Edit appear beside the focused, highlighted field, not on every field or on hover; the top toolbar stays for keyboard users | W44 |
| D98 | Adopt study_schema main (#40 preprint ids, #41 a licence per copy): paper-parse 0.8.0 and extraction 0.6.0. The Astra 100 are upgraded by a one-off script kept outside the repo (review-work), not by a product migration; /review imports only the pinned versions (the user, 2026-10-17) | W45, A1 |
| D99 | The ingester accepts paper-parse 0.8.0 only after the bump; pondie must write 0.8.0 before #1840 merges (a merge gate) (the user, 2026-10-17) | W45 |
| D100 | Each fulltext keeps its copy's text_copy (route, version, licence, access); reviewers read every text in the app and exports include every text, licence or not, as /review's exports are internal (the user, 2026-10-17) | W45, A4 |
| D101 | Preprints (the user, 2026-10-17): paper matching tries the version-of-record ids (neurostore id, then doi, pmid, pmcid), then the preprint ids (preprint_dois, preprint_pmid, preprint_pmcid) as a fallback, so a preprint finds a base study first seen as a preprint. When a base study holds both, the version of record is preferred: base_studies.fulltext_id points at the VoR copy (copy version first, then the D73 source preference, then the newest) | W45, D73 |
| D102 | A preprint-only paper (no version-of-record ids) that matches no base study is refused; only version-of-record ids create a base study, so a later published version can't leave a duplicate (the user, 2026-10-17). D99's "0.8.0 only" is enforced by checking each document's header schema_version against the pinned versions | W45, D99, D101 |
| D103 | One way to add evidence (the user, 2026-10-18): to a reviewer a field always has one set of evidence, so the UI offers only "Add as evidence for <field>" (E), never "new evidence set". The span goes into the set of the focused span, else the field's first set, else a new set only when the field has none. Schema's multiple EvidenceSets stay supported underneath (extractor records still load and show), but the UI never names sets. Built in 7a6451e2: the op keeps `set_index: 'new'` only so intents kept on a device replay; a rebased add joins the set at its index | R3, W44 |
| D104 | The point grid stays editable while saving, and the reviewer's point edits are never silently lost (the user, 2026-10-19: "I want the table to remain editable the entire time"; then "the edits could be collected/debounced … and then if there is some inactivity, then the edits are pushed all at once"). Replaces D60's blanket wait. The grid is read-only only in a read-only tab or a submitted review. Point edits are collected, shown at once and sent as one batch after 1.5 s without an edit, or at once on leaving the analysis or step, an analysis action, blur, page hidden or before unload; they are kept on the device until sent. Submit and Set aside send them first and are refused while any stay unsent. Every edit_points gives the analysis a new key (a content hash), so an edit to an analysis a pending op names waits and follows it by one rule: itself, else what the stored ops' before/after put in its place, else the new analyses sharing its originals; pending ops and collected edits are re-aimed by it after a confirm, a rebase or a reload, and one that cannot be placed offers Apply or Discard. A refused op changes nothing: what is queued behind it stays, and the reviewer's points stay on their analysis, held with the reason, until they edit it again (no automatic resend, so a refusal cannot loop) or Discard. Analysis actions wait only on their own analysis's pending ops | ded5a4bb |
| D52a | Amends D52: a declared slot absent from the record is labelled "not in the record", not "evidence not found". The test server leaves structural ops to the server (D49), so the three W11b structural scenarios join its gaps list | an absent slot has no evidence to miss; labelling it as a failed search misleads the reviewer |

**New questions**

**Needed your answer (5), all answered 2026-10-15.** Every other question in this section is answered or settled; none needs you. Each of these has a user story where it sits:

1. **Promotion, stable entity id:** add a neurostore-minted stable id (on StudyEntity, not EntityClaim, and an optional study_schema slot) so reviewed entities survive pipeline re-runs, or keep matching by name? (Reply in the promotion thread.) **Answered (the user): create a neurostore-minted stable id (D64).**
2. **Unedited re-imports:** should a reviewer's unedited reviews load as sources of their own, keeping who reviewed them, or deduplicate against the original? Leaning: load them. **Answered (the user): option A (D65).**
3. **Unnamed 422:** when a save is refused without naming an op, block saving until the reviewer discards or downloads the pending edits, or keep saving later edits? Leaning: block. **Answered (the user): block, with protections against invalid edits and a clear message saying what to fix; relinking, deleting and adding entities can pass through messy middle states (D66).**
4. **Delete dialog:** stay open until the server answers, or close at once as now? Leaning: close at once. **Answered (the user): close at once (D67).**
5. **Progress in the paper list:** show each reviewer's state and percent reviewed? Leaning: yes; I'll add it unless you object. **Answered (the user): add it (D68).**

**The options side by side.** Each question as a user story, with what each choice changes for the reviewer. Question 1 is answered.

**2. Re-importing unedited reviews.** A lead reviewer imports Sam's exported tree to compare him with a second reviewer. Of its 100 papers, Sam accepted 70 unchanged and edited 30.

| | A: load each as a source of its own, deduplicating on record plus wrapper | B: deduplicate on the record alone (today) |
| --- | --- | --- |
| What the lead sees | All 100 of Sam's papers, each marked reviewed by Sam; compare counts his 70 accepts as agreement | Only the 30 edited papers load. The 70 report "already loaded", and nothing shows that Sam reviewed them |
| Later | Reviewer statistics and training data keep every accept | Accepting unchanged looks the same as never reviewing |
| Cost | One extra copy of an unchanged record per such paper, plus a change to the dedupe key | Nothing now; the information is lost |

Leaning: A.

**3. A refused save that names no op.** A reviewer is editing a paper when a batch is refused: the record as a whole now breaks a schema rule (a required list emptied, say), and no single op is to blame.

| | A: block | B: keep going |
| --- | --- | --- |
| What the reviewer sees | The save indicator turns red and a banner lists the pending edits. They discard them or download them before editing on | Editing continues. The refused edits stay marked as pending, and new edits save in later batches |
| Later | The server never holds edits made on top of a refused state | Later edits that depend on the refused ones are refused in turn. The screen shows work the server doesn't have, and closing the tab can lose it |
| Cost | An interruption at the moment of the error | More states in the UI, and a cascade of refusals that is harder to explain |

Leaning: A.

**4. The delete dialog.** A reviewer deletes a duplicate group that two analyses still link to.

| | A: stay open until the server answers | B: close at once (today) |
| --- | --- | --- |
| What the reviewer sees | A short wait, usually under a second, then the server's own list of the links left dangling before the dialog closes | The dialog closes at once; a notice afterwards lists the dangling links |
| Later | Nothing slips past: what they confirm is what happened | If the server finds a link the preview missed, they learn of it from the notice and can undo |
| Cost | A wait on every delete, longer on a slow connection, and a dialog that hangs while offline | Rarely, a surprise after the fact |

Leaning: B. The preview comes from the same record the server uses, so a mismatch should be rare.

**5. Progress in the paper list.** A lead reviewer is splitting 60 papers among three reviewers.

| | A: show each reviewer's state and percent reviewed in the list | B: leave it out |
| --- | --- | --- |
| What the lead sees | Unclaimed and stalled papers at a glance, so they assign and nudge from the list | They open papers one at a time to see who is on each, or track it outside the app |
| Later | The same column serves the submit summary and the lead's audits | — |
| Cost | A column; the list endpoint already returns progress | Nothing |

Leaning: A. I'll add it unless you object.

- **For study_schema:** its JSON Schema does not say which string slots are references to other entities (`Analysis.measure`, `Acquisition.device` and 39 more are plain strings). Only the LinkML YAML does, and the package does not ship it. Could study_schema mark reference ranges in the JSON Schema, so neurostore can drop its generated manifest (D7)? **Answered (comment): yes; study_schema should export LinkML's foreign-key relationships into its JSON Schema, so the relationships between entities are kept. That change is in study_schema; neurostore then drops references.json.** Done: study_schema#34, W24.
- **For study_schema:** an evidence set a reviewer adds has no `EvidenceSet.source` value that fits (model_quote, retriever, literal_match and repair_pass are machine sources). Should study_schema add `reviewer`, or should reviewer sets leave `source` empty, as they do for now? **Answered (comment): neither. The record and its evidence sets stay as they are; provenance goes in a separate wrapper schema around the record that names its source (a pipeline run, or a reviewer and review id) and other provenance details (D46).**
- **For promotion (later):** the positional selector `[#N]` lets a reviewer edit list items the truth layer has no key for (sex distributions and others), and the ingester rejects those paths today. When promotion is built, should those lists get declared keys in study_schema, or be promoted as whole-list claims? **Answered (comment): whole-list claims, so related values stay together in one claim. A reviewer can still edit one item; promotion sends the whole list.**
- **For study_schema:** `ParsedPaper.text_path` is typed only as a string, so an uploaded layout can name `../../x` and be read or written outside the bundle. Should the schema restrict it to a relative path with no `..`? Neurostore guards it in the layout reader either way (D15). **Answered (comment): no schema restriction. By convention text_path stays inside the bundle, and neurostore's guards enforce that.**
- **Dependency:** the layout reader imports `jsonschema`, which `store/backend/pyproject.toml` does not declare; it comes in through connexion. Declare it? **Answered (comment): yes, declare it.**
- **API (W4):** deleting a base study that has reviews raises an IntegrityError today (D13). Should the route answer 409 with the review count, and should an admin be able to force it? **Settled: 409 with `under_review`, no force (D13).**
- **Op semantics:** `link` on a single-valued reference slot silently replaces the current target. Only the new relationship is marked `added`, and the replaced one keeps its provenance, possibly `verified`. Should the old one be marked `removed`, or the link refused? Answered: mark the replaced relationship removed, so its old target stays on record and can be restored later.
- **Op semantics:** a `verdict` on a coordinate analysis changes provenance only, while a `coordinate` op with `accept` also writes a revision verdict. Should there be one way to accept? Example: a reviewer checks the peaks of analysis 1 and accepts it, then splits analysis 2; export writes a revision with a verdict for every original analysis, and depending on which op carried the accept, analysis 1 reads "reviewer accept" or "not judged by the reviewer". Answered: the "not judged" revision is a bug. Export takes each analysis's verdict from its review provenance, so an analysis accepted by either op gets accept with reason "reviewer accept" (or the reviewer's note); "not judged by the reviewer" is kept for analyses still unchecked. Decided: one way to judge. The verdict op is the only way to accept or reject anything, coordinate analyses included; export writes a verdict reject on a coordinate analysis as omit. The coordinate op covers changes only: relabel, split, merge, add and point edits.
- **Op ids:** a multi-op inverse names its ops `<client_op_id>-1`, `-2`, so a 63- or 64-character client_op_id exceeds the schema's maxLength of 64. Cap client ids at 60, or change the naming rule? Answered: nothing needs 64. review_ops.client_op_id is an unbounded Text column, local ids are minted from a hash of it, and the front end sends 36-character UUIDs. Raise maxLength to 128: room for the inverse's -n suffixes, still a cap against absurd input.
- **Coordinates:** which actions beyond accept, relabel and omit will W13 support, and what will `payload` hold? **Settled by D54–D57.** Answered: W13 adds split, merge and add, mapped onto the schema's verdicts. Point-level edits (a dropped minus sign, a misread value, a point moved, added or removed) get a new edit verdict, proposed to study_schema, mapping the old analysis key to the new one. Point order does not matter, only point content, so reordering points is not an edit.
- **Added analyses and the record (W13):** an analysis added in the coordinates step has no Analysis entity in the extraction record. Should adding one also create its Analysis entity (via C), or leave that to the reviewer? **Answered:** yes; the record follows every coordinate edit (D58).
- **Import boundary:** `neurostore/__init__.py` imports `neurostore.ingest` and the database, so "the review core does not touch the database" holds for direct imports only, not at runtime. Move the ingest import out of the package `__init__`? (The review core is the op-application code in neurostore/review/: it changes the record and revision in memory, and the API layer saves them. The question is only whether importing the core should also load the app and database.) Answered: yes, move the ingest import out of neurostore/__init__.py.
- **Promotion:** how do review slot keys (raw local_ids, `[#n]`) map to FieldClaim paths (names, keyed lists only)? Example: a reviewer renames the group "patients" to "MDD patients" and fixes its mean age. The review addresses the group by its local_id throughout, but the truth layer addresses it by name, so after promotion the corrected age sits under a group the extraction's claims never mention, and the old "patients" claims are left beside it. A group the reviewer creates has only an rv_ local_id and may share a name with an existing group. Open, proposed in the doc thread: a stable entity id minted by neurostore (a UUID, never a hash) and kept on EntityClaim, plus an optional stable-id slot in study_schema; promotion maps through it. User story: a lead reviewer corrects a paper's groups and the pipeline is re-run next month. With a stable id the re-run's groups match the reviewed ones and only what changed needs checking; by name or local_id, a renamed group splits in two in the truth layer and the old claims reappear beside the corrections.
- **Manifest gate:** `generate_review_references.py` checks the packaged `references.json` after writing, not the file at `--out`, and the gate has no test. Should `check_manifest` take a path? Answered: moot once study_schema exports its foreign keys into the JSON Schema, since references.json and its generator go. Until then, check_manifest takes the path it checks, with a test. Done: both removed in W24.
- **Unlink with `index`:** the schema accepts `index` on an unlink op, and apply ignores it. Reject it in the schema? Answered: yes, the schema refuses it, by the same rule as D61: the contract refuses what apply would ignore.
- **LinkML fixture:** the test of `references.json` against the pinned LinkML reads a `git archive` export at `tests/review/.cache/study_schema-2cc7bec` (gitignored), and skips when it is absent. Add a script or make target to create it, so CI runs that test? Answered: no cache script. study_schema ships its LinkML file with the package and exports a constant for its path (or a loaded representation); the test reads it from the installed dependency, so CI always runs it. The cache test was removed in W24; the packaged LinkML is study_schema#37.
- **Evidence provenance:** a `set_evidence` op sends whole evidence sets, but the op schema allows only `spans` in a set, and the backend's `_op_evidence` drops everything else. So adding one span strips `EvidenceSet.source` (model_quote, retriever and others) from every set on that slot, and undo cannot restore it: lost provenance in training data. Settled by D20.
- **Evidence on a not_reported slot:** the client allows adding evidence to a not_reported slot, which sends `status: present` while `extraction_status` stays not_reported. Settled by D22.
- **Fixture schema version:** `make-fixtures.py` falls back to `extractor_version` when `schema_version` is missing, which puts an extractor name in a schema-version field. Leave it empty instead? Answered: neither. schema_version is always listed, so make-fixtures.py stops with an error on a record that lacks it.
- **Hidden entities:** the client hides only the ids listed in `bundle.hidden`, and fixtures write `hidden.entities: []`. An analysis is non-coordinate when its `source_table_analysis` is missing, not_reported, or names a key the coordinate parse lacks. The bundle endpoint must fill `hidden.entities` with what is reachable only through hidden analyses. **Settled: the bundle endpoint fills `hidden.entities` (D28).**
- **Second LinkML manifest:** `src/model/class-map.json` (is_a, designators, inlined classes) is generated from LinkML like `references.json`, but nothing checks it against the pinned commit. Removed by D23.
- **Reference slots below an entity:** the front end decides that a slot below an entity's top level is a reference by its attribute name alone, because the bundle names no class there. Should the bundle carry the reference slots (from `references_in`)? Answered: settled by the foreign-key answer. Once study_schema's JSON Schema marks reference slots, the front end reads them from the schema wherever they sit, so the name rule and the bundle field both go.
- **Span text in the UI's record:** the front end's `applyOp` has no paper text, so it does not fill span `text` the way the backend does. Nothing reads it yet; the API slice should return the backend's materialized record after each batch. **Settled: the op result returns the backend's materialized record.**
- **Bundle size:** the front end's JS is one 534 kB chunk; code-split before release. Answered: still to do, and bigger now: 1,030 kB (302 kB gzipped) after W13, with two runtime schemas. Before release, load the coordinates step and the schema-generated editors lazily.
- **OpenAPI 3.1:** the spec is OpenAPI 3.0, so it cannot reference the review JSON Schemas (2020-12). Move the spec to 3.1 later, so one schema serves both validation and the SDK? Answered: later, with the next spec-wide change. Nothing a reviewer sees depends on it.
- **Reviewer name field:** the source list calls a reviewer's name `user_name`, and the bundle's `reviewers` call it `name` (the bundle schema requires `name`). Align them when the bundle schema next changes? **Settled: `user_name` stays. The source list and `reviewApi.ts` keep `user_name`; the bundle's reviewers and the assignment lists use `name`. The earlier answer to rename it was not carried out.**
- **422 for a refused batch:** each problem is an ErrorDetail with `field: "ops"`, `code: "REJECTED"` and the problem text in `context.provided`. Should the front end read the op index from a structured field instead of the text? Answered: settled by D44: each refused op carries op_index and client_op_id, and the front end reads those.
- **Upload size:** the 200 MB limit is checked after Starlette has received the body, so it does not protect memory. Cap the request body earlier, in a middleware or the proxy? Answered: both. nginx's client_max_body_size stops it at the edge, and a small ASGI middleware refuses an oversized Content-Length and counts streamed bytes, for runs without nginx.
- **CLI loader:** `manage review-import` without `--user-id` leaves `loaded_by_id` empty. Require it? Answered: yes. Who loaded a source is provenance, and the export wrapper names it.
- **Auth0 for /review (needs you):** the SPA client named by `VITE_APP_AUTH0_CLIENT_ID` needs Allowed Callback URLs `https://neurostore.org/review/`, the staging host's `/review/` and `http://localhost:3001/review/`, and the matching Allowed Web Origins. In dev, the backend's CORS must accept `http://localhost:3001`. Answered: no separate Auth0 setup for review. Reviewers log in on the main site; /review/ reuses that session, and access is the admin-reviewer role check in neurostore's database (the API still verifies the Auth0 token to know who is asking). For this to hold in dev too, /review/ is served on the main app's dev origin rather than its own port. Done in W23b-3: the main app's dev server (localhost:3000) proxies /review/, websocket included, to the review dev server on 3001, so dev opens localhost:3000/review/. The backend's CORS already allows any origin, so it needed no change. Still for a maintainer: drop http://localhost:3001/review/ from the SPA client's Allowed Callback URLs and Web Origins, and add http://localhost:3000/review/ if the main app's entries don't already cover it. Everyone without the role sees the 403's message.
- **422 carries no op index:** a refused batch names the failing op only in the error text (`op N: …`), and only the first. **Settled by D44.**
- **Rebase is last-writer-wins per slot:** `set_evidence` carries the whole evidence, so a rebased op overwrites another tab's evidence on the same slot. **Settled by D47.**
- **keepalive size:** browsers cap keepalive bodies at 64 KB, so a hidden-page flush of a large batch may fail. Send smaller batches when hidden? Answered: yes. A hidden-page flush sends batches under 60 KB each, never splitting a batch that must stay whole, such as a move (D61).
- **Not built in W12:** reviewers' progress in the paper list, sign-out, and a dev setup that needs neither Auth0 nor fixtures. Answered for two of the three: sign-out happens on the main site (the Auth0 answer), and the fixture mode (VITE_APP_REVIEW_FIXTURES=1) is the dev setup with no Auth0. User story for progress: a lead reviewer assigning papers wants to see who is part-way through which. With per-reviewer state and percent reviewed in the paper list, they pick unclaimed papers and spot stalled ones at a glance; without it, they open papers one by one. The list endpoint already returns progress, so only the column is missing; I'd add it.
- **article_id is required:** the parsed-paper schema requires `header.article_id`, so D38's fallback to the base study id applies only to documents changed after import. Keep the fallback? Answered: no. Like schema_version, article_id is always present, so a document without it fails instead of borrowing the base study id.
- **401 and 403 bodies:** the spec gives them no body, so tests can check only their status. Give them the ErrorResponse body? Answered: yes, 401 and 403 return the ErrorResponse body in the spec, and tests check it.
- **Wrapper and unedited re-imports:** an unedited review's record equals its source's, so re-importing a reviewer tree reports those papers as already loaded. Only edited records load as new sources. Intended? User story: a lead reviewer imports a reviewer's exported tree, to compare it with a second reviewer's. Papers accepted unchanged match the original source's record hash, so they come back as "already loaded" with their reviewed status lost; only edited papers appear. If unedited reviews load as sources of their own instead (deduplicated on record and wrapper, not the record alone), every reviewed paper appears with who reviewed it, at the cost of a duplicate record per paper. Given that reviewed is now separate from edited, the second looks right.
- **`edited` in the wrapper:** it means the record changed, so a review with only coordinate verdicts or slot verdicts has `edited: false`. Should verdicts count? Answered: no, edited keeps meaning the record changed. Whether the paper was reviewed is a separate fact in the wrapper, so a review that accepted everything without changes counts as reviewed, with edited: false.
- **Two error shapes:** connexion refuses a malformed batch (empty, more than 500 ops, a non-object op) with a 400 in its own `detail` shape before the core runs, so the client sees both that and the core's `errors[]` 422. The 400 for too many ops also echoes the whole batch. Wrap connexion's 400s in ErrorResponse? Answered: yes, errors are handled in one place. Connexion's 400s go through the same handler as the core's errors and return ErrorResponse; anything useful in connexion's detail (which rule failed, where) is added to its error entries, and the batch is not echoed back.
- **Op client in the contract test:** the golden replay goes through ReviewApi, not the op client's batching. Replay the op client too? Answered: yes. W13's linked-recording test now drives the screen through the op client against recorded responses; the other recorded scenarios move to that path next.
- **Reading a review:** `GET /review/reviews/{id}` has no client call yet (compare will need it). Keep it? Answered: keep it; compare (W16) reads other reviewers' reviews through it.
- **Unnamed 422:** a 422 that names no op stops saving until the next edit. Back off and retry, or wait for the user? Answered in part: retrying never helps, since the same batch gets the same 422. User story: a reviewer's batch is refused for a reason that names no op. (a) Block: saving stops, a banner lists the pending edits, and the reviewer discards or downloads them before going on. (b) Keep going: later edits save in new batches while the refused ones stay pending and marked, so the screen and the server disagree until they act. Leaning: (a), since later edits may depend on the refused ones.
- **Sign-in token codes:** `login_required`, `consent_required` and `missing_refresh_token` mean sign in again. Complete? Answered: add interaction_required. With sign-in on the main site, any of the four sends the reviewer to the main site's login and back to the same /review/ page.
- **Golden bundle coverage:** the golden bundle has no `added` provenance, no schema-valid absent nested object and no text outside the BMP, so those rules are pinned only in vitest. Extend golden.py so the backend replays them too? Answered: yes. W13 already records added provenance and the linked-analyses record, which the front end replays; text outside the BMP and an absent nested object still go into golden.py.
- **StoredOp units:** the store's op history (`store.ops`) stays in contract units (code points) while everything else in the store is UTF-16. Nothing reads it yet. Answered: convert it to UTF-16 at the boundary when its first reader, front-end undo, lands.
- **Minting needs a secure context:** `crypto.subtle` exists only over HTTPS or on localhost, so creating an entity fails over plain HTTP. Answered: it bites only off HTTPS and off localhost: production and staging are HTTPS, and with /review/ proxied on the main dev origin, dev is localhost. crypto.randomUUID, which makes every client_op_id, has the same limit, so a bundled SHA-256 and UUID fallback makes the app work anywhere.

- **Editing an existing note:** `;` adds a note but does not show or prefill an existing one. Build note editing?
- **Undo, the command palette and the coordinate keys** (Ctrl+Z, Ctrl+K, M, S, Shift+H, D) were not built at the time. Built since: the coordinate keys in W13b, undo in W28, the palette and Shift+H's button in W29, and D in W32.
