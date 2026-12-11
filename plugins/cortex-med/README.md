# Cortex-Med

Medical literature with its sources, for Claude. Cortex-Med answers questions on the published
literature with the evidence and its provenance: for every statement the PubMed record with its
link, the year, the type of study, the level of evidence and, where reported, the population
studied. Where
studies disagree it shows the disagreement instead of picking a side. The decision stays with
the professional.

It is designed for healthcare professionals and researchers.

## What the plugin contains

- **A skill, `cortex-med`**: instructions that teach Claude how to break a clinical question down
  before searching, how to cite the sources with their links, how to weigh the level of evidence,
  how to report negative results and harms with the same prominence as favourable ones, how to
  flag when the population of the studies does not match the question, and what the corpus does
  not contain.
- **A connection to the Cortex-Med server** at
  `https://skynetlab-cortex-med-mcp.cortex-320.workers.dev/mcp`, the same server listed in the
  Claude directory as the Cortex-Med connector. Its tools are read-only: `med_search`,
  `med_drug_evidence`, `med_conflicts`, `med_convergence`, `med_evolution`, `med_sources`,
  `med_hypotheses`, `med_recall`, `med_coverage`, `med_guide`.

The plugin contains no code and runs nothing on your computer.

## What the sources cover

Statements drawn from the scientific literature indexed in PubMed, in declared areas: chronic
inflammation, insulin resistance and neurodegeneration; ring chromosome 14 and 14q deletions;
developmental and epileptic encephalopathies and genetic epilepsy; Ehlers-Danlos syndromes, other
heritable connective tissue disorders and related conditions. It is not all of medicine. It holds
no contraindications, drug interactions, dosages or summaries of product characteristics, and the
skill tells Claude to say so. `med_coverage` gives the totals of the corpus at any time.

## How to use it

1. Start the 15-day free trial at https://skynetlab-cortex.com/cortex-med (then 19.99 EUR a
   month + VAT; cancel at any time, at no charge during the trial).
2. Install the plugin and connect Cortex-Med.
3. Sign in with the Google account that uses the same email as the subscription.
4. Ask questions on the literature in chat, for example: "What does the literature say about
   mast cell activation in hypermobile Ehlers-Danlos syndrome?"

In Claude Code you can also install it from this repository:

```
/plugin install skynetlab-cortex-med --marketplace FilippoPilo/cortex-connector
```

## What is sent, and where

When Claude calls a tool, the question goes over HTTPS to the Cortex-Med server operated by
SKYNETLAB, which returns the sources. Sign-in uses OAuth with Google; Cortex-Med receives only the
email address. As described in the privacy policy, the text of the questions is used only to
search the knowledge base and build the answer: it is not stored and does not appear in the
service logs or in the usage statistics. Do not include names or other data that identify a
patient: describing the clinical question is enough to search the literature.

Cortex-Med is a knowledge base built from the literature for professionals and research. It is
not clinical advice, not clinical decision support and not a medical device.

## Links

- Privacy policy: https://skynetlab-cortex.com/privacy-cortex-med
- Terms: https://skynetlab-cortex.com/termini-cortex-med
- Support: https://skynetlab-cortex.com/contatti or info@skynetlab.net

## License

The files of this plugin (skill text, manifest and README) are released under the MIT license.
The Cortex-Med service is a hosted service of SKYNETLAB and is not part of this repository.
