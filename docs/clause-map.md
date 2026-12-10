# Clause-to-phase map

Unicode Standard Annex #24, Unicode Script Property, revision 41, 2026-08-28, Unicode 18.0.0. No corrigendum of this revision is pinned. The previous revision, tr24-39, is not the pin.

Pinned copies:

- `references/tr24-41.html` — this version of the annex. The undated latest URL is not the pin.
- `references/iso15924-codes.html` — the alphabetical four-letter code list at `http://www.unicode.org/iso15924/iso15924-codes.html`. UAX #41 revision 38 names the bibliographic standard as ISO 15924:2004. The registry grows, so the ontology does not copy every row.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | The spine, `http://purl.org/nemo/gufo#` |
| markup | Import | The spine, `https://hiltonroscoe.com/ns/gufo/markup#`. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| This annex | Host specification | `uax24:annex24` is `markup:NormativePublication` and `markup:HostSpecification`. The rule-set is `uax24:ScriptPropertySpecification`, a subclass of `markup:FormalLanguage` |
| ISO 15924:2004 | T4 | `uax24:iso15924`. No ontology of that standard is imported. `uax24:ScriptCode` is this annex's account of the four-letter codes |
| The Unicode Standard, Version 18.0.0, and the undated latest URL | T4 | `uax24:unicodeStandard`. gufo-unicode-core has no ontology, so `https://hiltonroscoe.com/ns/gufo/unicode#` is not imported |
| UAX #41 revision 38, 2026-10-01 | T4 | `uax24:uax41`. The annex links tr41-38.html. A catalog key is not a script value. The ontology is not imported |
| UAX #44 for Unicode 18.0.0 | T4 | `uax24:uax44`. No character-database class is declared |
| UTS #10, latest URL and Version 18.0 tr10-55.html | T2 | `ontology/references.ttl`. Modeled edition: Version 18.0.0, Revision 55, 2026-08-31, at `https://hiltonroscoe.com/ns/gufo/uax10#`. Not imported. Not a subclass. Not `markup:alignsWith` |
| UTS #18, undated latest URL | T2 | `ontology/references.ttl`. Modeled edition: revision 25, 2025-01-16, at `https://hiltonroscoe.com/ns/gufo/uax18#`. Not imported. Not a subclass. Not `markup:alignsWith` |
| UTS #39, UTS #46, UTR #36, character-encoding stability policies | T4 | `uax24:uts39`, `uax24:uts46`, `uax24:utr36`, `uax24:stabilityPolicy`. Not imported |
| Grove, XDM, the function library, serialization | T1 matches nothing | Not imported |

No `markup:alignsWith` triple is stated. The property stays the markup IRI.

How a class uses gUFO is recorded in `gufo-harness/docs/gufo-use-rules.md`. Every domain class is an abstract individual (`gufo:AbstractIndividualType`). None is a `gufo:Kind` of `gufo:Object`.

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class |
| P2 | `ontology/script.ttl` | 1, 1.1–1.6, 2.1–2.7, 3, 3.1, 3.2, 4.1–4.3, 5.1–5.7 |

Section 2's heading, section 4's one-sentence pointer, and section 5's one-sentence introduction are not leaves. Acknowledgements, references, and the modifications list are unnumbered and are not leaves.

| Leaf | Status | Term |
|---|---|---|
| 1 | encoded | `Script` |
| 1.1 | encoded | `ScriptClassificationPurpose` |
| 1.2 | encoded | `ScriptIdentity` |
| 1.3 | recorded | Blocks stay in the cited character database |
| 1.4 | recorded | A script run is an order OWL 2 DL does not state. Collation is the UTS #10 citation |
| 1.5 | encoded | `CharacterProperty`, `ScriptPropertySpecification` |
| 1.6 | encoded | `OutOfContextUse` |
| 2.1 | encoded | `ScriptValue`, `UnlistedCodePoint` |
| 2.2 | encoded | `ScriptCode` |
| 2.3 | encoded | `AssignmentPrinciple` |
| 2.4 | recorded | Designators are prefixes of character and block names that are not imported |
| 2.5 | encoded | `ScriptPropertyAlias` |
| 2.6 | encoded | `ScriptNameSense`, `ScriptDesignator` |
| 2.7 | encoded | `CompatibilitySymbol` |
| 3 | encoded | `ScriptExtensionSet` |
| 3.1 | shacl-encoded | `ExplicitValueInScxShape` |
| 3.2 | encoded | `ScxAssignmentPrinciple` |
| 4.1 | recorded | `Scripts.txt` rows are not stated in OWL 2 DL. The Unknown default is clause 2.1 |
| 4.2 | recorded | `ScriptExtensions.txt` rows are not stated in OWL 2 DL. The set shape is clause 3 |
| 4.3 | recorded | `PropertyValueAliases.txt` rows are not stated in OWL 2 DL. Aliases are clause 2.5 |
| 5.1 | recorded | Resolving Common is an ordered walk |
| 5.2 | recorded | Resolving a nonspacing mark reads a general category that is not declared here |
| 5.3 | encoded | `ExplicitScxSet` |
| 5.4 | recorded | Regular expressions are the UTS #18 citation |
| 5.5 | recorded | Font fallback is an implementation procedure |
| 5.6 | encoded | `NonScriptSubset` |
| 5.7 | recorded | Spoofing is the UTS #39 and UTR #36 citations |

The explicit script catalog is open. Named individuals are the scripts in the annex's comparison with ISO 15924, not every registry row.
