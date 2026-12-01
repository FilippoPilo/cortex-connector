# Cortex-IUS

Italian and EU law with citations, for Claude. Cortex-IUS answers questions on Italian law with
the sources and their provenance: for legislation the act, the article, its heading, the text in
force and a link to the official source; for case law the decision, the ECLI, the date, the quoted
passage and a link to the decision. The assessment of the case stays with the professional.

It is designed for lawyers, tax advisers and researchers.

## What the plugin contains

- **A skill, `cortex-ius`**: instructions that teach Claude how to search the sources, how to
  cite them, how to show where decisions point in different directions, which version of a tax
  rule applies on which date, what the corpus does not contain, and how to present the user's own
  documents and the differences between them.
- **A connection to the Cortex-IUS server** at
  `https://skynetlab-cortex-ius-mcp.cortex-320.workers.dev/mcp`, the same server listed in the
  Claude directory as the Cortex-IUS connector. Its tools are read-only: `ius_search`,
  `ius_sources`, `ius_conflicts`, `ius_evolution`, `ius_recall`. For subscribers with the personal
  space, `ius_space_cases` and `ius_space_conflicts` show where their own documents in the same case
  say different things.

The plugin contains no code and runs nothing on your computer.

## What the sources cover

Italian legislation in force from Normattiva, article by article, across 33 branches of law;
selected EU legislation from EUR-Lex; tax-law decisions of the Italian Constitutional Court,
published as open data. It does not contain the Court of Cassation's own archive, lower-court
case law, tax authority practice or legal scholarship, and the skill tells Claude to say so.
`ius_sources` lists what the corpus contains at any time.

## How to use it

1. Subscribe to Cortex-IUS at https://skynetlab-cortex.com/cortex-ius (monthly subscription).
2. Install the plugin and connect Cortex-IUS.
3. Sign in with the Google account that uses the same email as the subscription.
4. Ask legal questions in chat, for example: "What does the civil code say about the seller's
   liability for defects?"

In Claude Code you can also install it from this repository:

```
/plugin install skynetlab-cortex-ius --marketplace FilippoPilo/cortex-connector
```

## What is sent, and where

When Claude calls a tool, the legal question goes over HTTPS to the Cortex-IUS server operated by
SKYNETLAB, which returns the sources. Sign-in uses OAuth with Google; Cortex-IUS receives only the
email address. As described in the privacy policy, the text of the questions is not stored and is
not part of the usage statistics. Do not include names, tax codes, case numbers or other data that
identify a client or another person: describing the legal issue is enough to search the sources.

Cortex-IUS is not legal advice and does not replace reading the source.

## Links

- Privacy policy: https://skynetlab-cortex.com/privacy-cortex-ius
- Terms: https://skynetlab-cortex.com/termini-cortex-ius
- Support: https://skynetlab-cortex.com/contatti or info@skynetlab.net

## License

The files of this plugin (skill text, manifest and README) are released under the MIT license.
The Cortex-IUS service is a hosted service of SKYNETLAB and is not part of this repository.
