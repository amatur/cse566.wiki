DOCKS

```bash
for f in *.txt
do
	sed -e 's/.*/>\n&/' -i $f 	
	/storage/home/a/aur1111/work/dsk/build/bin/dsk  -file $f -kmer-size 10
done



for f in *.h5
do
        ~/work/cosmo/cosmo-build -k 11 $f
done
```


FASTQ TO FASTA   
```bash
paste - - - - < file.fq | cut -f 1,2 | sed 's/^@/>/' | tr "\t" "\n" > file.fa
```