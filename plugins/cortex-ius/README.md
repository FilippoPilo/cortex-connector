# Cortex-IUS

Italian and EU law with citations, for Claude. Cortex-IUS answers questions on Italian law with
the sources and their provenance: for legislation the act, the article, its heading, the text in
force and a link to the official source; for case law the decision, the ECLI, the date, the quoted
passage and a link to the decision. The assessment of the case stays with the professional.

It is designed for lawyers, tax advisers and researchers.

## What the plugin contains

- **The cortex-ius skill**: instructions that teach Claude how to search the sources, how to cite
  them, how to show where decisions point in different directions, which version of a tax rule
  applies on which date, what the corpus does not contain, and how to present the user's own
  documents and the differences between them.
- **The cortex-ius-atti skill** (in Italian): how to prepare the draft of a legal document for a
  lawyer, such as a writ, an appeal, a brief or a formal notice, or how to check the lawyer's own
  draft. It uses verified sources only, puts placeholders instead of client data, deals with the
  preliminary questions before the merits, and ends with a note on what was verified and what the
  lawyer must decide, complete and check. The draft is a starting point: the lawyer reviews,
  completes and signs it.
- **The cortex-ius-siti skill** (in Italian): the legal checklist of a website, an app or an online
  shop aimed at Italy or the EU, such as the operator's details, privacy notice, cookies, marketing,
  sales to consumers, prices, platforms, accessibility, AI transparency and sectors like food,
  medicines and short-term rentals. For each obligation it gives the article, the link to the
  official source and, on request, drafts of the texts to publish, with placeholders for the data
  to complete. The checklist is a starting point to be verified by a professional.
- **A connection to the Cortex-IUS server**, the same server listed in the Claude directory as the
  Cortex-IUS connector. Its tools are read-only: search, sources, conflicts, evolution and recall.
  For subscribers with the personal space, two more tools show the cases into which their own
  documents are grouped and where those documents say different things.

The plugin contains no code and runs nothing on your computer.

## What the sources cover

Italian legislation in force from Normattiva, article by article, across more than 30 branches of
law; selected EU legislation from EUR-Lex; decisions of the Italian Constitutional Court, published
as open data; circulars, resolutions and answers to ruling requests of the Italian Revenue Agency;
guidelines of the Italian data protection authority, of the EDPB and of AgID, and the W3C WCAG 2.2.
It does not contain the Court of Cassation's own archive, lower-court case law or legal
scholarship, and the skills tell Claude to say so.

## How to use it

1. Subscribe to Cortex-IUS on the SKYNETLAB website (monthly subscription).
2. Install the plugin and connect Cortex-IUS.
3. Sign in with the Google account that uses the same email as the subscription.
4. Ask legal questions in chat, for example: "What does the civil code say about the seller's
   liability for defects?", or ask for a draft: "Prepare a draft writ for a consumer whose
   kitchen was never delivered."

## What is sent, and where

When Claude calls a tool, the legal question goes over an encrypted connection to the Cortex-IUS
server operated by SKYNETLAB, which returns the sources. Sign-in uses Google; Cortex-IUS receives
only the email address. As described in the privacy policy, the text of the questions is not
stored and is not part of the usage statistics. Do not include names, tax codes, case numbers or
other data that identify a client or another person: describing the legal issue is enough to
search the sources.

Cortex-IUS is not legal advice and does not replace reading the source.

## Links

The privacy policy, the terms of service and the support page are linked from the plugin listing.

## License

The files of this plugin (skill text, manifest and README) are released under the MIT license.
The Cortex-IUS service is a hosted service of SKYNETLAB and is not part of this repository.
