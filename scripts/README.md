# scripts/

Commands, notebooks, and scripts used in the analysis, plus the analysis log below. For web tools, the log is the method: record enough that someone else could repeat the step and get the same result.

## Analysis log
| Step | Tool and version or access date | Input | Key parameters | Output |
|---|---|---|---|---|
| 1 | UniProt, web, 2026-11-19 | accession Q15465 (SHH_HUMAN, *Homo sapiens*) | canonical sequence, FASTA, 462 aa | `data/query_SHH_Q15465.fasta` |
| 2 | NCBI tBLASTn, web, 2026-11-19 (RID FYP62D0N014) | `data/query_SHH_Q15465.fasta` | database: est; organism: exclude *Homo sapiens* (taxid 9606); other settings at NCBI defaults; hit chosen by E-value < 1e-10 and < 100% identity in a less-annotated species; selected hit ES788491.1 (*Squalus acanthias*), aligned nt 5-661, 179/238 identities (75%), E = 9e-114, frame +2 | `results/blast/tblastn_est_hits.csv`, `results/blast/tblastn_top_hits.png` |
| 3 | NCBI ORFfinder, web, 2026-11-19 | EST ES788491.1 (662 nt) | genetic code 1 (standard); start codon: any sense codon; minimal ORF length 75 nt; nested ORFs not ignored; 18 ORFs found; ORF3 selected (+ strand, frame 2, nt 2-661, 220 aa, open at both ends) | `data/novel_ES788491.1_ORF3.fasta` |
| 4 | NCBI BLASTp, web, 2026-11-19 (RID FYYBD23Y014) | `data/novel_ES788491.1_ORF3.fasta` | database: ClusteredNR; no organism filter; other settings at NCBI defaults; top hit *Heptranchias perlo* SHH (XP_067855347.1), 94.06% identity, E = 2e-149, 100% query cover | `results/blast/blastp_nr_hits.csv` |
| 5 | MAFFT v7.511, web server (mafft.cbrc.jp/alignment/server), 2026-12-02 | `data/msa_input.fasta` (13 sequences) | default settings; Clustal-format output | `results/msa/msa_mafft.aln`, `results/msa/msa_mafft.png` |
| 6 | MAFFT web server, phylogenetic tree tool, 2026-12-02 | `results/msa/msa_mafft.aln` | method: Neighbor-Joining; model: JTT; 197 sites; alpha: ∞; bootstrap replicates: 1000; *Drosophila* hedgehog as the outgroup | `results/tree/tree_nj.nwk`, `results/tree/tree_nj.png` |
| 7 | SWISS-MODEL, web, 2026-11-24; human SHH from AlphaFold DB, 2026-11-16 | `data/novel_ES788491.1_ORF3.fasta` | automated template search; template H3ATP8.1 (AlphaFold DB model of coelacanth SHHA, 81.11% identity); monomer; GMQE 0.89; QMEANDisCo [value]; closest PDB entry 7E2I (82.57% identity); compared visually with human SHH (AF-Q15465-F1), not superimposed | `results/structure/model_swissmodel.pdb`, `results/structure/model_swissmodel_confidence.png` |

