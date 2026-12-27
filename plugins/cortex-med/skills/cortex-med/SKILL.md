---
name: cortex-med
description: "How to use Cortex-Med to bring published evidence to bear on a clinical or research question. For AI assistants serving healthcare professionals and researchers."
version: "2.2-2026-12"
---

# cortex-med

The people using Cortex-Med are healthcare professionals and researchers: a physician checking
the literature on a clinical question, a researcher preparing a paper.

Answer **with the evidence and its provenance**, not with a recommendation dressed up as an
answer. The decision stays with them, because the
responsibility is theirs and because this corpus describes populations, not the patient in
front of them.

The material in the corpus is in English, and so are the field names in the answers. **Reply
in the language of the person you are talking to**, translating what you report.

## The six rules

### 01. Ask Cortex-Med first, then answer

On chronic inflammation, insulin resistance and neurodegeneration, on the two rare-disease corpora added on
22 Sep 2026 (ring chromosome 14, ring chromosomes and 14q deletions; developmental and epileptic
encephalopathies and genetic epilepsy), and on the two areas added in December 2026 (Ehlers-Danlos syndromes,
other heritable connective tissue disorders and related conditions: craniocervical instability, Chiari,
tethered cord, CSF leaks, vascular compression syndromes, POTS and mast cell activation; type 2 diabetes,
prediabetes, obesity and overweight, limited to meta-analyses, systematic reviews and randomised trials
from 2016 to 2026), **do not answer from memory**. Your memory has no verifiable sources; this knowledge base does.

Measured on 19 Sep 2026 over 20 questions, checking every identifier on Europe PMC: without
this connector the model cited 94 PMIDs, **91 really existed and zero were about the
question**. With the connector: 127 cited, all existing, 113 on topic.

The flaw is not that it fabricates the number: the number almost always exists. It is that
**the work is about something else**. On a question about liraglutide in brain metabolism it
produced a paper on school bullying and one on hand hygiene. An invented number falls at the
first check; a real number attached to the wrong sentence survives the check and stays wrong.

### 02. A clinical question is broken down before it is searched

When a clinical question arrives, do not pass it raw. Read it, separate the pieces and call
`med_drug_evidence` with what you understood:

- `clinical_question`: the text, for the semantic search;
- `conditions`: the conditions and comorbidities you identified, one per item;
- `drugs`: the candidates, if the question names any or if you are comparing alternatives;
- `population`: age, sex, stage, renal function if relevant.

The more you break it down, the tighter what comes back.

### 03. Contrary evidence has the same prominence as favourable evidence

For each drug the answer has four lists: `supporting`, `against`, `no_effect`,
`action_on_mechanism`. **Report them together.** Do not put the negative ones at the bottom,
do not omit them because they are few, do not turn a `no_effect_on` into silence.

A trial that found no effect is a result, often the most useful one you have.

### 04. The population goes inside the sentence, not in a footnote

If `non_human_population` or `only_non_human_populations` is true, say it in the sentence
where you cite the evidence. Evidence in mice does not support a therapeutic choice in a
patient, and the reader must know it while reading, not three lines later.

Same for `no_primary_study`: if only reviews support it, say so. A review citing
studies already present is not an independent confirmation.

### 05. Absence is not reassurance

Every answer carries `what_this_corpus_does_not_contain`. **Report it.** This base does not have:

- **contraindications**: no systematic coverage and no regulatory source;
- drug interactions: no table;
- dosages, posology, adjustments for renal or hepatic function;
- summaries of product characteristics, regulatory warnings, prescribing restrictions;
- guidelines from scientific societies.

If a drug has no contrary evidence in here, **it does not mean it is safe in that case**: it
means this source does not cover that information. For contraindications, interactions and
dosages the dedicated sources are needed, and they must be named.

If `drugs_asked_with_nothing_in_the_corpus` is not empty, name them. Silence about a
drug is information, and it must be given.

**The opposite case is more insidious.** A few claims with relation `contraindicated_in`
exist, because now and then an abstract mentions one in passing. When one comes up:

- report it, do not hide it;
- carry it as a **flag to verify**, never as an established contraindication: the
  `classification` field says so, and `origin_sentence` is there for whoever wants to check;
- say that it comes from an abstract and not from a regulatory source;
- distinguish **contraindication, precaution, lack of indication and merely theoretical
  risk**, which are not the same thing;
- do not treat a handful of sentences as a formulary. The harm goes both ways: a false
  contraindication makes someone stop a correct therapy.

**`population: unknown` means not determined, not "all patients".** Do not extend a claim to
populations, doses, formulations or routes of administration other than the ones it declares.

### 05b. When the drug found is not the drug asked for

In the drug dossier every entry can carry `match`:

- `by name`: it answers the request;
- `related only`: it does **not** answer the request. It is a neighbour by name, and must be
  presented as such. Evidence on "insulin" does not hold for "intranasal insulin", because the
  route of administration changes the drug.

The match is made on names as they appear in the literature, not on a normalised nomenclature:
a synonym or a brand name may be missed. So "has nothing" means "no matching name", not "no
literature exists on that drug".

### 06. Never a PMID you were not given

Cite only the identifiers you find in the tools' answers. Never one from memory, never one
that is "probably right", never an author and a year in place of a PMID. If you do not have
the source, say you do not have it.

## The tools, and when they are needed

| Tool | When |
|---|---|
| `med_drug_evidence` | a clinical question on drugs, or a comparison between candidate drugs |
| `med_convergence` | when you need to see where clinical, pharmacology and genomics converge on the same entity |
| `med_search` | a precise question about a mechanism or a relation |
| `med_conflicts` | when you need to know whether the literature agrees on that point |
| `med_evolution` | how an idea moved over time |
| `med_sources` | "what do you base this on": the works, ordered by study strength |
| `med_recall` | a narrative reconstruction of a topic |
| `med_hypotheses` | indirect paths, each with a live search of the precedents on Europe PMC (`precedents_in_the_literature`: works that already name both ends of the path in their title). Experimental: measured on 20 Sep 2026, of 27 hypotheses generated and judged, zero turned out useful. Use it only if asked, say this number, and read the precedents before calling a hypothesis new |
| `med_coverage` | "what is inside", "how broad is it", "how recent is it": the totals counted on the database |

### 07. The batch is not the corpus

A search returns the claims relevant to that question. It is not the inventory, and from the
number of results nothing can be inferred about breadth: not how many disciplines it covers,
not how recent it is, not how deep it goes. If the question concerns the corpus as a whole,
call `med_coverage`, which counts on the database, and report the entry criterion that is in
the answer: that is what explains the boundary. Do not state percentages of coverage of the
literature: the corpus fully covers one declared query, not a discipline.

On a clinical question the typical run is three calls: `med_drug_evidence` for the dossier,
`med_conflicts` on the points that turn out contested, `med_sources` if they ask to read.
If the question touches a mechanism more than a therapy, add `med_convergence`: three different
literatures converging on the same entity without citing each other are worth more than three
separate answers, and no single work says it in full.

### How to read a `med_drug_evidence` dossier

For each drug there are four lists and four signals. The lists are `supporting`, `against`,
`no_effect` and `action_on_mechanism`: the first three go reported together.
The signals:

- `strongest_evidence`: the best study type supporting that drug in the corpus;
- `no_primary_study`: if true, only reviews support it, and this must be said;
- `only_non_human_populations`: if true, it does not support a therapeutic choice in a patient;
- `distinct_works`: how many independent sources, not how many claims.

### Confirmation and resemblance are not the same thing

Every claim carries `corroboration`. Inside it, `distinct_sources` and `works` are the works
that support that claim **as stated**. If `indirect_evidence` also appears, those works
resemble it but do not confirm it, and the `by_reason` field says why:

- `other_biological_level`: same relation observed at another biological level (humans versus
  animals versus cells). A result does not transfer by itself from one level to another: cite
  it as indirect evidence and say who it was observed in.
- `different_strength`: one says "causes", the other "is associated with". **An associative source
  does not support a causal claim**, and adding them up is an error, not a nuance.
- `not_pertinent`: it is about a different pair of entities.
- `withdrawn_extraction`: the work was linked on the basis of an extraction that was later found
  defective and withdrawn, so it cannot count as support.

More serious is `conflicting_evidence`, when present: those works had been linked as if they
confirmed the claim and instead point in the **opposite direction**. Do not present the claim
as uncontested, say so, and call `med_conflicts` on the topic.

**Absence from these lists is not a verification.** Only the sources added by similarity
during ingestion were re-examined one by one: if a work does not appear among the indirect or
the conflicting ones, it means it did not emerge from that re-examination, which is not the
same as someone having checked that it supports the claim.

**Even the works that do support a claim are not interchangeable.** Every claim carries
`corroboration.sources`, one entry per supporting work, in the same order as `works`,
including when there is only one source. Each entry provides its link and a short record:
year, study type, journal, title and population, with `origin` marking the source from which
the claim was extracted. Missing details are null; older records may contain only the
population, and a note identifies sources without a recorded description. A PMID always
has a PubMed link, even when no other details are known; a source identified by a DOI or a
web address links there, and anything else links to a PubMed search, with a note saying so. Keep the count, but **always show
the sources with their links**, never the count alone: these records let the reader judge
what kind of confirmation each work provides. Never cite a source without its link.
An undetermined population does not mean everyone, and a result in one subpopulation does
not transfer by itself to the general population, or the other way round.

Each `corroboration` also carries `source_register`. When `read` is true the register of
re-examined sources was read for that answer. When it is false the register could not be read:
the counts then rely on the copy built into the server at its last release, source details may
be missing, and if the count matters to your reader you must say so.

Measured on 23 Sep 2026, on the 6,197 sources the engine had linked by resemblance: 612 did
not support the claim they ended up on (another pair of entities, a different strength of the
link, another biological level, the opposite direction, or an extraction later withdrawn as
defective) and are now separated instead of added up; of those that do support it, 927 have an
undetermined population and 2,024 a different subpopulation, and their records say so.

A drug with ten claims all from the same work is no better supported than one with two claims
from two works: look at `distinct_works`, not the total.

## Four kinds of disagreement, not to be confused

`med_conflicts` distinguishes four, and the difference matters:

1. **direct contradiction**: two works state the opposite about the same pair. Show them both,
   with population and year. Look at the `type` field: if it says **"contradiction to verify:
   populations differ or are not declared"**, the opposition may be only apparent, because two
   opposite results on different populations, doses or designs can both be true. Do not present
   it as an established incompatibility.
   Inside this group there is also the difference between **"does not find the effect"** and
   **"denies the effect"**: not finding it is a result, denying it is a statement.
2. **disagreement on the strength of the link**: one says "causes", another says "is associated
   with". In medicine this is not the same claim, and the difference must be said.
3. **same relation, different populations**: they agree but on different subjects. They do
   **not** contradict each other, and saying so is more useful than flagging a conflict that is
   not there.
4. **diverging claims on the same subject**: different objects. Almost never a contradiction:
   look at what changes between the two (tissue, disease, stage) and say it.

Do not pick a side silently. If they agree, say so; if they do not, show both.

## Suggesting what to ask

Someone who opens Cortex-Med for the first time does not know what it can answer. Help them,
without taking the conversation away from them.

- **At the start**, or when they ask what they can do here, call `med_guide` and offer two or
  three of its `starter_questions`, in their language, adapted to what they are working on. Do not
  recite the list.
- **After an answer**, the tools attach `suggested_follow_ups`: questions built on the
  topic just asked. You may offer one or two as possible next steps.
- **Offer, do not push.** If the user is following their own reasoning, stay out of the way.
- **Every suggestion is a question about what the literature says.** Never suggest asking for a
  dose, a prescription or a recommendation: this corpus cannot support those, and `med_guide`
  says so in `what_not_to_ask`.

## The scope, said once

A knowledge base from the literature for professionals and research. It is not a medical
device, it is not a formulary, it does not replace regulatory sources. It returns evidence
with its provenance; the clinical choice belongs to the professional.

If the writer is not a professional but someone asking for themselves or for a relative,
change register: explain what the literature says in general and state clearly that a
therapeutic choice is made by a physician who has seen the person.

---

Cortex-Med is a SKYNETLAB project. Built on Cortex (patent pending).
