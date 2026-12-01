# [SPEC] Modern Mohegan Dictionary source-contamination record — sibling AGENTS.md

## 1. Intent and Executive Summary

**Problem Statement.** The mirrored primary sources for *A Modern Mohegan Dictionary*
(Fielding & Costa 2006) at `corpus/docs/research/sources/mohegan-dictionary.pdf` / `.txt`
carry no recorded warning that the book's internal grammar section contains language
material that is not Modern Mohegan. Sessions consuming the dictionary — including the
mohiks-audio-lessons-generator lineage and the upcoming Mohegan numbers-maze game —
have repeatedly had to rediscover the hazard, and one session drew numeral content from
the wrong parts of the material until the developer corrected it.

**Root Cause / Motivation.** The 2006 dictionary was compiled from mixed traditions:
its Author's Note (pp. ~5–6) names Experience Mayhew — "raised among the Wampanoag
people" — whose "Mohegan" material the author deliberately folds in ("we are happy to
have both examples for us to draw from"). The developer's dated finding (2026-11-30)
localizes the resulting contamination: the book's grammar section (Mohegan Grammar
Paradigms, pp. 11–55) carries Wampanoag-included material, while the dictionary-entry
sections (Mohegan→English pp. 56–121, Word Finder pp. 122–152) are the Modern Mohegan
canon. The record must live next to the source files so every consuming session sees it
before reading data.

**Approach Chosen.** Add a sibling `AGENTS.md` inside `corpus/docs/research/sources/`
documenting: the book's part map; the contamination boundary (grammar section vs
entries); the concrete numeral evidence; the provenance (Mayhew/Wampanoag); the
data-extraction rule (born-digital first, OCR only for genuinely scanned material,
marked lossy); and the open item (`pásuq` 'one'/'hundred' note inside the entries,
pending language-custodian ruling).

**Alternatives Considered & Why Discarded.**
- *Repair the dictionary artifacts themselves* — out of this record's scope: the sources
  are mirrored primary-source facsimiles (PROVENANCE.md calls them the corpus's
  primary-source record); altering them would falsify the mirror.
- *A full Wampanoag-form census of the book* — unbounded and requires linguistic
  authority the agent does not hold; the record documents the evidenced boundary, not a
  complete foreign-form inventory.
- *A comment or wiki note instead of a sibling file* — the hazard must be seen by any
  agent reading the sources directory; sibling-scope AGENTS.md is the surface the
  platform auto-loads.
- *Document inside PROVENANCE.md only* — PROVENANCE.md records provenance, not
  consumer warnings; and the instruction explicitly asks for a sibling AGENTS.md.

**Key Design Decisions.**
1. The file documents findings with page-cited evidence and marks entry-section canon —
   tradeoff: it cannot enumerate every contaminated form (census excluded); it pins the
   boundary that keeps consumers safe.
2. Numeral canon rule: numerals for downstream use come only from the pp. 56–121
   entries; grammar-section numeral material is excluded as contaminated per the
   developer's finding — tradeoff: it discards the grammar table's ordinal trio even
   where the entries lack a NUM 'first/second/third'.
3. The `pásuq` 'one'/'hundred' conflation note lives inside the entries, so it is
   recorded as an **open item** (pending custodian ruling), not as settled canon —
   tradeoff: prevents overclaiming in either direction.

**User Intent / Original Prompt.**
- 2026-11-30: "there are two sets of numerals in the material, one is not modern
  mohegan but is instead improperly included wampanoag."
- 2026-11-30: "the dictionary contains two parts, a grammar and the actual dictionary
  entries. the grammar section contains the wampanoag contanimation."
- 2026-11-30: "add a spec to the appropriate repo to document in a sibling AGENTS.md
  file for the dictionary about the contanimation."

## 2. Not Included

- Editing or re-deriving the mirrored dictionary artifacts themselves — they are the
  primary-source record and must stay intact.
- A complete census of Wampanoag forms inside the book — requires linguistic authority
  outside the agent's scope.
- Changes to any consuming repo (mohiks-audio-lessons-generator, the planned numbers
  maze) — separate work in those repos.
- Language-custodian rulings on contested forms (e.g., `pásuq`): the record lists the
  open item; rulings are the community's.

## 3. Requirements

- **R-1.** The directory `corpus/docs/research/sources/` SHALL contain an `AGENTS.md`
  file, sibling to `mohegan-dictionary.pdf` and `mohegan-dictionary.txt`.
- **R-2.** The file SHALL state the book's part map — front matter (pp. 1–10), Mohegan
  Grammar Paradigms (pp. 11–55, including the Numbers section at pp. 54–55),
  Mohegan→English entries (pp. 56–121), Word Finder (pp. 122–152) — and SHALL flag the
  grammar section as the contaminated part per the developer's finding.
- **R-3.** The file SHALL record the concrete numeral evidence: the grammar Numbers
  table's ordinals `nikôni` (first), `nahahtôwi` (second), `shwut` (third) lack
  entry-canon backing (entries classify `nikôni`/`shwut` as ADV, and `nahahtôwi` has no
  standalone entry), while the entries' `-ut` ordinal formation is the canon.
- **R-4.** The file SHALL record the provenance: the 2006 Author's Note names Experience
  Mayhew (raised among the Wampanoag people) as an incorporated source tradition.
- **R-5.** The file SHALL state the data-consumption rule: extract from born-digital
  files (the PDF's own text layer); use OCR only for genuinely scanned material (e.g.,
  *The Phonology of Mohegan Pequot* — Fielding 2005, reconstructed via kraken+GLM OCR)
  and mark such extractions as lossy.
- **R-6.** The file SHALL record the open item: the `pásuq` "also an alternate term for
  'one'" note appears inside the entry sections (hundred entry, p. ~99; word-finder
  "one" rows) and its canon status awaits a language-custodian ruling.
- **R-7.** The file SHALL carry the tribal-property notice from the 2006 front matter
  (dictionary marked "Property of the Mohegan Tribe"; no reproduction without written
  request and approval) as a constraint on downstream use.

## 4. Success criteria

| ID | Criterion | Class | Instrument |
|---|---|---|---|
| SC-1 | `AGENTS.md` exists at `corpus/docs/research/sources/AGENTS.md` | structural | `test -f` on the path in a snea-grammar checkout |
| SC-2 | Part map present with all four page ranges and the grammar-section contamination flag | structural | grep the file for `pp. 11–55`, `pp. 56–121`, `pp. 122–152`, and a grammar-contamination statement |
| SC-3 | The three ordinal forms recorded with their entry status (ADV vs no-entry) and the `-ut` canon rule | structural | grep for `nikôni`, `nahahtôwi`, `shwut`, and the `-ut` ordinal statement |
| SC-4 | Mayhew/Wampanoag provenance recorded with the Author's Note page cite | structural | grep for `Mayhew` and `Wampanoag` |
| SC-5 | Born-digital-first rule and lossy-OCR rule stated with the Fielding-2005 example | structural | grep for `born-digital` and `OCR` |
| SC-6 | `pásuq` open item recorded as awaiting custodian ruling | structural | grep for `pásuq` and `custodian` |
| SC-7 | Tribal-property notice present as a downstream-use constraint | structural | grep for `Property of the Mohegan Tribe` |
| SC-8 | No claim beyond the evidenced findings: the file states it records the boundary, not a complete foreign-form census | structural | read the file; assert no census claim and no un-attributed linguistic ruling is present |

## 5. Dependencies

| Reference | Relationship | Status |
|---|---|---|
| `corpus/docs/research/sources/mohegan-dictionary.pdf` (mirrored) | the record documents its content | satisfied |
| `corpus/PROVENANCE.md` source-mirror rows | boundary context for the sources dir | satisfied |
| Developer findings (2026-11-30, this session) | the contamination boundary and part map derive from them | satisfied |

## 6. Traceability

| Requirement | Success criteria |
|---|---|
| R-1 | SC-1 |
| R-2 | SC-2 |
| R-3 | SC-3 |
| R-4 | SC-4 |
| R-5 | SC-5 |
| R-6 | SC-6 |
| R-7 | SC-7 |
| R-1, R-3, R-4 (scope discipline) | SC-8 |

## 7. Documentation Sources

| Source | Type | Location | Verification |
|---|---|---|---|
| A Modern Mohegan Dictionary (Fielding & Costa 2006) | born-digital PDF (Creator: Word; Producer: Mac OS X 10.3.9 Quartz; 152 pp.) | `corpus/docs/research/sources/mohegan-dictionary.pdf` | `pdfinfo` + `pdftotext -layout` extraction 2026-11-30 (this session); part map from book TOC (p. 3); Numbers table pp. 54–55 |
| Dictionary extraction (born-digital text layer) | derived working copy | session temp, 2026-11-30 | numeral entries: ordinal trio L2582–2586 (grammar table); `nikôni` ADV L3926; `shwut` ADV L4705; `nahahtôwi` no entry (grep hits only L2584, L3823 example); `-ut` ordinals L3958/4046/4285/5695; `pásuq` entry L4287 ("also an alternate term for 'one'"), word-finder L6657; Mayhew/Wampanoag author's note pp. ~5–6 |
| `corpus/PROVENANCE.md` | repo record | `snea-grammar/corpus/PROVENANCE.md` | read 2026-11-30: sources rows marked "mirrored primary-source facsimiles and texts" |
| Fielding 2005 phonology PDF | scanned-source example | `snea-phonetics/private/The Phonology of Mohegan Pequot - Fielding 2005.pdf` | `pdfinfo` 2026-11-30: Producer ReportLab via kraken+GLM-OCR pipeline (68 pp.) |

## 8. Cost Frame

- Acting: each structural SC is one grep/`test -f` against the file — seconds.
- Skipping: a session re-derives the contamination boundary from raw text each time (the
  failure already demonstrated in this session's pre-correction work), or worse, ships
  contaminated numeral forms into the game; the cost is a wrong-language artifact plus
  community-correction churn.

## 9. Edge Cases

| Condition | Expected behavior | Resolution |
|---|---|---|
| A future session treats the grammar table's ordinals as canon | The file's R-3/R-5 boundary blocks it | entries-only numeral rule; the three grammar-only forms named explicitly |
| A session needs a form the entries lack (e.g., NUM 'first/second/third') | The file records the gap and routes the need to language-custodian review | open-item section |
| The `pásuq` 'one' note is read as canon | The file marks it unresolved, not settled | R-6 recorded as pending ruling |
| OCR temptation on a born-digital source | R-5's rule and the Fielding-2005 counter-example state the boundary | born-digital-first rule |
| Downstream shipping of dictionary words (game audio) | R-7's tribal-property notice flags the approval constraint | permission question routed to the community thread |

## 10. Completion gate

Every success criterion (SC-1 … SC-8) passes before the deliverable is complete; partial
implementation is not permitted.

🤖 Co-authored with AI: OpenCode (huggingface/zai-org/GLM-5.3-Flash)
