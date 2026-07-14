# BAM-Alignment-Extractor
                Input
                   │
                   ▼
          Sorted & Indexed BAM
                   │
                   ▼
          Reference Genome FASTA
                   │
                   ▼
       Select Genomic Coordinates
                   │
                   ▼
         Read BAM Alignments
                   │
                   ▼
          Parse CIGAR String
                   │
      ┌────────────┼─────────────┐
      ▼            ▼             ▼
   Match        Insertion     Deletion
      │            │             │
      └────────────┼─────────────┘
                   ▼
      Reconstruct Aligned Sequence
                   │
                   ▼
          Write FASTA-like Output
                   │
                   ▼
          aligned_reads.txt
