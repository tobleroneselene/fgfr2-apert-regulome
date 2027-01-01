# Exon 7 Cis Window Notes

- Gene: FGFR2, minus strand
- Transcript: ENST00000358487.10
- Exon 7: ENSE00003530900, GRCh38 chr10:121519979-121520169, 191 bp
- Cis window: chr10:121519779-121520369, 591 bp
- Transcript-orientation layout:
  - 1-200: intron 6 flank (acceptor AG at 199-200)
  - 201-391: exon 7 (starts AGCGATCGCC..., ends at 391 G)
  - 392-591: intron 7 flank (donor GT at 392-393)
- Variant: chr10:121520163 G>C (plus strand)
- Window position: 207 (C>G on transcript strand)
- Reading frame in exon 7:
  - 201-202 AG (completes codon 250, phase-1 intron)
  - 203-205 CGA = Arg251
  - 206-208 TCG = Ser252 (WT) -> TGG = Trp252 (mutant)
  - 209-211 CCT = Pro253 (confirms frame, P253R site)
- Sequence sources:
  - WT: Ensembl REST 10:121519779..121520369:-1
  - Mutant: manual C>G substitution at position 207
