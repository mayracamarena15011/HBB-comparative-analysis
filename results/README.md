# Analysis Results

This directory stores output files generated from multiple sequence alignments:
- Multiple sequence alignment files (`.aln`) from Clustal Omega and MUSCLE
- Pairwise Percent Identity Matrix
- Neighbor-Joining phylogenetic tree files (`.dnd` / Newick format)
- Data Quality Check: Before running the alignments, I checked the sequence lengths and starting letters of the proteins I pulled from NCBI. I noticed a few results were much too long or missing the normal beta-globin starting pattern (MVHL/MLTA), which happens when unrelated proteins share the same gene nickname (HBB). I removed those wrong sequences so only verified beta-globin proteins (145–148 amino acids long) went into my final mammalian_HBB_compiled.fasta file.
