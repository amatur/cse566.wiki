Login to ACI.
`ssh aur1111@aci-b.aci.ics.psu.edu`

`qsub -I -A open -l walltime=2:00:00 -l nodes=1:ppn=1`


`cd cse566/bcalm/build`   
`git clone https://github.com/amatur/cse566/`   
`module load gcc`   