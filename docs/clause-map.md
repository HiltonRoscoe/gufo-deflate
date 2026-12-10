# Clause-to-phase map

Modeled editions, with no corrigendum and no erratum in force:

- RFC 1951, DEFLATE Compressed Data Format Specification version 1.3, May 1996. Phase 2.
- RFC 1950, ZLIB Compressed Data Format Specification version 3.3, May 1996. Phase 3.
- RFC 1952, GZIP file format specification version 4.3, May 1996. Phase 4.

Pinned copies are `references/rfc1951.html`, `references/rfc1950.html`, and `references/rfc1952.html`. The extractor sees no `h1`–`h6` headings, so `ontology/extracted-manifest.txt` has one `document` section per file. The clause numbers below are the numbered sections of those texts. Phase 1 declares no domain class.

## Reference rows

Decided before the axioms. The same sentences are in the module comments. Bibliographic individuals are `ontology/references.ttl`, which imports `https://hiltonroscoe.com/ns/gufo/citation#` and is not loaded by the reasoner.

| Construct | Test | Where it is written |
|---|---|---|
| gUFO | Import | The spine |
| markup | Import | The spine. Publication, formal language, constraint, violation, and alignsWith stay there |
| Grove, XDM, XPath functions, serialization | T1 does not apply | Not imported. None of these RFCs is that owner |
| Undated FTP deflate document cited by RFC 1950 and RFC 1952 | T2 | `deflate:citedDeflateFtp` modeledBy the deflate module. Modeled edition is version 1.3, May 1996. Not an import. A wrapper is not a subclass of `deflate:DataSet` |
| ZLIB documentation and sources cited by RFC 1951 | T2 | `deflate:citedZlibDocumentation` modeledBy the zlib module. Modeled edition is version 3.3, May 1996 |
| Deutsch gzip FTP title cited by RFC 1950 | T2 | `deflate:citedGzipSpecification` modeledBy the gzip module. Modeled edition is version 4.3, May 1996. A gzip member is not a subclass of a zlib stream |
| Gailly and Adler gzip documentation cited by RFC 1951 | T2 | `deflate:citedGzipDocumentationAndSources` modeledBy the gzip module. A second individual because the bibliographic string differs |
| Gailly gzip documentation cited by RFC 1952 | T2 | `deflate:citedGzipDocumentation` modeledBy the gzip module |
| Undated Boutell PNG FTP specification cited by RFC 1950 | T2 | `deflate:citedPngSpecification` modeledBy `https://hiltonroscoe.com/ns/gufo/png#`. That ontology's modeled edition is the Third Edition, 24 June 2025. No import. No `markup:alignsWith`: method 8 names a user of deflate and shares no chunk |
| Huffman 1952; Ziv and Lempel, Vol. 23, No. 3; Schwartz and Kallick 1964; Hirschberg and Lelewer 1990 | T4 | Referenced publications. No ontology. Code trees and match distances stay recorded |
| Fletcher 1982; ITU-T X.224 Annex D, November 1993, identified by the RFC with ISO 8073; ISO 3309; ITU-T V.42; Sarwate; Schwaderer 1985; Rocksoft crc notes | T4 | Referenced publications. No ontology. No checksum class in this namespace |
| ISO 8859-1:1987 | T4 | Referenced publication. No ontology. No character class in this namespace |
| DeflateFormat | T5, no owner axiom is false of `markup:FormalLanguage` | `rdfs:subClassOf markup:FormalLanguage` |
| DataSet, Block | T5, a formal language is an abstract individual disjoint with an object | Kind of `gufo:FunctionalComplex`. Not a subclass of the language |
| Stored, fixed, and dynamic blocks | T5, no owner axiom is false of `deflate:Block` | SubKind of `deflate:Block` |
| FinalBlock | T5, no owner axiom is false of `deflate:Block` | Role of `deflate:Block` |
| ZlibFormat | T5, a deflate data set has no method byte, flag byte, or Adler-32 trailer | Not a subclass of `deflate:DeflateFormat`. `deflate:usesMethod` links the languages |
| ZlibStream | T5, every data set is a sequence of blocks; a zlib stream is the wrapper around one data set | Kind of `gufo:FunctionalComplex`. `deflate:hasCompressedData` |
| GzipFormat | T5, a zlib stream's checksum is Adler-32 and its header is a method byte and a flag byte; a gzip member's checksum is CRC-32 and its header begins with two identification bytes | Not a subclass of `deflate:ZlibFormat` or `deflate:DeflateFormat` |
| GzipFile, GzipMember | T5, the same wrapper axiom | Kind of `gufo:FunctionalComplex`. A file has members. A member is not a zlib stream |

`markup:alignsWith` is not declared in this repository.

## Phases

| Phase | Module | What the classes are |
|---|---|---|
| P1 | `ontology/foundational.ttl` | No leaves. No domain class |
| P2 | `ontology/deflate.ttl` | RFC 1951 |
| P3 | `ontology/zlib.ttl` | RFC 1950 |
| P4 | `ontology/gzip.ttl` | RFC 1952 |

A section with children and no normative opening of its own is not a leaf and has no coverage row. A section whose opening states a layout, and which also has children, is a leaf and a parent. Those parents are 1951-3.1, 1952-2.3, and 1952-2.3.1.

Non-leaves: 1951-1, 1951-3, 1951-3.2, 1950-1, 1950-2, 1950-8, 1952-1, 1952-2.

Encoded leaves name a class in the reasoned modules. Every other leaf is recorded. The rationale names the integer function, the bibliography, or the fact that the clause states no layout. The registry is `ontology/coverage.ttl`.

| Phase | Clause | Heading | Status |
|---|---|---|---|
| P2 | 1951-1.1 | Purpose | recorded |
| P2 | 1951-1.2 | Intended audience | recorded |
| P2 | 1951-1.3 | Scope | recorded |
| P2 | 1951-1.4 | Compliance | recorded |
| P2 | 1951-1.5 | Definitions of terms and conventions used | recorded |
| P2 | 1951-1.6 | Changes from previous versions | recorded |
| P2 | 1951-2 | Compressed representation overview | encoded |
| P2 | 1951-3.1 | Overall conventions | recorded |
| P2 | 1951-3.1.1 | Packing into bytes | recorded |
| P2 | 1951-3.2.1 | Synopsis of prefix and Huffman coding | recorded |
| P2 | 1951-3.2.2 | Use of Huffman coding in the deflate format | recorded |
| P2 | 1951-3.2.3 | Details of block format | encoded |
| P2 | 1951-3.2.4 | Non-compressed blocks (BTYPE=00) | recorded |
| P2 | 1951-3.2.5 | Compressed blocks (length and distance codes) | recorded |
| P2 | 1951-3.2.6 | Compression with fixed Huffman codes (BTYPE=01) | recorded |
| P2 | 1951-3.2.7 | Compression with dynamic Huffman codes (BTYPE=10) | recorded |
| P2 | 1951-3.3 | Compliance | encoded |
| P2 | 1951-4 | Compression algorithm details | recorded |
| P2 | 1951-5 | References | recorded |
| P2 | 1951-6 | Security Considerations | recorded |
| P2 | 1951-7 | Source code | recorded |
| P2 | 1951-8 | Acknowledgements | recorded |
| P2 | 1951-9 | Author's Address | recorded |
| P3 | 1950-1.1 | Purpose | recorded |
| P3 | 1950-1.2 | Intended audience | recorded |
| P3 | 1950-1.3 | Scope | recorded |
| P3 | 1950-1.4 | Compliance | recorded |
| P3 | 1950-1.5 | Definitions of terms and conventions used | recorded |
| P3 | 1950-1.6 | Changes from previous versions | recorded |
| P3 | 1950-2.1 | Overall conventions | recorded |
| P3 | 1950-2.2 | Data format | recorded |
| P3 | 1950-2.3 | Compliance | encoded |
| P3 | 1950-3 | References | recorded |
| P3 | 1950-4 | Source code | recorded |
| P3 | 1950-5 | Security Considerations | recorded |
| P3 | 1950-6 | Acknowledgements | recorded |
| P3 | 1950-7 | Authors' Addresses | recorded |
| P3 | 1950-8.1 | Preset dictionaries | recorded |
| P3 | 1950-8.2 | The Adler-32 algorithm | recorded |
| P3 | 1950-9 | Appendix: Sample code | recorded |
| P4 | 1952-1.1 | Purpose | recorded |
| P4 | 1952-1.2 | Intended audience | recorded |
| P4 | 1952-1.3 | Scope | recorded |
| P4 | 1952-1.4 | Compliance | recorded |
| P4 | 1952-1.5 | Definitions of terms and conventions used | recorded |
| P4 | 1952-1.6 | Changes from previous versions | recorded |
| P4 | 1952-2.1 | Overall conventions | recorded |
| P4 | 1952-2.2 | File format | encoded |
| P4 | 1952-2.3 | Member format | recorded |
| P4 | 1952-2.3.1 | Member header and trailer | recorded |
| P4 | 1952-2.3.1.1 | Extra field | recorded |
| P4 | 1952-2.3.1.2 | Compliance | encoded |
| P4 | 1952-3 | References | recorded |
| P4 | 1952-4 | Security Considerations | recorded |
| P4 | 1952-5 | Acknowledgements | recorded |
| P4 | 1952-6 | Author's Address | recorded |
| P4 | 1952-7 | Appendix: Jean-Loup Gailly's gzip utility | recorded |
| P4 | 1952-8 | Appendix: Sample CRC Code | recorded |
