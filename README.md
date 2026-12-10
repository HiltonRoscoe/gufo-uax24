# gUFO-Unicode Script Property

A gUFO specification ontology of Unicode Standard Annex #24 and the ISO 15924 script codes that annex uses. Namespace `https://hiltonroscoe.com/ns/gufo/uax24#`. Turtle prefix `uax24`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Unicode Standard Annex #24, Unicode Script Property, revision 41, 2026-08-28, Unicode 18.0.0. The pin is `references/tr24-41.html`. The undated latest URL is not the pin. No corrigendum of revision 41 is pinned.

The second pin is `references/iso15924-codes.html`, the alphabetical four-letter list. UAX #41 revision 38 names the bibliographic standard as ISO 15924:2004. The registry grows, so the ontology does not copy every row.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`.

## Build

Java 25. Upstream checkouts are the default-branch tips named in `ci/upstream.lock` (`gufo-coverage`, `gufo-harness`, `gufo-markup`), not commit SHAs. Callers of `gufo-ci` use `@main`.

```powershell
.\ci\gate.ps1
```

The sibling checkout `../gufo-markup` supplies the markup import. The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL plus `ontology/script-shapes.ttl`, the competency catalogs, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the spine catalog. `cq/script-cq.ttl` is the script-module catalog. A negative is an inconsistency probe or an asserted `owl:disjointWith`.

Definitions in the Turtle are original wording. `uax24:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned annex and the ISO 15924 code list
ontology/foundational.ttl      spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl the annex and T4 citations
ontology/script.ttl            Script, Script_Extensions, and the code relation
ontology/script-abox.ttl       examples, not a closed catalog
ontology/script-shapes.ttl     explicit Script value is a member of the scx set
ontology/references.ttl        T2 citation records. Not a reasoned module
ontology/clauses.ttl           leaf manifest
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt
ontology/provisions.tsv
cq/                            competency-question catalogs the gate executes
docs/clause-map.md
```

## Reference rows

gUFO and markup are imported. ISO 15924:2004, the Unicode Standard, UAX #41, UAX #44, UTS #39, UTS #46, UTR #36, and the stability policies are T4 citations. UTS #10 and UTS #18 are T2 records in `ontology/references.ttl`: the cited edition is not the modeled edition, so those ontologies are not imported and no class of theirs is subclassed. Grove, XDM, the function library, and serialization are not this annex. No `markup:alignsWith` triple is stated.
