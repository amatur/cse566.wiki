Login to ACI.
`ssh aur1111@aci-b.aci.ics.psu.edu`

`qsub -I -A open -l walltime=2:00:00 -l nodes=1:ppn=1`


`cd cse566/bcalm/build`   
`git clone https://github.com/amatur/cse566/`   
`module load gcc`   


FASTA SIZE SH
```bash 
for f in *.fastq
do
  	echo $f
        paste - - - - < $f | cut -f 1,2 | sed 's/^@/>/' | tr "\t" "\n" > $f.fa
done

#for f in *.fa
#do
#	sed -e 's/.*/>\n&/' -i $f
####    sed -e '/^>/d' -i  $f
#done

echo "before gzip"
for f in *.fastq.fa
do
  	du -m $f | cut -f1
        gzip $f
done

```