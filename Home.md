Steps:  

Login to aci   
`ssh aur1111@aci-b.aci.ics.psu.edu`

Request a node with 1 cores for 1 hour   
`qsub -I -A open -l walltime=1:00:00 -l nodes=1:ppn=1:basic`   

(Open interactive job session with 64 nodes:    `qsub -I -A open -l nodes=1:ppn=64 -l walltime=1:00:00`)


Download data from gage   
```
wget http://gage.cbcb.umd.edu/data/Hg_chr14/Data.original/frag_1.fastq.gz
wget http://gage.cbcb.umd.edu/data/Hg_chr14/Data.original/frag_2.fastq.gz
``` 

Load modules:   
```
module load gcc/{tab}
module load cmake/{tab}
```

Follow the steps from:
[BCALM2](https://github.com/GATB/bcalm/blob/master/README.md)

While using cmake, do this:   
```
cmake -DCMAKE_C_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/gcc -DCMAKE_CXX_COMPILER=/opt/rh/devtoolset-7/root/usr/bin/g++ ..
```

`tar -xzvf *.tgz`


Run  
```
./bcalm -in  list_reads  -kmer-size 21 -abundance-min 2
```

  
