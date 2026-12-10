# gUFO-DEFLATE

A gUFO specification ontology of the deflate block format and the two wrappers that carry it. Namespace `https://hiltonroscoe.com/ns/gufo/deflate#`. Turtle prefix `deflate`.

Modeled editions, one module each:

- RFC 1951, DEFLATE Compressed Data Format Specification version 1.3, May 1996
- RFC 1950, ZLIB Compressed Data Format Specification version 3.3, May 1996
- RFC 1952, GZIP file format specification version 4.3, May 1996

These are IETF Informational documents. They are not W3C Recommendations, and the ontology does not type them as `markup:Recommendation`. The pinned HTML is in `references/`. The ontology is CC BY 4.0. See `LICENSE`. The pinned files keep the notices in those files.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use rules, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the Phase 1 question list. `cq/formats-cq.ttl` is the question list for the three format modules. A negative is an inconsistency probe or an asserted `owl:disjointWith`. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. The RFC HTML uses no `h1`–`h6` headings, so the extractor reports one section per file. Clause numbers in `ontology/clauses.ttl` are the numbered sections of the three RFCs.

Definitions in the Turtle are original wording. `deflate:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## What is axiomatized

Phase 1 is the empty spine. It imports gUFO and markup only.

Phase 2 is the deflate language, a data set, and a block. A stored block, a fixed Huffman block, and a dynamic Huffman block are subkinds. The last block of a data set is a role. The reserved type bits are a violation, not a fourth block kind. A compliant decompressor accepts the full distance, length, and block ranges.

Phase 3 is the zlib language and a zlib stream. The stream has one deflate data set as its compressed payload. It is not that data set. Method 8 uses the deflate language. It is not a subclass of that language.

Phase 4 is the gzip language, a gzip file, and a gzip member. A file is a sequence of members. A member has one deflate data set as its compressed payload. A member is not a zlib stream.

Bit packing, Huffman lengths, length and distance tables, Adler-32, CRC-32, and sizes modulo 2^32 are recorded. The rationale on each of those leaves names the integer function. Bibliographic individuals are `ontology/references.ttl`. That file imports the citation vocabulary and is not part of the reasoner.

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against RFC 1951, RFC 1950, and RFC 1952, May 1996, in `references/`. No erratum is in force. The source is Camille text. Rodin saves are not committed.

The closure document for clauses 1951-2, 1951-3.2.3, and 1951-3.3 is `https://hiltonroscoe.com/ns/gufo/deflate#deflate`. It imports the spine, which imports gUFO and markup. The closure document for clause 1950-2.3 is `https://hiltonroscoe.com/ns/gufo/deflate#zlib`. The closure document for clauses 1952-2.2 and 1952-2.3.1.2 is `https://hiltonroscoe.com/ns/gufo/deflate#gzip`. Each wrapper module imports the spine only. Neither imports the block module, so `deflate:DataSet` is not a carrier for a wrapper sentence. `ontology/references.ttl` records citations and is not an import.

Four developments:

- `eventb/block-finish/` takes the last block of a data set. A block that is not final has no event.
- `eventb/range-accept/` accepts a distance, length, or block size in the full range. A value outside that range has no event.
- `eventb/zlib-error/` gives the error indication clause 1950-2.3 requires for a stream in the failed subset.
- `eventb/gzip-error/` gives the error indication clause 1952-2.3.1.2 requires for a member in the failed subset.

Each development is one context, one abstract machine, and one concrete machine that refines it. The concrete machine adds a flag. The gluing invariant is the only link the refinement adds. No reasoned module imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#`.

The fragment has no integer or bit operators. Bit packing, Huffman lengths, length and distance tables, Adler-32, CRC-32, and sizes modulo 2^32 are recorded in `eventb/readings-coverage.ttl`. A clause whose leaf has no `cov:addressedBy` and no class with that clause number has no closure document and is recorded there. Classification and shape stay in the OWL modules.

## Layout

```
references/                    pinned RFC 1950, RFC 1951, and RFC 1952 HTML
ontology/foundational.ttl      Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl Phase 1 examples. Empty
ontology/deflate.ttl           Phase 2 blocks
ontology/zlib.ttl              Phase 3 zlib wrapper
ontology/gzip.ttl              Phase 4 gzip members
ontology/deflate-abox.ttl      RFC 1951 and the example data set
ontology/zlib-abox.ttl         RFC 1950 and the example zlib stream
ontology/gzip-abox.ttl         RFC 1952 and the example gzip file
ontology/references.ttl        citation records, not loaded by the reasoner
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt
ontology/provisions.tsv        empty: the 1996 texts do not use the uppercase RFC 2119 words
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map, and the reference rows
eventb/block-finish/           Camille text for the last block
eventb/range-accept/           Camille text for full-range acceptance
eventb/zlib-error/             Camille text for the zlib error indication
eventb/gzip-error/             Camille text for the gzip error indication
eventb/*-coverage.ttl          Event-B coverage rows, not loaded by the reasoner
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/eventb-spec-reading/
ci/gate.ps1
```

Reference rows are in `docs/clause-map.md` and in the module comments, before the axioms. The spine does not import PNG, and it does not import a Huffman or checksum ontology. Modules of this specification import the spine. They do not import one another's fragment IRIs. The formats test loads the three modules in one closure.
