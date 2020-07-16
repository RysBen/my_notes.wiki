# Variant Call Format, vcf
1. CHROM
2. POS
3. ID, variant ID.
4. REF
5. ALT
6. QUAL, Phred quality.
7. FILTER, filter status.
8. INFO
  + DP, read depth
  + AC, Allele Count; 
  + AF, Allele Frequency; 
  + AN, Allele Number
  + ...
9. FORMAT
  + AD, Allele Depth
  + DP, Depth
  + GT, genotype
  + GQ
  + GL
  + ...