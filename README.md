# `.lux` — The LightBooks Format

**Version:** 0.1.0-draft
**Status:** Draft for Review
**Editor:** Charles, Thread & Signal LLC
**Date:** 2026-04-28
**License:** CC-BY-4.0 (spec) / Apache-2.0 (reference implementations)

---

## Abstract

`.lux` ("LightBooks") is a plain-text document format that extends CommonMark Markdown with a typed-block layer, stable block addressing, declarative provenance, and verification contracts. It is designed for documents whose audience includes both humans and AI agents as first-class consumers. The format is a strict superset of CommonMark: any valid `.lux` file is also a valid Markdown file, though Markdown-only renderers will not surface the additional semantics.

The name reflects the design intent: the rendered form *illuminates* latent structure (dependencies, provenance, citations) that conventional Markdown hides.

---

## 1. Goals and Non-Goals

### 1.1 Goals

1. **Plain-text source of truth.** Authors edit `.lux` files in any text editor without specialized tooling.
2. **Block-level addressability.** Every semantically meaningful unit has a stable identifier that survives reordering.
3. **Typed semantics.** A small, opinionated vocabulary of block types (`claim`, `definition`, `proof-step`, `code`, etc.) enables structural reasoning.
4. **Provenance.** Authorship, timestamps, model attribution, and edit history attach to individual blocks.
5. **Verification contracts.** Code blocks can declare expected outputs; claims can declare dependencies. A document knows when it is stale.
6. **Composability.** One document may transclude blocks from another, with optional revision pinning.
7. **Graceful degradation.** Markdown-only tools render `.lux` as readable, if structurally flat, prose.
8. **AI-write-back safety.** The format is designed so that AI edits can be expressed as block-level operations rather than freeform diffs, preserving attribution at granularity.

### 1.2 Non-Goals

1. **Replacing notebooks.** `.lux` is not Jupyter, marimo, or Pluto. It declares verification contracts; it does not specify an execution runtime.
2. **Full ontological coverage.** The block-type vocabulary is deliberately small. RDF/OWL-style universal modeling is out of scope.
3. **A new markup syntax.** All block content uses CommonMark. The format adds *containers and metadata*, not new inline syntax.
4. **A storage backend.** `.lux` is a file format. Persistence, sync, and collaboration are tooling concerns.

---

## 2. Terminology

The keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are interpreted as in RFC 2119.

- **Document** — a single `.lux` file.
- **Block** — a contiguous unit of content with an identity. Blocks are either *typed blocks* (delimited by `:::` fences) or *implicit Markdown blocks* (paragraphs, headings, lists, code fences, etc., as defined by CommonMark).
- **Typed block** — a block opened by a `:::` fence with a type name and optional attributes.
- **Slug** — a human-authored identifier for a block (e.g., `prime-gap-def`).
- **ULID** — the canonical machine identifier (Universally Unique Lexicographically Sortable Identifier, RFC-equivalent).
- **Front matter** — the YAML metadata block at the start of a document.
- **Manifest** — the derived index of blocks, dependencies, and IDs maintained by tooling in `.lux/cache/`.

---

## 3. Document Structure

A `.lux` document consists of, in order:

1. An optional **front matter** block (YAML, fenced by `---`).
2. Zero or more **content blocks**, which are either typed blocks or CommonMark blocks.

```
document       = [ front_matter ] , { content_block } ;
front_matter   = "---" , LF , yaml_body , "---" , LF ;
content_block  = typed_block | markdown_block ;
```

### 3.1 Front Matter

Front matter **MUST** be valid YAML. The following keys are reserved:

| Key | Type | Required | Description |
|---|---|---|---|
| `lux` | string | yes | Spec version this document targets (e.g., `"0.1"`). |
| `id` | string | yes | Document-level slug. Must match `[a-z0-9][a-z0-9-]*`. |
| `title` | string | yes | Human-readable title. |
| `authors` | list of strings | no | Author identifiers (email, handle, or DID). |
| `created` | RFC 3339 timestamp | no | Document creation time. |
| `modified` | RFC 3339 timestamp | no | Last modification time. |
| `stability` | enum | no | One of `draft`, `stable`, `frozen`. Default: `draft`. |
| `abstract` | string | no | Short summary, used by renderers and search. |

Implementations **MUST** preserve unknown keys round-trip. Implementations **MAY** define namespaced extension keys using a vendor prefix (e.g., `x-thread-signal-revision`).

### 3.2 Content Blocks

Content between typed-block fences is parsed as CommonMark. Typed blocks **MAY** contain other typed blocks (nesting is permitted; see §4.4).

---

## 4. Typed Blocks

### 4.1 Fence Syntax

A typed block opens with three or more colons, a type name, and an optional brace-delimited attribute list. It closes with a matching number of colons on a line by itself.

```
:::TYPE [{ATTRS}]
BODY
:::
```

Formal grammar (ABNF):

```abnf
typed-block    = open-fence LF body close-fence
open-fence     = colons SP type [ SP attrs ] LF-or-EOF
close-fence    = colons LF-or-EOF
colons         = 3*":"      ; opening and closing fences MUST use the same count
type           = 1*( ALPHA / DIGIT / "-" )
attrs          = "{" attr-list "}"
attr-list      = attr *( WSP attr )
attr           = key "=" value
key            = 1*( ALPHA / DIGIT / "_" / "-" )
value          = bare-value / quoted-value / list-value
bare-value     = 1*( ALPHA / DIGIT / "_" / "-" / "." / ":" / "/" )
quoted-value   = DQUOTE *( %x20-21 / %x23-7E / escape ) DQUOTE
list-value     = "[" [ value *( "," WSP value ) ] "]"
escape         = "\" ( DQUOTE / "\" / "n" / "t" )
body           = *( content-line / nested-block )
```

#### Examples

```lux
::: claim {id=c1 confidence=0.85}
The spectral density of prime gaps exhibits structure beyond Poisson.
:::

::: code {id=k1 lang=python verifies=p1}
import numpy as np
spectrum = np.fft.fft(np.diff(primes))
:::
```

### 4.2 Reserved Block Types

Implementations **MUST** recognize the following types. Unknown types **MUST** be preserved and rendered as generic typed blocks; they **MUST NOT** cause parse failure.

| Type | Purpose |
|---|---|
| `claim` | A defeasible assertion. Carries `confidence` and `depends_on`. |
| `definition` | Introduces a term. Carries `term`. |
| `assumption` | A premise taken as given. |
| `theorem` | A proven proposition. |
| `lemma` | A subsidiary proven proposition. |
| `corollary` | A proposition that follows from a theorem. |
| `proof-step` | A unit of reasoning. Carries `of` (target claim/theorem) and `method`. |
| `hypothesis` | A testable conjecture. |
| `experiment` | A described or executed empirical procedure. |
| `code` | A code listing. Carries `lang`, optional `verifies`, optional `expects`. |
| `output` | The output of a code block. May be machine-generated. |
| `citation` | An external reference. Carries `supports` and a citation body (BibTeX, CSL-JSON, or DOI). |
| `figure` | An image, diagram, or other visual. Carries `src` and `caption`. |
| `table` | A structured data table (Markdown table inside). |
| `note` | An informal aside. |
| `todo` | An unfinished item. |
| `question` | An open question. |
| `include` | A transclusion of another block. Carries `from` and optional `rev`. |
| `aside` | Editorial commentary not part of the main argument. |

### 4.3 Reserved Attributes

The following attribute keys are reserved at the typed-block level and **MUST** be interpreted consistently across implementations:

| Key | Type | Applies To | Description |
|---|---|---|---|
| `id` | slug | all | Block identifier (see §5). |
| `depends_on` | list of refs | `claim`, `theorem`, `proof-step` | Block IDs whose validity this block presupposes. |
| `verifies` | ref | `code` | Block this code is intended to verify. |
| `expects` | string or hash | `code` | Expected output identifier or content hash. |
| `confidence` | float in `[0, 1]` | `claim`, `hypothesis` | Author's stated confidence. |
| `supports` | list of refs | `citation` | Blocks supported by this citation. |
| `of` | ref | `proof-step` | The claim or theorem this step contributes to. |
| `method` | string | `proof-step`, `experiment` | Identifier for the technique used. |
| `term` | string | `definition` | The term being defined. |
| `lang` | string | `code` | Source language identifier (BCP 47-style preferred for natural language; ISO-style or ecosystem-conventional for code). |
| `from` | ref | `include` | The transclusion source. |
| `rev` | hash | `include` | Pinned revision of the transcluded block. |
| `author` | string | all | Original author of the block. |
| `created` | RFC 3339 | all | Block creation time. |
| `edited_by` | list | all | Append-only edit history (see §6). |
| `status` | enum | `claim`, `todo`, `question` | One of `open`, `verified`, `refuted`, `done`, `wontfix`. |
| `tags` | list of strings | all | Free-form classification. |
| `visibility` | enum | all | One of `public`, `internal`, `private`. Default: `public`. |

Vendor-specific attributes **MUST** use an `x-` prefix and **MUST** be preserved round-trip.

### 4.4 Nesting

Typed blocks **MAY** nest. The outer fence **MUST** use strictly more colons than the deepest inner fence. Implementations **SHOULD** report an error if this constraint is violated.

```lux
:::: theorem {id=t1}
::: proof-step {id=p1 of=t1}
By construction...
:::
::: proof-step {id=p2 of=t1}
By induction on n...
:::
::::
```

### 4.5 Block Bodies

The body of a typed block is parsed as CommonMark unless the type is `code`, in which case the body is treated verbatim. Implementations **MAY** define additional verbatim types via configuration; the default verbatim set is `{ code, output }`.

---

## 5. Identity and References

### 5.1 Block Identifiers

Every typed block has an identifier. Identifiers are either:

- **Author-supplied slugs** matching `[a-z0-9][a-z0-9-]{0,63}`, or
- **Tool-generated ULIDs** when the author omits `id`.

Slugs **MUST** be unique within a document. Implementations **MUST** report a parse error on slug collision.

Implementations **MUST** maintain a canonical ULID for every block in `.lux/cache/idmap.json`. The slug is the source of truth in the file; the ULID is the implementation detail used for cross-document reference stability when slugs are renamed.

#### Slug Renaming

When a slug is renamed in the source file, the canonical ULID **MUST** remain unchanged. Tools **SHOULD** offer a `lux rename` operation that updates all in-document references atomically.

### 5.2 References

Block references take three forms:

| Form | Meaning |
|---|---|
| `c1` | In-document reference to the block with slug `c1`. |
| `lux://document-id#block-id` | Cross-document reference. |
| `ulid:01HXYZ...` | Direct ULID reference (rare in source; common in serialized ASTs). |

Cross-document references **MUST** resolve via the implementation's configured search path. Unresolved references are not parse errors but **SHOULD** be surfaced by `lux check`.

### 5.3 The `lux://` URI Scheme

```
lux-uri    = "lux://" doc-id [ "#" block-id ] [ "?" rev "=" hash ]
doc-id     = slug
block-id   = slug | ulid
hash       = "sha256:" 64HEXDIG | "sha512:" 128HEXDIG
```

Pinned references **SHOULD** use `?rev=sha256:...` to reference a specific revision of a block by content hash.

---

## 6. Provenance and Edit History

### 6.1 The `edited_by` Field

The `edited_by` attribute is an append-only list of edit records. Each record is an object with the following shape:

```yaml
edited_by:
  - actor: charles@thread-signal
    at: 2026-03-14T09:22:00Z
    op: create
  - actor: claude-opus-4.7
    at: 2026-04-12T17:05:00Z
    op: refine
    session: conversation:abc123
    approved_by: charles@thread-signal
  - actor: charles@thread-signal
    at: 2026-04-12T17:30:00Z
    op: review
```

For inline use within a brace attribute list, the record list **MAY** be elided in favor of a reference to a sidecar history file. Implementations **MUST** support both forms.

### 6.2 Operation Vocabulary

Reserved operation names: `create`, `refine`, `replace`, `annotate`, `review`, `approve`, `revert`. Implementations **MAY** define vendor operations using an `x-` prefix.

### 6.3 AI Edit Discipline

When an AI agent edits a `.lux` document, every edit **MUST** be expressible as one of:

- `insert(after=block_id, content=...)` — insert a new block.
- `replace(id=block_id, content=...)` — replace an existing block's body, preserving its ID.
- `annotate(id=block_id, key=..., value=...)` — modify a single attribute.
- `delete(id=block_id)` — remove a block.

This is the **block-level operation contract**. AI tooling that produces freeform textual diffs against a `.lux` file is non-conforming. The contract exists so that every AI contribution carries an automatic, granular `edited_by` entry without requiring after-the-fact heuristics to reconstruct authorship.

---

## 7. Verification

### 7.1 Verification Contracts

A `code` block **MAY** declare `verifies=<ref>` and `expects=<output-ref-or-hash>`. The semantics are:

- The code, when executed in its declared `lang`, produces output.
- That output, when canonicalized, has a hash matching `expects` or matches the body of the referenced `output` block.
- The block referenced by `verifies` is considered *verified by execution* if the contract holds.

### 7.2 Execution Model

`.lux` does **not** specify an execution runtime. The format declares contracts; runtimes are configured per-implementation. The reference CLI (`lux verify`) **SHOULD** support pluggable backends:

- A null backend that reports all code blocks as unverified.
- A subprocess backend that invokes a configured interpreter.
- A container backend that runs the code in a sandboxed image.
- A Nix-derivation backend that runs the code in a hermetic environment.

Implementations **MUST** make verification execution opt-in. Parsing or rendering a `.lux` document **MUST NOT** execute code.

### 7.3 Output Canonicalization

When computing hashes for `expects`, implementations **MUST**:

- Use UTF-8 encoding.
- Normalize line endings to LF.
- Strip a single trailing LF, if present.
- Compute SHA-256 by default.

### 7.4 Staleness Propagation

A claim is **stale** if any of its `depends_on` blocks has been modified more recently than the claim's last `review` operation. `lux check` **SHOULD** report stale claims.

---

## 8. Transclusion

### 8.1 The `include` Block

```lux
::: include {from="lux://orders-of-primes#prime-gap-def" rev=sha256:9e1a...}
:::
```

The body of an `include` block **SHOULD** be empty in source form. Renderers materialize the transcluded content at render time. If the body is non-empty, it is treated as a *fallback* shown when the source is unresolvable.

### 8.2 Pinning

If `rev` is present, the transcluded block's content hash **MUST** match. A mismatch is an error reported by `lux check`. If `rev` is absent, the transclusion floats to the latest available revision.

Documents with `stability: frozen` in front matter **MUST NOT** contain unpinned transclusions; `lux check` **MUST** report this as an error.

### 8.3 Bidirectional Back-References

Renderers **SHOULD** present "this block is transcluded by..." back-references when the source manifest is available. The format does not require these to be stored in the source file; they are derived from the manifest.

---

## 9. Markdown Compatibility

### 9.1 Degradation

A CommonMark-only renderer encountering a `.lux` document will:

- Render front matter as a code block or as nothing, depending on its YAML handling.
- Render typed-block fences as Pandoc-style fenced divs (visible if styled, transparent otherwise).
- Render block bodies normally.

The user-visible result is a flat document missing dependency annotations and verification status, but containing all prose content.

### 9.2 Pandoc Round-Tripping

`.lux` typed blocks are syntactically compatible with Pandoc's `fenced_div` extension. A Pandoc-based pipeline may parse `.lux` documents directly with `--from=markdown+fenced_divs+attributes`. Round-trip fidelity through Pandoc is **NOT** guaranteed at this version of the spec; reference implementations **SHOULD** preserve attribute order and unknown keys, but Pandoc may normalize them.

### 9.3 Inline Syntax

`.lux` adds **no** new inline syntax. Inline references to blocks use ordinary Markdown links:

```markdown
As shown in [the prime gap definition](#prime-gap-def), ...
```

---

## 10. The Manifest

### 10.1 Purpose

The manifest is a derived index maintained by tooling at `.lux/cache/manifest.json`. It is **not** part of the source document. It exists to make queries fast and to support cross-document operations.

### 10.2 Shape

```json
{
  "version": "0.1",
  "documents": {
    "orders-of-primes": {
      "path": "papers/orders-of-primes.lux",
      "blocks": {
        "c1": {
          "ulid": "01HXYZ...",
          "type": "claim",
          "hash": "sha256:...",
          "depends_on": ["d1", "d2"],
          "transcluded_by": ["lux://leonidas-v2#background"]
        }
      }
    }
  }
}
```

### 10.3 Regeneration

The manifest **MUST** be regenerable from source files alone. Tools **MUST** treat the manifest as a cache; deleting it **MUST NOT** lose information.

---

## 11. The MCP Surface

`.lux` is designed to be served to AI agents over the Model Context Protocol. A conforming MCP server **SHOULD** expose at minimum:

| Tool | Purpose |
|---|---|
| `lux.get_block(ref)` | Fetch a single block with its attributes. |
| `lux.list_blocks(filter)` | List blocks matching filter (type, status, tags, etc.). |
| `lux.dependents(ref)` | List blocks that depend on the given block. |
| `lux.unverified_claims(threshold)` | List claims with confidence above threshold and no successful verification. |
| `lux.insert(after, content)` | Insert a new block. |
| `lux.replace(id, content)` | Replace block content. |
| `lux.annotate(id, key, value)` | Modify an attribute. |
| `lux.delete(id)` | Delete a block. |

The mutation tools **MUST** record AI authorship in `edited_by` automatically; the agent does not need to do so explicitly.

---

## 12. Reference Implementation

### 12.1 The `lux` CLI

Reference subcommands:

| Command | Behavior |
|---|---|
| `lux fmt FILE` | Canonicalize whitespace and attribute ordering. |
| `lux check FILE` | Validate IDs, dependency graph, citations, transclusions. |
| `lux verify FILE` | Execute code blocks per their contracts. |
| `lux render FILE --to=html\|pdf\|md` | Render to target format. |
| `lux graph FILE` | Emit dependency DAG as DOT. |
| `lux ast FILE` | Emit canonical JSON AST. |
| `lux rename FILE OLD NEW` | Atomically rename a block slug across references. |
| `lux serve` | Run the MCP server. |

### 12.2 Conformance Levels

- **Level 1 (Reader):** Parses any conforming `.lux` document, preserves unknown blocks and attributes round-trip, emits AST.
- **Level 2 (Renderer):** Level 1 plus rendering to at least one target (HTML, PDF, or plain Markdown).
- **Level 3 (Verifier):** Level 2 plus verification execution and staleness reporting.
- **Level 4 (Editor):** Level 3 plus block-level mutation operations with `edited_by` enforcement.

---

## 13. Worked Example

```lux
---
lux: "0.1"
id: orders-of-primes
title: Orders of Primes — Spectral Structure in Gap Sequences
authors: [charles@thread-signal]
created: 2025-11-02T10:00:00Z
modified: 2026-04-28T14:00:00Z
stability: draft
abstract: A DFT-based analysis of prime gap sequences reveals
  spectral peaks inconsistent with a Poisson null model.
---

# Introduction

The distribution of primes is famously irregular but not random.
This paper investigates a specific structural claim about gaps.

::: definition {id=prime-gap term="prime gap"}
The prime gap $g_n$ is the difference $p_{n+1} - p_n$ between
consecutive primes.
:::

::: assumption {id=a1}
The Riemann Hypothesis is **not** assumed.
:::

::: claim {id=spectral-structure confidence=0.85 depends_on=[prime-gap, a1]}
The spectral density of $\{g_n\}$ exhibits peaks at frequencies
corresponding to small prime moduli, beyond what a Poisson process
predicts at the same mean.
:::

::: code {id=compute-spectrum lang=python verifies=spectral-structure expects=spectrum-output}
import numpy as np
from sympy import primerange

primes = list(primerange(2, 10**6))
gaps = np.diff(primes)
spectrum = np.abs(np.fft.rfft(gaps - gaps.mean()))
peaks = np.argsort(spectrum)[-5:]
print(sorted(peaks.tolist()))
:::

::: output {id=spectrum-output}
[2, 3, 5, 7, 11]
:::

::: citation {id=zhang2014 supports=[spectral-structure]}
Zhang, Y. (2014). *Bounded gaps between primes.* Annals of
Mathematics, 179(3), 1121–1174. doi:10.4007/annals.2014.179.3.7
:::

::: include {from="lux://thread-signal-boilerplate#ip-retention"}
:::

::: todo {id=t1 status=open}
Extend analysis to $10^9$ and check stability of peak frequencies.
:::
```

---

## 14. Versioning and Stability

This document specifies version **0.1** of `.lux`. The following are explicitly *unstable* and may change in 0.2:

- The exact set of reserved block types.
- The shape of `edited_by` records.
- The MCP tool surface.
- Manifest schema.

The following are intended to be stable from 0.1 forward:

- The fence syntax (`:::` with attribute braces).
- The slug grammar.
- The `lux://` URI scheme.
- YAML front matter with the reserved keys listed in §3.1.

A document declares its target spec version in `lux:`. Implementations **MUST** refuse to perform mutating operations on documents whose declared version they do not support.

---

## 15. Security Considerations

- **Code execution.** Verification execution is unsafe by default. Implementations **MUST NOT** execute code without explicit user opt-in. Implementations **SHOULD** prefer sandboxed backends.
- **Transclusion.** Unpinned transclusions can change underfoot. Documents with legal or contractual significance **SHOULD** declare `stability: frozen` and pin all transclusions.
- **Provenance forgery.** `edited_by` entries are unsigned in this version. A future spec version will define optional cryptographic signing of edit records. Until then, `edited_by` is informational.
- **MCP write access.** MCP servers exposing mutation tools **MUST** be configurable to restrict the set of editable documents and actors.

---

## 16. Acknowledgments

`.lux` synthesizes design ideas from:

- Donald Knuth's WEB (1981), the original literate programming system, for the named-block model.
- Ted Nelson's Project Xanadu, for stable addressing and transclusion.
- Pandoc's fenced divs and attribute syntax, for the surface grammar.
- Org-mode, for typed structural blocks in plain text.
- Roam Research and Logseq, for block references in personal knowledge graphs.
- The Nix and Go module ecosystems, for content-addressed pinning.
- The Model Context Protocol, for the agent-facing surface.

---

## Appendix A: Reserved Words

The following identifiers are reserved and **MUST NOT** be used as user-defined block types or attribute keys without an `x-` prefix:

- All block type names listed in §4.2.
- All attribute keys listed in §4.3.
- Front matter keys listed in §3.1.

## Appendix B: File Extensions and Media Type

- Canonical extension: `.lux`
- Alternative extensions: `.lux.md` (for tools that key on `.md`).
- Provisional media type: `text/x-lux+markdown`.
- Encoding: UTF-8 (BOM **MUST NOT** be present).
- Line endings: LF preferred. Implementations **MUST** accept CRLF on read and **SHOULD** normalize to LF on write.

## Appendix C: Open Questions for 0.2

1. Should `edited_by` records support cryptographic signatures natively, or only via an out-of-band mechanism?
2. Should the format define a canonical inline syntax for typed spans (e.g., a sentence marked as a `claim` without promoting it to a block)?
3. Is bidirectional transclusion (back-edits propagating to source) within scope, or strictly an editor-tooling concern?
4. Should `include` support partial transclusion (a sub-range of a block) or only whole-block?
5. What is the right model for figures with multiple representations (SVG + PNG fallback + LaTeX source)?

— *End of specification.*
