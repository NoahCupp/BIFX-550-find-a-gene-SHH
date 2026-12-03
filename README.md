# SHH: Find-a-Gene analysis in Squalus acanthias

BIFX-550 Computational Functional Genomics, Hood College, Fall 2026
Author: Noah Cupp GitHub: Noah Cupp

## Summary

[Two or three sentences: the starting protein you searched with, the novel candidate you found and in which organism, and your key finding.]

The starting protein chosen for this study was the Human Sonic Hedgehog protein (SHH). This protein was chosen for its role in development along with its interesting evolutionary past as a highly conserved gene. The novel candidate gene I found was in *Squalus_acanthias* along with its candidate ID ES788491.1. The key finding of this project is finding an SHH gene that was unlabeled in the spiny dogfish.

| Item | Value |
|---|---|
| Starting protein | SHH |
| Starting species | *Homo sapiens* |
| Starting accession | UniProt Q15465 |
| Novel candidate | ES788491.1_ORF3 |
| Source organism |  | *Squalus acanthias* (spiny dogfish)
| Source nucleotide record |  | ES788491.1 (EST, clone SA_MX2_12b08; 662 nt), ORF at nt 2-661, + strand, frame 2 
| Novelty evidence | top hit sonic hedgehog protein, *Heptranchias perlo* (XP_067855347.1), 94.06% identity, E = 2e-149, 100% query cover; no 100% identical hit among top results  |
| Structure prediction | SWISS-MODEL homology model; GMQE 0.89; QMEANDisCO Global 0.45 |
| PDB 7E2I (cryo-EM, Sonic hedgehog N-terminal domain with Dispatched 1), 82.57% sequence identity |  |

## Repository structure

```
.
├── README.md           project summary (this file)
├── data/               sequences in FASTA format
├── scripts/            commands, notebooks, and the analysis log
├── results/
│   ├── blast/          tBLASTn and BLASTp output
│   ├── msa/            multiple sequence alignment
│   ├── tree/           phylogenetic tree files and images
│   └── structure/      predicted models, images, PDB comparison
└── report/             bifx550c written report (Word)
```

## Workflow

| Step | Task | Tool | Output |
|---|---|---|---|
| 1 | Choose a starting protein | UniProt or NCBI Protein | `data/SHH_human_Q15465.fasta` |
| 2 | Search for a candidate novel gene | tBLASTn against WGS or TSA | *Homo sapiens* (taxid 9606) excluded; selected hit ES788491.1 (*S. acanthias*), 75% identity (179/238), E = 9e-114, frame +2 `results/blast/` |
| 3 | Retrieve and translate the ORF | NCBI ORFfinder on ES788491.1 (standard code, "any sense codon" start, minimum ORF 75 nt); ORF3 selected (+ strand, frame 2, nt 2-661, 220 aa) |`data/ES788491.1_ORF3_protein.fasta`  |
| 4 | Confirm novelty | NCBI BLASTp, ORF3 vs ClusteredNR; top hit *Heptranchias perlo* SHH (XP_067855347.1), 94.06% identity, E = 2e-149 | `results/blast/` |
| 5 | Multiple sequence alignment |  MAFFT v7.511 web server, default settings; 13 protein sequences   | `results/msa/` |
| 6 | Phylogenetic tree | MAFFT web server tree tool: Neighbor-Joining, 1000 bootstrap replicates; *Drosophila* hedgehog as outgroup  | `results/tree/` |
| 7 | Structure prediction and comparison | SWISS-MODEL (template-based homology modeling; template H3ATP8.1, AlphaFold DB model of coelacanth SHHA, 81.11% identity). Human SHH structure (AF-Q15465-F1) taken from the AlphaFold Database and compared visually with the ORF3 model  | `results/structure/` |
| 8 | Selection analysis (optional) | [HyPhy or PAML] | `results/selection/` |
| 9 | Discussion | | `report/` |

Tool versions, access dates, and parameters for every step are recorded in [scripts/README.md](scripts/README.md).

## Key results

### Novelty
To assess novelty, the translated ORF3, BLASTp was used against NCBI ClusteredNR database. The top clusters were all annotated Sonic hedgehog orthologs from sharks, rays, and skates. The best match was Heptranchias perlo SHH (XP_067855347.1), with 94.06% identity, an E-value of 2e-149, and 100% query coverage. No cluster among the top hits showed 100% identity to the query. Its also important to note that the GenBank record had no annotated SHH homologs in the DogShark.

### Alignment and phylogeny
In a MAFT allignment using the Neighbor-Joining tree method (1000 bootstraps) and  13 hedgehog proteins (SHH orthologs, the paralogs IHH and DHH, and a *Drosophila* outgroup), the N-terminal signaling domain is highly conserved across vertebrates and still recognizable in the fly. The N-terminal leader, and the C-terminal tail are the most variable.ORF3 falls inside the SHH clade (bootstrap 99), separate from IHH and DHH, and is sister to *H. perlo* SHH (95). SHH and IHH are sister groups (99). Human and mouse SHH unexpectedly grouped with the cartilaginous fish (support only 45), probably because of their divergent C-terminal extension, and relationships among the sharks and skate had low support (48-65).


### Structure
SWISS-MODEL built a model of ORF3 The closest experimental structure is PDB  (structure of the SHH N-terminal domain with Dispatched 1) at 82.57% sequence identity, covering the N-terminal domain only. I compared the model with human SHH (AlphaFold DB, AF-Q15465-F1) by eye, without superimposing the structures. Both show a mixed α/β core in the shared region. ORF3 lacks the N-terminal leader and C-terminal end of human SHH, which includes long, low-confidence loops and a Gly-rich tail.


## Limitations and next steps
Some of the biggest limitations while working on this project include that ORF3 was only a partial sequence compared to the the full SHH gene sequence. I would like to try different phylogenetic tree methods to build confidence on my previous results. I would also like to gather a tissue sample of the dog shark to analyze a biological sample from wet lab to get a true understanding of its complexity.


## Reproducing this analysis

Inputs are in `data/`. Every step, with its tool, version or access date, parameters, input, and output, is listed in the analysis log in [scripts/README.md](scripts/README.md). Following that log in order reproduces the results in `results/`.

## Use of AI tools

Claude (Anthropic) was used throughout this project as a guide and writing aid.

## References

UniProt (Q15465, SHH_HUMAN) | Accessed 11/19/2026 | Starting protein sequence |
| NCBI BLAST (tBLASTn, BLASTp), https://blast.ncbi.nlm.nih.gov | Accessed 10/4/2026; final searches run 11/19/2026 (RIDs FYP62D0N014, FYYBD23Y014) | Candidate search and novelty check |
| NCBI Nucleotide / Protein (GenBank ES788491.1; XP_/ABM_ records) | Accessed 11/19/2026 | Source EST record and homolog sequences |
| NCBI ORFfinder, https://www.ncbi.nlm.nih.gov/orffinder/ | Accessed 10/4/2026; final run 11/19/2026 | ORF translation |
| MAFFT v7.511 web server, https://mafft.cbrc.jp/alignment/server/ |  software page retrieved 11/16/2026 | Multiple sequence alignment and Neighbor-Joining tree |
| SWISS-MODEL, https://swissmodel.expasy.org | Retrieved 11/24/2026 | Homology modeling |
| AlphaFold Protein Structure Database, https://alphafold.ebi.ac.uk | Retrieved 11/16/2026 | Human SHH structure (AF-Q15465-F1) and the SWISS-MODEL template |
| RCSB Protein Data Bank (PDB 7E2I) | Retrieved 11/24/2026  | Closest experimental structure |
| MedlinePlus Genetics, *SHH gene*, https://medlineplus.gov/genetics/gene/shh/ | Accessed 10/4/2026 | SHH biological background |
