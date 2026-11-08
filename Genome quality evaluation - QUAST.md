**Activating the QUAST Conda Environment**



conda activate quast\_env





**Navigating to the QUAST Installation Directory**



cd \~/quast-5.3.0





**Creating Analysis Working Directories**



mkdir  -p \~/quast\_analysis1





**Transferring Genome Assemblies to the Analysis Directory**





mv /mnt/c/Users/pethm/Downloads/BR{1..90}.fasta \~/quast\_analysis3/







**Combining Multiple Genome Assemblies into a Single FASTA File**



cat \~/quast\_analysis3/BR\*.fasta > \~/quast\_analysis3/combined\_BR90.fasta





**Assessing Genome Assembly Quality Using QUAST**





\~/quast-5.3.0/quast.py -o \~/quast\_analysis3/quast\_output \~/quast\_analysis3/combined\_BR90.fasta





**Exporting QUAST Results to the Local Downloads Directory**



mv \~/quast\_analysis3/quast\_output /mnt/c/Users/pethm/Downloads/



