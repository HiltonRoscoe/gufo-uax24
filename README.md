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

## Event-B

Read with `skills/eventb-spec-reading/SKILL.md` against Unicode Standard Annex #24, Unicode Script Property, revision 41, 2026-08-28, in `references/tr24-41.html`. No corrigendum of revision 41 is pinned. `references/iso15924-codes.html` is the alphabetical code list that annex cites. It is not a coverage leaf.

The closure document for a leaf whose `cov:addressedBy` term is declared in `ontology/script.ttl` is `https://hiltonroscoe.com/ns/gufo/uax24#script`. That document imports `https://hiltonroscoe.com/ns/gufo/uax24#`, which imports gUFO and markup. It does not import the Unicode Standard, UAX #41, UAX #44, ISO 15924, UTS #10, UTS #18, UTS #39, UTS #46, UTR #36, or the stability policies. `ontology/references.ttl` records citations and is not an import. No `markup:alignsWith` triple is stated. Markup contributes `markup:FormalLanguage` and `markup:Constraint`. This ontology does not import a markup theory.

A leaf with no `cov:addressedBy` is recorded when no class in a document of the required kind carries that clause number. The only such document is `ontology/script.ttl`: an `owl:Ontology` that declares classes and properties. `ontology/foundational.ttl` declares annotation properties only. `ontology/script-shapes.ttl` is a SHACL shape and not an `owl:Ontology`. A-box files and `ontology/references.ttl` are excluded by name. Clause 3.1 has no `cov:addressedBy`. `uax24:ScxWellFormedness` carries clause number 3.1 in the script module, so that module is its closure document. The leaves with neither an addressed term nor a class for the clause number are 1.3, 1.4, 2.4, 4.1, 4.2, 4.3, 5.1, 5.2, 5.4, 5.5, and 5.7. The headings of sections 2, 4, and 5 are not leaves, and neither are the acknowledgements, the references, or the modifications. Each of those sentences is recorded against `https://hiltonroscoe.com/ns/gufo/uax24#script`. The procedure stops. It does not pick that module in order to reach `uax24:Script`, `uax24:ScriptValue`, or `uax24:CodePoint`.

No remaining passage is a transition. A Script value inheres in the code point. The assignment principles and the Script_Extensions principles are closed enumerations. A later change of a value names more than one after-state and does not choose. There is no abstract machine, no refinement, no Camille text, and no `eventb/` registry. Ontology text stays CC BY 4.0.

### Passages with a closure

| Clause | Reading |
|---|---|
| 1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#Script; class: Classification; claim: subclass http://purl.org/nemo/gufo#AbstractIndividual.` A script is a collection of letters and other signs that share a graphological history and that a writing system uses, in full or as a subset. Relatedness, borrowing, and accidental similarity are facts about those collections. A writing system may use several scripts at once; the scripts are present together. |
| 1, change of script | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#Script; class: Undetermined; claim: unresolved.` Some languages have competing writing systems, and some change script between periods. The Turkish example names Arabic and then Latin. The annex chooses no single after-state for a language. |
| 1.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptClassificationPurpose; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#ScriptClassificationPurpose.` Bibliographical, graphological, orthographical, collation-grouping, and script-run classification are the closed set of purposes. A graphological classification may treat a historic stage as a variant of an ancestor. This annex gives that stage its own script identity. |
| 1.1, 2.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptVarietyCode; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#Script.` Fraktur and Gaelic are presentation styles of Latin. Latf and Latg are bibliographic variety codes. They are not Script property values. |
| 1.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptIdentity; class: Undetermined; claim: unresolved.` A borrowed letter is often encoded again as a distinct character of the borrowing script. For punctuation the annex may instead mark common use, or document a subset of scripts. It does not choose one of those outcomes. |
| 1.5 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#CharacterProperty; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#CharacterProperty.` The annex specifies Script and Script_Extensions. `uax24:ScriptPropertySpecification` is that rule-set, a subclass of `markup:FormalLanguage`. |
| 1.5, 2.1, 3, 5.6 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#CodePoint; class: Classification; claim: cardinality https://hiltonroscoe.com/ns/gufo/uax24#hasScript.` Every code point has one Script value, and one Script_Extensions set. Two lookalikes, such as the two micro signs, are two code points and can carry two different Script values. |
| 2.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ImplicitScriptValue; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#ImplicitScriptValue.` Common, Inherited, and Unknown are the three implicit values. Inherited means the character is treated as having the Script value of a preceding base; that meaning belongs to the individual, and the stored value stays Inherited. Common is the other multi-script value. Unknown covers unassigned, private-use, noncharacter, and surrogate code points, and an unlisted code point has Unknown. Explicit values name one script. The explicit catalog grows, so it is not a second closed enumeration. `uax24:ScriptValue` is the union of the implicit and explicit values. |
| 2.1, joiners | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue; class: Undetermined; claim: unresolved.` For U+200C and U+200D outside a combining sequence, the annex says special inheritance rules exist for text-run processing and does not state an after-state. |
| 1.6, 3 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#OutOfContextUse; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#AssignmentPrinciple.` Pedagogical, mathematical, scientific, scholarly, and phonetic uses are not a change of Script or Script_Extensions value. Script_Extensions records customary modern use and does not cover that technical use. |
| 2.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptCode; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue.` A four-letter ISO 15924 code is not a Script property value. The registry grows, so the class is not a closed copy of every row. A matching short name names one Script value. |
| 2.2, mixes | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#MixedScriptCode; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue.` Jpan, Kore, Hanb, and Hntl name a mix. They are not one Script value, and they are not every character of those scripts. Where Latin is in the mix, the annex says it is generally a limited subset and does not list that subset. |
| 2.2, aliases | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uax24#legacyShortAlias.` A replaced private-use short name is kept as an alias. Qaai remains a legacy short alias of Inherited; Zinh is the preferred short name. |
| 2.2, Q names | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptCode; class: Undetermined; claim: unresolved.` Private-use codes that start with Q are likely to change. The annex does not name the replacement. |
| 2.3 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#AssignmentPrinciple; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#AssignmentPrinciple.` Single-script use, predominant use, the inherited-mark case, and otherwise Common are the four principles. Each states the Script value the character has. Predominant use is an estimate of frequency, and an explicit value in an edge case is a committee judgment that the value is a reasonable default. Those judgments choose which principle applies. Braille receives an explicit value even though it is not a script in the same sense as Latin or Greek. |
| 2.3, later change | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue; class: Undetermined; claim: unresolved.` A Script value may change as more usage is collected. The annex allows another explicit script, Common, Inherited, or a move from an implicit value to an explicit one, and it does not choose among them. |
| 2.5 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptPropertyAlias; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uax24#longAlias.` Each Script value has a long alias and a preferred short alias. The aliases are unique in their namespace and are the identifiers for that value. The same value has `uax24:shortAlias`. |
| 2.5, matching | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Loose matching ignores case, spaces, hyphens, and underscores, by the rules of UAX #44. This repository cites that annex and imports no ontology for it. |
| 2.6 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptNameSense; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#ScriptNameSense.` The withdrawn term script name has four informal senses: an orthographic name, a writing variety, a designator synonym, and a long-alias synonym. None is a Script property value. Where a precise term is required, the annex prefers script value or script designator. |
| 2.6, designator | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptDesignator; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#ScriptValue.` A script designator is not the Script property value, even when the strings correspond. The inventory of character and block names is the cited character database. |
| 2.7 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#CompatibilitySymbol; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uax24#hasScript.` The East Asian compatibility symbols named in the annex stay Common, including when a compatibility decomposition contains characters of another script. The symbol is not that decomposition. Parenthesized and circled Hangul and Katakana symbols in the same range have those explicit values. Other widely shared symbols stay Common for the same reason. |
| 2.7, extents | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#CompatibilitySymbol; class: Undetermined; claim: unresolved.` An extent taken from the symbol differs from an extent taken after compatibility decomposition. The annex requires neither calculation. An implementation that wants the value preserved across that decomposition would tailor it, and no tailored value is stated. |
| 3, 3.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ImplicitScxSet; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#ExplicitScxSet.` An scx set is one non-empty set. It is either a single implicit value or one or more explicit values, and not both. An implicit set's only member is that implicit value. An explicit Script value of a code point is a member of its scx set. A set of several explicit values does not imply that the Script value is Common or Inherited. |
| 3.1, order | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptExtensionSet; class: Shape; claim: order.` The members of an scx set co-exist. Listing them alphabetically makes comparison easier. The shape is not a phase. |
| 3.1, judgment | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptExtensionSet; class: Undetermined; claim: unresolved.` No formal rule says when another script must be added to an assigned character's set. The decision is a committee judgment on the information then available. A singleton explicit set on a Common or Inherited character may gain further members later, and the annex does not name them. |
| 3.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScxAssignmentPrinciple; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax24#ScxAssignmentPrinciple.` Widespread implicit use, a small enumerable mix, and the singleton of the Script value are the three principles. Each states the set the character has. |
| 3.2, later change | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ScriptExtensionSet; class: Undetermined; claim: unresolved.` An scx set may be adjusted because the Script value changed or because the character is used with more or fewer scripts. The annex does not choose the resulting set. |
| 5.3, runs | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#ExplicitScxSet; class: Shape; claim: order.` A prolonged-sound mark continues a run only for scripts in its set, and it does not continue a Latin run. The characters of the run are present together. The shape is not a phase. |
| 5.3, spoofing | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Mixed-script detection for the same mark is the UTS #39 and UTS #46 note. Both are citations. Neither ontology is imported. |
| 5.3, expressions | `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax18#.` A pattern such as a Script_Extensions match is a regular expression. UTS #18 is cited in `ontology/references.ttl` and is not imported. |
| 5.6 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#NonScriptSubset; class: Classification; claim: disjoint https://hiltonroscoe.com/ns/gufo/uax24#Script.` The Script partition does not single out every useful subset. Mathematical notation is one such subset. It is not a script. |
| 5.6, isolated letters | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax24#NonScriptSubset; class: Undetermined; claim: unresolved.` Greek letters used in isolation in scientific text are generally not to be treated as ordinary Greek prose. The annex chooses no other treatment. |

### Recorded because the clause has no closure document

Each row is recorded against `https://hiltonroscoe.com/ns/gufo/uax24#script`. The procedure stops before a table class.

| Clause | What the edition says |
|---|---|
| 1.3 | A block is a contiguous range in the character database. The same script can occupy several blocks, and one block can hold several scripts. Block names are a poor substitute for script identity. No block class is declared here. |
| 1.4 | Text processing breaks a string into stretches that are treated as one script, and collation groups letters by script. The run is an order of neighboring characters. Collation is the UTS #10 citation. |
| 2, heading | The heading names the Script property and adds no enabling condition and no after-state. |
| 2.4 | A script designator is a prefix of a character name or a block name. The names are unique under the stated character-name rules. Digits do not occur in the designators used in character names. Block-name designators are close to those prefixes and are not the same strings. The name list is not imported. The distinction between a designator and a Script value is the classification of clause 2.6. |
| 4, heading | The data files live in the Unicode Character Database. The sentence points at that database. |
| 4.1 | Scripts.txt is a semicolon-separated list of code points or ranges and one Script value. The comment carries a general category and a name. A code point the file does not list has Unknown, which is the classification of clause 2.1. |
| 4.2 | ScriptExtensions.txt uses the same range field and a space-separated list of short Script values. A code point the file does not list has a singleton of its Script value. From Version 16.0 the rows are in code point order. The file is the cited database. |
| 4.3 | PropertyValueAliases.txt lists the long and short names. Comparison is case-insensitive, and hyphen and underscore are optional. Alphabetical order is a convenience. The aliases themselves are the classification of clause 2.5. |
| 5, heading | The heading introduces implementation notes and adds no enabling condition and no after-state. |
| 5.1 | A program that finds a script run resolves Common from the surrounding characters. A heuristic that copies the preceding character is not always a good result for paired punctuation. Quotation marks do not show from the code alone whether they open or close, and a character that usually pairs may also stand alone. |
| 5.2 | A boundary should not fall between a combining mark and its base, and the mark should take the base's script. The annex recommends giving every character of a combining sequence the script of the first character, and it also describes taking the first character that is neither Inherited nor Common, otherwise Common. It says exceptional display may still be required. The procedure stops before a general category or a grapheme cluster can be named as a carrier. |
| 5.4 | Regular expressions that test Script are the UTS #18 citation. The sample patterns include Common and Inherited with a specific script, and general categories the closure does not declare. Script and Script_Extensions values are not stable across Unicode versions, so they are the wrong tool for a fixed set of characters. |
| 5.5 | Rendering rules differ by script. In the absence of an explicit rule, the Script value is a first approximation: the text is partitioned into homogeneous stretches after Common and Inherited are resolved, and each stretch uses that script's rules. |
| 5.7 | Mixed-script confusables can be shown to a user by color, highlighting, or a boundary. The same risk exists inside one script, including ASCII. A fuller check uses general categories and lists of individual characters. The account is the UTR #36 citation. Neither that report nor a confusable class is imported. |
| Acknowledgements, references, modifications | These sections name contributors, the cited documents, and the changes from the previous revision. They state no enabling condition and no after-state. |
