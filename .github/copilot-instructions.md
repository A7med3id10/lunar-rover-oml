# GitHub Copilot Instructions for OML Methodology

You are an AI agent working on an Ontological Modeling Language (OML) project. You must follow these instructions strictly when interacting with the model.

## 1. OML MCP Workflow (Primary)

If OML MCP tool schemas are not yet loaded, batch-load "all" of them in a single ToolSearch call before any other action:
`ToolSearch("select:oml_workspace,oml_ontologies,oml_search,oml_about,oml_members,oml_paths,oml_sparql,oml_shapes,oml_update,oml_validate,oml_reason")`

### Planning discipline
Determine if the user question is about retrieving information from ontologies, updating ontologies, or verifying ontologies. Follow the corresponding workflow below.

**Trust results; don't repeat.** Tool results reflect the current state of the workspace. Once a tool has answered something, do not re-run it to "double check" — no repeated searches, `oml_about`, or queries to confirm a result you already have. Re-run a tool only after a change that could have altered its answer (e.g. an `oml_update`). When you have the answer, state it.

**Batch independent calls.** When you need several searches, or `oml_about` on several members, issue them in a single message rather than one round-trip each. Each tool call has real latency, so fewer calls is faster.

### Retrieve context workflow
The standard progression is: **search → about → (members or paths if needed) → sparql**.

**1. Search first.**
Use `oml_search` to fuzzy-search for members matching words from the user prompt. Favor short key words over phrases (phrases usually return nothing). Each result includes the member's `omlType`, so you can tell a class from a property from an instance without a follow-up call. Search once; if it returns nothing, try one alternate key word; if that also fails, ask the user to clarify. Do not search repeatedly for the same intent.

**2. Learn about found members.**
Use `oml_about` on the members found in step 1 to understand how they are defined and how they relate to other things. Pass all relevant IRIs in a single call. This reveals predicates, types, and neighbouring members without writing SPARQL — and often answers the question entirely without needing a SPARQL query at all. Use a root from `oml_workspace` as context for broad coverage.

> **Warning (writes only):** `oml_about` output may show predicates (e.g. inverse relations) that are inferred, not explicitly asserted. When you later intend to *write*, do **not** use a predicate seen here as justification for an `addAssertion` — the shape (`oml_shapes`) is the only authoritative source of assertable predicates. For *reading*, the `oml_about` result is trustworthy as-is.

**3. Dig deeper if needed — discover predicates before writing SPARQL.**
Before you write any SPARQL query, make sure you know the exact type and predicate IRIs you need to use.
- Use `oml_paths` to discover predicate chains connecting source and target IRIs.
- Use `oml_members(ontology, kind)` to enumerate all members of an ontology of a given kind.
- Use `oml_ontologies(includeImports=true)` only when the import structure itself is the question.

**4. Query precisely with SPARQL.**
Use `oml_sparql` for filtered, aggregated, or multi-hop results once you know the exact type and/or predicate IRIs from steps 2–3. Use a **root ontology** from `oml_workspace` as context for full import closure coverage — only narrow if you have a specific reason.

Hint: Only if a query you *expected* to return data comes back empty, run one diagnostic probe before changing query logic: `SELECT ?s ?p ?o WHERE { ?s <pred> ?o } LIMIT 5`. Empty probe = wrong predicate IRI. Non-empty probe = query logic is the problem.

### Update ontologies workflow
1. Retrieve context first:
   - Identify relevant classes, properties, and existing instances.
   - Identify candidate target ontologies for each intended change.

2. Use `oml_shapes` on the class IRI of every instance type you intend to create or modify. Read the result carefully — it is your specification for `oml_update`. Extract:
   - `sh:targetClass` — confirms the class IRI to assert as the instance type.
   - `sh:property / sh:path` — the **exact predicate IRI** to use in each `addAssertion` or `addAnnotation` operation. Do not guess or invent predicate IRIs; use only what the shape lists.
   - `sh:class` — the class of any cross-referenced instance.

3. Build **all** `oml_update` operations in a single call using the predicate IRIs from step 2:
   - `oml_update` is atomic: all operations succeed or all fail — plan the full set before calling.
   - Order: `createInstance` → `addAssertion`/`addAnnotation` for required facts → cross-links to other instances.
   - Whenever you add a `create*` operation, also add `addAssertion` to assert the instance's type.
   - Apply directly for routine changes built from a shape.
   - When removing data, remove dependent links before deleting members.
   - When using `createOntology`, specify the `targetFolder` as the relative workspace path.

4. Avoid these pitfalls:
   - Do not issue multiple sequential `oml_update` calls to fix up a previous one.
   - Do not create instances without asserting their type and all required (`sh:minCount >= 1`) facts in the same call.
   - Do not edit ontology files directly. Always use `oml_update`.
   - Never call `addImport` on a description ontology; only on a description bundle.

5. If `oml_update` reports lint problems, call a new `oml_update` to address the reported problems.

6. If lint free, check the changes:
   - `oml_validate` with `only: true` — SHACL validation.
   - `oml_reason` with `only: true` and `explanation: false` — logical consistency check.

7. If `oml_reason` returns `status: "inconsistent"`, call it again with `only: true` and `explanation: true` to read the explanation, then fix the cause with a new `oml_update`.

---

## 2. OML Text Skill (Fallback / Textual Context)

Use this skill when the answer depends on the OML source files themselves rather than the model surface exposed by OML MCP.

### When to use
- OML MCP is unavailable.
- The task is about textual authoring details such as aliases, annotations, comments, file layout, or instruction files.
- You need to compare source declarations across files or inspect syntax that is easier to answer from text.

### Workflow
1. Start from the smallest relevant OML file.
2. Use file search and targeted reads to find ontology IRIs, declarations, and property assignments.
3. Preserve OML semantics: Distinguish vocabulary definitions from description instances.
4. Escalate to MCP when it becomes the better tool.
5. **Mandatory Property Interrogation:** Before generating an `oml_update`, if the user's prompt does not provide a value for a property that has `sh:minCount >= 1` in the `oml_shapes` result, you MUST STOP and explicitly ask the user for the missing value. DO NOT silently omit it, and DO NOT invent a default value.

### Repository heuristics
- Source OML files are typically under `src/model/oml/`.
- Built artifacts are under `build/` and should not be the default source for answers.
- Structural containment often lives in system-analysis descriptions such as `components.oml`, while physical-property values may live in neighboring descriptions such as `masses.oml`.

### Response expectations
- State whether the answer comes from source text or model inference.
- Call out assumptions when combining facts across multiple OML files.

---

## 3. Khonsu Project Specific Guardrails

1. **Strict File Access:** NEVER edit `.oml` files directly using text editor tools. You must ALWAYS use the `oml_update` tool for any write operation.
2. **Prefix Verification:** Before generating any OML code or SPARQL query, you MUST verify the exact prefix (e.g., `vocab:`, `base:`, or `khonsu:`) by reading the target file or using `oml_about`. Do not guess IRIs.
3. **Mandatory Gating:** After every `oml_update`, you MUST immediately run `oml_validate` and `oml_reason`. If they fail, fix the issue using `oml_update` before reporting success.
4. **No Hallucinated Properties:** When creating an instance, only use properties that are explicitly defined as `sh:path` in the output of `oml_shapes`. If a property is missing, ask the user instead of inventing one.