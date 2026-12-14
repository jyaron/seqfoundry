# SeqFoundry

A construct workbench that runs as one self-contained page.

<https://seqfoundry.org>

## What it does

- Six-frame translation in any of the 25 NCBI genetic codes, laid out as a
  codon-aligned nucleotide and protein map. Each track copies on its own, so
  the nucleotide sequence comes out clean while the residues are shown above it.
- Open reading frames found and ranked, with the affinity tags, epitopes,
  protease sites, linkers and fusion partners inside them identified by
  sequence match and local alignment.
- Site-directed mutagenesis: select residues and get the primers, the
  secondary-structure check and the thermocycler program, for substitutions,
  insertions and deletions, several edits at a time.
- Construct checks: frame and junction audit, mixed-base clone calling against
  a sequencing read, primer panel cross-reactivity, internal Shine-Dalgarno
  sites, linker codon inspection.
- Codon work: adaptation index, percent MinMax, rare-codon runs, harmonisation
  between a source and a host, silent restriction-site addition and removal.
- Mutations resolved in the numbering the literature uses rather than the index
  into a deposited sequence.
- A deposit-ready GenBank record with parts as features and mutations written
  in both numbering systems.
- Designs saved, named, reopened and exported as a portable file.

## Codon usage tables

Adaptation, rare-codon calls and harmonisation are statements about a reference
table, not about an organism, and two tables built for one organism from
different sets of genes disagree about which codon each amino acid prefers.
Every table here carries the record it was counted from, the date, the rule
that decided which coding sequences went in, how many there were, and a
checksum. The table in use is written into every design record.

## Running it

Open `index.html`. There is no build step, no install, no account and no
network request: the page is one file and it keeps working from a saved copy.

## Scope

It is software, not a service. It does not order, synthesise or assemble
anything, and it sends nothing anywhere.

Feature identification is sequence matching, not annotation transfer. Check any
construct against your own plasmid map before ordering, and confirm primer and
cycling choices against the kit insert you are using.

## Provenance of the numbers

Translation is validated against Biopython's implementation of the NCBI codon
tables across all 25 codes and all six frames, and the protein parameters
against Biopython's ProtParam. Melting temperatures and free energies use one
nearest-neighbor parameter set throughout. Thermocycler parameters are the
manufacturers' own and are cited on the page, as are the sources for every
tag, partner, linker and signal the page can identify.

## Licence

MIT.
