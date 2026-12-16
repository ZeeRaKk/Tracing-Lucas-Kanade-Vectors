# SRS per ISO/IEC/IEEE 29148:2018

Use this skill to write, extend or review a Software Requirements Specification (SRS) that conforms to ISO/IEC/IEEE 29148:2018.

- **Reference edition:** 2018 (2nd edition). Every "§" below refers to it. A 3rd edition is in preparation; if a project cites a newer edition, re-check clause numbers and lists before relying on them.
- **Sources:** the clause in brackets shows where each rule comes from. Items marked **(practice)** are common good practice beyond the standard. They never contradict it and can be dropped if the project prefers. Items with neither a clause nor "(practice)" are workflow guidance for producing the SRS.

## 0. Ground rules

- **Language:** the SRS is always written in English (headings, requirement statements, glossary, matrices), whatever language the conversation uses. Questions, explanations and review reports addressed to the user follow the conversation's language.
- **The user decides:** propose options, explain the trade-offs and flag every deviation from 29148, then apply the user's decision. Never override a choice silently.
- **No invented facts:** unknown values (latencies, memory sizes, rates, versions, limits) become explicit TBD/TBR items, never guesses.
- **Do not copy the standard:** cite it by clause (e.g., "ISO/IEC/IEEE 29148:2018, §9.6.12") instead of reproducing its text.

## 1. Conformance target [§4]

29148 allows a claim of conformance to processes (§4.3), to information item content (§4.4), or both. This skill targets **information item content**: the SRS is produced [§7], it contains the content required by §9.2 and §9.6, and its requirement statements meet §5.2.4 to §5.2.7.

Agree with the user which claim the SRS makes, and state it in the SRS front matter (practice):

- **Full conformance [§4.2]:** every content item of §9.2 and §9.6 is addressed and none is deleted (tailoring is not permitted under a full-conformance claim [Annex C]). An item that does not apply keeps its heading and states explicitly that it does not apply, and why (practice: 29148 does not prescribe how to record a non-applicable item).
- **Tailored conformance [§4.5.2, Annex C]:** some content items are deleted, and possibly replaced by project-specific content. The SRS then declares the tailored text and records the circumstances that justify the tailoring (e.g., size, novelty, criticality, other standards to meet) and the stakeholders consulted.
- Adding content beyond 29148 never requires tailoring [Annex C, NOTE 1].

The SRS does not have to be one physical document. Its content may live in a requirements tool or in files in the repository, provided it is easily available and logically organized [§7, §4.4 NOTE 2].

## 2. Scope the work before drafting

Obtain the following, or infer it and record it as an assumption:

1. **Software product:** name, purpose and boundary (in scope / out of scope) [§9.6.2, §9.6.3].
2. **Higher-level specifications:** is there a StRS or SyRS? If so, the SRS agrees with and expands it, and every requirement traces to it [§8.5.1]. If not, record this as an assumption.
3. **Stakeholders:** at least users and acquirers; often also the developing or operating organization and regulators [§5.2.2]. Who writes the SRS: supplier, acquirer or both [§8.5.1].
4. **Execution environment:** target hardware, OS or bare-metal, language and toolchain, memory and timing constraints.
5. **Software states and modes of operation:** they drive the functional requirements [§6.4.3.3].
6. **Criticality and critical quality characteristics** (safety, security, reliability…) and any domain standard (IEC 61508, ISO 26262, DO-178C, IEC 62304…) that adds traceability or verification obligations [§6.4.3.3, §9.6.7].
7. **Organization of section 3** [§8.5.2]. Recommend the scheme that best aids understanding, explain why, and let the user decide:
   - by mode (e.g., normal, degraded, maintenance, emergency): state machines help;
   - by user class;
   - by object (domain entities with their attributes and services): object-oriented analysis helps;
   - by feature (sequences of stimulus/response pairs);
   - by stimulus;
   - by response;
   - by functional hierarchy (common inputs, outputs or data access): data-flow diagrams and data dictionaries help;
   - or a combination.

Ask at most three or four questions at a time.

## 3. Writing a requirement

### 3.1 Structure [§5.2.4]

Template: `[Condition] [Subject] [Action] [Object] [Constraint of action]`. The condition is optional.

Example: "When a CAN frame with an invalid CRC is received, the firmware shall increment the CAN error counter within 100 µs."

- Name the subject explicitly (the software, the firmware, the `<name>` module), never with a pronoun.
- State what the software shall do, or a constraint on it. A requirement describes a capability of the software, never a capability of the user or operator.
- Conditions are measurable (qualitative or quantitative). They must not narrow the solution space more than the need requires.
- Constraints restrict the design or its implementation: interfaces to existing systems that cannot change, physical limits, laws and regulations, schedule or budget, an existing technology platform, maintenance constraints, user capabilities. A constraint may apply to all requirements, to some of them, or stand alone.
- Condition-action tables and use cases are acceptable alternative forms; agile projects may use user stories [§5.2.4, NOTE 2].

### 3.2 Normative keywords [§5.2.4]

Agree on these before drafting and define them in 1.4 Definitions:

| Keyword | Use | Binding |
|---|---|---|
| **shall** | requirement | yes, the only binding form |
| **will** | statement of fact, futurity or purpose; context or limitation of use | no |
| **should** | goal or preference; not a requirement | no |
| **may** | suggestion or allowance | no |
| is / are / was | descriptive text | no |

Also [§5.2.4]:

- Avoid **must**: it can be misread as a requirement.
- Write positive statements; avoid **shall not**.
- Use the active voice; avoid "it is required that".
- Avoid **shall be able to** (and, by extension, **shall be capable of**: practice).

### 3.3 Language criteria [§5.2.7]

State **what** is needed, not **how**. A design decision belongs in the SRS only when a higher level or an external constraint imposes it; it then goes in 3.6 Design constraints with its rationale.

Avoid vague and unbounded terms. The categories come from §5.2.7; the examples combine those of the standard with common equivalents:

- superlatives: best, most, optimal;
- subjective language: user-friendly, easy to use, cost-effective, intuitive, robust;
- vague pronouns: it, this, that, they;
- ambiguous adverbs and adjectives: almost always, significant, minimal, fast, quickly, adequate, sufficient;
- ambiguous logic: or, and/or; an "and" that joins two capabilities usually means two requirements;
- open-ended, non-verifiable terms: provide support for, but not limited to, as a minimum, etc.;
- comparatives: better than, higher quality, faster than;
- loopholes: if possible, as appropriate, as applicable, where feasible;
- totality: all, always, never, every (hard to verify);
- incomplete references: always give the document's version and date, and the applicable sections.

Further rules:

- Define every term that carries a specific meaning, and use it consistently [§5.2.4, §9.2.3].
- Write definitions as declarative statements, not as requirements [§5.2.7].
- Record every assumption behind a requirement, in its rationale or in an accompanying section, and have it validated [§5.2.7].
- Tie each performance requirement to the function it qualifies (reference the function's ID): a performance requirement on its own is incomplete [§5.2.8.3].

## 4. Quality characteristics

### 4.1 Each requirement [§5.2.5]

- **Necessary:** without it, a capability is missing; it is still current; any planned expiry or applicability date is stated.
- **Appropriate:** the level of detail fits the software level; no unnecessary design constraint.
- **Unambiguous:** one interpretation only; simple and easy to understand.
- **Complete:** understandable without other information.
- **Singular:** one capability, characteristic, constraint or quality factor (several conditions are allowed).
- **Feasible:** achievable within cost, schedule and technical constraints, with acceptable risk.
- **Verifiable:** its realization can be proven; measurable where possible.
- **Correct:** faithfully represents the parent need.
- **Conforming:** follows the agreed template and style.

### 4.2 The set of requirements [§5.2.6]

- **Complete:** no TBD/TBS/TBR left at baseline (allowed while drafting, tracked with an owner and a due event); all relevant requirement types and life-cycle stages covered.
- **Consistent:** no duplicates, conflicts or overlaps; homogeneous units; the same term always means the same thing.
- **Feasible:** the whole set is achievable within the constraints.
- **Comprehensible:** it is clear what is expected and how the software relates to the system.
- **Able to be validated:** satisfying the set achieves the stakeholder needs.

## 5. Requirement attributes [§5.2.8, §6.4.3.3]

§5.2.8 lists example attributes and is not one of the full-conformance clauses [§4.2]. The software requirements task in §6.4.3.3 cites rationale, priority, traceability to software elements, test cases, verification methods, inclusion in approved baselines and evaluated risk. This skill uses:

**Required on every requirement:**

- **ID:** unique; never changed, even if the requirement changes; never reused, even after deletion [§5.2.8.2]. Naming convention (practice): `SRS-<CAT>-<NNN>`, with CAT following section 3: `FUN`, `PERF`, `USA`, `IF`, `DB`, `CON`, `STD`, `REL`, `AVL`, `SEC`, `MNT`, `POR`.
- **Statement.**
- **Type:** Functional/Performance, Interface, Process, Quality (non-functional), Usability/Quality-in-use or Human factors [§5.2.8.3].
- **Rationale:** why it is needed, with pointers to the supporting analyses, trade studies, models or simulations [§5.2.8.2].
- **Parent:** StRS/SyRS ID or stakeholder need. For a derived requirement, write "Derived" and point to the analysis or study it comes from [§3.1.10, §6.4.3.5].
- **Verification method:** Inspection, Analysis (including modelling and simulation), Demonstration or Test [§6.5.2.2].
- **Priority:** e.g., High/Medium/Low or 1–5. The SRS indicates the precedence of requirements [§5.2.8.2, §8.5.1].

**Recommended when relevant:** Criticality (the SRS indicates criticality [§8.5.1]); Risk [§5.2.8.2]; Allocated to (software element) [§9.6.9, §6.4.3.3]; Version and baseline status [§5.2.8.2, §6.4.3.5]; Owner [§5.2.8.2]; Difficulty (Easy/Nominal/Difficult) [§5.2.8.2]; Applicability or expiry date [§5.2.5]; Verification reference (test case ID) [§6.4.3.3]; Target release, for requirements deferred to later releases [§9.6.9]; Stability (practice).

Requirement card:

```markdown
### SRS-FUN-012 — Invalid CAN frame counting
**Statement:** When a CAN frame with an invalid CRC is received, the firmware shall increment the CAN error counter within 100 µs.
**Type:** Functional/Performance
**Rationale:** The service tool reads the bus error rate for diagnostics (SYS-DIAG-004).
**Parent:** SYS-DIAG-004
**Verification:** Test (TC-CAN-031)
**Priority:** High | **Criticality:** Medium | **Allocated to:** can_driver
```

## 6. SRS outline

Order and structure may follow the project's information-management policies [§9.6.1]; the content may not change. Default to the example outline of §8.5.2 (Figure 8). The clause after each heading gives its required content. Headings marked **(added)** carry §9.2/§9.6 content that Figure 8 does not show as a heading of its own.

**Front matter**

- Title and revision notice: project name, document version, release date, approval, sub-clauses changed in this version, history of previous versions [§9.2.1].
- Table of contents, list of figures, list of tables [§9.2.2]. (§9.2 applies to document form; adapt if the content lives in a tool.)
- Conformance statement (practice): full or tailored conformance to ISO/IEC/IEEE 29148:2018; if tailored, the tailoring declaration or a pointer to it (see section 1 of this skill).

**1 Introduction**

- **1.1 Purpose** [§9.6.2]: purpose of the software.
- **1.2 Scope** [§9.6.3]: product name(s); what the software will do; its application, benefits, objectives and goals; consistency with higher-level specifications.
- **1.3 Product overview**
  - **1.3.1 Product perspective** [§9.6.4]: relationship to other products and to the enclosing system (block diagram recommended), then how the software operates within these constraints:
    - system interfaces [§9.6.4.1];
    - user interfaces: logical characteristics, UI style guide if any [§9.6.4.2];
    - hardware interfaces: supported devices, ports, instruction sets, protocols [§9.6.4.3];
    - software interfaces: for each required product, its name, mnemonic, specification number, version and source; for each interface, its purpose and message content and format, or a reference to the defining document [§9.6.4.4];
    - communications interfaces [§9.6.4.5];
    - memory constraints, primary and secondary [§9.6.4.6];
    - operations: modes, interactive and unattended periods, data-processing support functions, backup and recovery [§9.6.4.7];
    - site adaptation: site- or mission-specific data and initialization sequences (e.g., limits), features to adapt per installation [§9.6.4.8];
    - interfaces with services (SaaS, cloud) [§9.6.4.9].
  - **1.3.2 Product functions** [§9.6.5]: summary of the major functions, understandable by a first-time reader; use cases, user stories, scenarios or a logical diagram (never a design).
  - **1.3.3 User characteristics** [§9.6.6]: user groups, education, experience, disabilities, technical expertise. These explain later requirements; they are not requirements.
  - **1.3.4 Limitations** [§9.6.7]: regulatory requirements and policies; hardware limitations (e.g., signal timing); interfaces to other applications; parallel operation; audit functions; control functions; required higher-order language; signal handshake protocols; quality requirements; criticality; safety and security; physical and mental considerations; limitations coming from other systems, including real-time constraints.
  - **1.3.5 Apportioning of requirements** (added) [§9.6.9]: allocation of requirements to software elements (function × element cross-reference table); requirements spread over several elements or not yet allocated; requirements deferred to later releases.
- **1.4 Definitions** [§9.2.3]: terms with a special meaning, including the normative keywords of section 3.2 of this skill.

**2 References** [§9.2.4]: every cited document with title, report number, date, publisher and where to obtain it. Split into **2.1 Compliance** (documents whose requirements are imported by citation) and **2.2 Guidance** (information only).

**3 Requirements** [§9.6.10]: detailed enough to design, develop and verify the release. Requirements meet §5.2, are uniquely identified, are cross-referenced to earlier versions or related documents, and cover every input (stimulus), every output (response) and every function. Organize the content with the scheme chosen in section 2 of this skill, within this frame:

- **3.1 Functions** [§9.6.12]: input validity checks; exact sequence of operations; responses to abnormal situations (overflow, communication failures, hardware faults and failures, error handling and recovery); effect of parameters; relationship of outputs to inputs (I/O sequences, conversion formulas). Splitting functions into sub-functions does not impose the same split on the design.
- **3.2 Performance requirements** [§9.6.14]: static (capacity: number of terminals or simultaneous users, amount and type of data) and dynamic (transactions, tasks and data volume per time period, at normal and peak load), always measurable. Example (practice): "The firmware shall complete 99 % of control-loop iterations within 1 ms while the CAN bus load is 70 %." A limit that applies to a single function goes with that function.
- **3.3 Usability requirements** [§9.6.13]: measurable effectiveness, efficiency, satisfaction and avoidance of harm in the context of use.
- **3.4 Interface requirements** [§9.6.11]: for each input and output, its name; purpose; source or destination; valid range, accuracy and/or tolerance; units; timing; relationships to other inputs and outputs; data formats; command formats; data items. Complements 1.3.1 without repeating it.
- **3.5 Logical database requirements** [§9.6.15]: types of information used by each function, frequency of use, access capabilities, entities and relationships, integrity constraints, security, data retention.
- **3.6 Design constraints** [§9.6.16]: constraints imposed by external standards, regulations or project limits.
  - **3.6.1 Standards compliance** (added) [§9.6.17]: requirements derived from standards or regulations, e.g., report format, data naming, accounting procedures, audit tracing.
- **3.7 Software system attributes** [§9.6.18]: reliability; availability (checkpoint, recovery, restart); security (cryptography, logs, assignment of functions to separate modules, restricted communication between areas, integrity checks on critical variables, privacy); maintainability (real requirements only, not generic good practice); portability (share of host-dependent elements and code, proven portable language, compiler or language subset, operating system). The list is open; the ISO/IEC 25010 quality model can help structure it [§5.2.8.3, NOTE 2].
- **3.8 Supporting information** [§9.6.20]: sample I/O formats, cost studies, user surveys, background, description of the problems solved, special packaging instructions. State explicitly whether this content is part of the requirements.

Where to place the other software requirement categories of §6.4.3.3 (adding content never requires tailoring):

- user documentation and user training: 3.3, or a project-specific sub-section of 3;
- data migration from existing systems: 3.5;
- transition of operational processes, installation and acceptance: 1.3.1 Operations, or a project-specific sub-section of 3.

**4 Verification** [§9.6.19]: verification approach and method for each requirement, organized in parallel with section 3 (4.1 for 3.1, 4.2 for 3.2, …). For each method, define how, who, when (an event, not a calendar date), where, the success criteria and the closure approach [§6.5.2.2].

Methods [§6.5.2.2]:

- Inspection;
- Analysis, including modelling, simulation and similarity;
- Demonstration;
- Test.

Certification may be used as an alternative. Summarize the result in the traceability matrix (5.3) or in a Verification Cross-Reference Matrix (VCRM).

**5 Appendices**

- **5.1 Assumptions and dependencies** [§9.6.8]: external factors that, if they change, change the requirements. They are not design constraints.
- **5.2 Acronyms and abbreviations** [§9.2.5].
- **5.3 Requirements Traceability Matrix** (added) [§6.4.3.5, §6.5.2.3]: for each requirement, its parent (upward) and its software element, test cases and verification status (downward).
- **5.4 Open TBD/TBR list** (practice) [§5.2.6]: item, owner, due event.
- **5.5 Tailoring declaration** [§4.5.2, Annex C]: only for tailored conformance.

## 7. Workflow

1. Scope the work (section 2) and record the assumptions.
2. Agree with the user on the conformance target, the outline and the organization of section 3. Headings that do not apply stay, marked "Not applicable" with a reason (full conformance), or are deleted and declared (tailored conformance).
3. Draft the front matter, section 1 and section 2.
4. Draft section 3, one sub-section at a time, as requirement cards.
5. Draft section 4 and the matrices.
6. Draft the appendices.
7. Run the review (section 8) and fix or report every finding.
8. Deliver the SRS in the format the user asks for (default: a single Markdown file) and update the revision notice. Once baselined, requirements are under configuration control and the baseline needs the stakeholders' explicit agreement [§6.4.3.5].

## 8. Review

Run this before delivery, or on request to review an existing SRS. Report findings as a table `ID | Finding | 29148 clause | Proposed rewrite (in English)` (practice).

### 8.1 Document

- [ ] Title, revision notice, table of contents, lists of figures and tables [§9.2.1, §9.2.2].
- [ ] Definitions include the normative keywords; every acronym is defined [§9.2.3, §9.2.5, §5.2.4].
- [ ] References are complete and identified (title, number, date, publisher, source) and split into Compliance and Guidance [§9.2.4].
- [ ] Every content item of §9.6.2 to §9.6.20 is present, or explicitly not applicable with a reason, or deleted under a declared tailoring [§4.2, §4.5.2, Annex C].
- [ ] The conformance statement matches the content (practice).

### 8.2 Each requirement

- [ ] Exactly one "shall"; no requirement hidden in "should", "will", "must" or descriptive text [§5.2.4, §5.2.5].
- [ ] Explicit subject, active voice, positive form, no "shall be able to" [§5.2.4].
- [ ] No term from the §5.2.7 categories; no "and", "or" or "and/or" joining two requirements [§5.2.7].
- [ ] Values carry units and, where relevant, tolerances [§5.2.4, §9.6.11, §9.6.14].
- [ ] States what, not how [§5.2.7].
- [ ] Has the nine characteristics of §5.2.5.
- [ ] Has ID, type, rationale, parent (or a justified derivation), verification method and priority [§5.2.8, §6.4.3.3].
- [ ] A performance requirement references the function it qualifies [§5.2.8.3].

### 8.3 The set

- [ ] Has the five characteristics of §5.2.6.
- [ ] Every input and output of 3.4 is handled by at least one function of 3.1, and every function's inputs and outputs are defined in 3.4 [§9.6.10].
- [ ] Every identified abnormal situation has a specified response [§9.6.12].
- [ ] Every parent requirement allocated to the software is covered; every requirement traces upward; every derived requirement points to its source analysis [§6.4.3.5].
- [ ] The categories of §6.4.3.3 are each addressed or explicitly excluded: data, user interfaces, user documentation and training, interfaces with other systems and services, functions and critical quality characteristics, transition and migration, installation and acceptance.
- [ ] The open TBD/TBR list has an owner and a due event for every item.

## 9. Never

- Write any part of the SRS in a language other than English.
- Invent numerical values.
- Reproduce text from the standard.
- Put architecture or implementation choices into requirements unless they are imposed.
- Merge several requirements into one sentence.
- Delete a required content item without a declared tailoring.