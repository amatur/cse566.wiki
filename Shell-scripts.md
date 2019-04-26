Count Number of Edges    
`grep -o -i "L:" list_reads.unitigs.fa | wc -l`

Maximum unitig length   
`grep '>' list_reads.unitigs.fa |  cut -d : -f3 | cut -d ' ' -f1 | sort -n | tail -n 1`

Count number of nodes   
`grep '>' list_reads.unitigs.fa | tail -n 1`