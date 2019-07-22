```bash
PUFFERFISH_DIR=/storage/home/aur1111/work/pufferfish/build/src
pufferized_gfa_file=out_prefix.unitigs.fa.pufferized.gfa
K=31
fixed_fasta=/storage/home/aur1111/scratch/ecoli/ERR008613.fasta
out_dir=/storage/home/aur1111/scratch/ecoli/

$PUFFERFISH_DIR/bcalm_pufferize -k $K -r $fixed_fasta -u $pufferized_gfa_file
$PUFFERFISH_DIR/pufferfish index -k $K -g $pufferized_gfa_file -r $fixed_fasta -o $out_dir
```