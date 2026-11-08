**Make BLAST databases**



makeblastdb -in RP.faa -dbtype prot -out RP\_db

makeblastdb -in LP.faa -dbtype prot -out LP\_db

makeblastdb -in BR.faa -dbtype prot -out BR\_db

makeblastdb -in BA.faa -dbtype prot -out BA\_db







**BLASTP with alignment coordinates (ALL genomes)**



**Lysinibacillus pakistanensis (LP)**



blastp \\

-query Fe\_tolerant\_genes\_db.fasta \\

-db LP\_db \\

-out LP\_hits\_with\_coords.tsv \\

-outfmt "6 qseqid sseqid pident length qlen slen sstart send evalue bitscore" \\

-evalue 1e-5 \\

-num\_threads 8







**Filtering strong Fe-gene hits (ALL genomes)**





awk -F"\\t" 'BEGIN{OFS="\\t"} ($9<=1e-5)\&\&($3>=40)\&\&(($4/$5)\*100>=50)\&\&($10>=50){print}' \\

LP\_hits\_with\_coords.tsv > LP.filtered.tsv



awk -F"\\t" 'BEGIN{OFS="\\t"} ($9<=1e-5)\&\&($3>=40)\&\&(($4/$5)\*100>=50)\&\&($10>=50){print}' \\

RP\_hits\_with\_coords.tsv > RP.filtered.tsv



awk -F"\\t" 'BEGIN{OFS="\\t"} ($9<=1e-5)\&\&($3>=40)\&\&(($4/$5)\*100>=50)\&\&($10>=50){print}' \\

BR\_hits\_with\_coords.tsv > BR.filtered.tsv



awk -F"\\t" 'BEGIN{OFS="\\t"} ($9<=1e-5)\&\&($3>=40)\&\&(($4/$5)\*100>=50)\&\&($10>=50){print}' \\

BA\_hits\_with\_coords.tsv > BA.filtered.tsv







**Remove BLAST redundancy (best hit per query)**





sort -k1,1 -k10,10nr LP.filtered.tsv > LP.sorted.tsv

awk '!seen\[$1]++' LP.sorted.tsv > LP\_best\_hit\_per\_query.tsv



sort -k1,1 -k10,10nr RP.filtered.tsv > RP.sorted.tsv

awk '!seen\[$1]++' RP.sorted.tsv > RP\_best\_hit\_per\_query.tsv



sort -k1,1 -k10,10nr BR.filtered.tsv > BR.sorted.tsv

awk '!seen\[$1]++' BR.sorted.tsv > BR\_best\_hit\_per\_query.tsv



sort -k1,1 -k10,10nr BA.filtered.tsv > BA.sorted.tsv

awk '!seen\[$1]++' BA.sorted.tsv > BA\_best\_hit\_per\_query.tsv





**Prepare coordinate files (normalize sstart / send)**





awk -F"\\t" 'BEGIN{OFS="\\t"}{

  start=($7<$8?$7:$8);

  end=($7>$8?$7:$8);

  print $2,start,end

}' LP\_best\_hit\_per\_query.tsv > LP\_coords.tsv



awk -F"\\t" 'BEGIN{OFS="\\t"}{

  start=($7<$8?$7:$8);

  end=($7>$8?$7:$8);

  print $2,start,end

}' RP\_best\_hit\_per\_query.tsv > RP\_coords.tsv





awk -F"\\t" 'BEGIN{OFS="\\t"}{

  start=($7<$8?$7:$8);

  end=($7>$8?$7:$8);

  print $2,start,end

}' BR\_best\_hit\_per\_query.tsv > BR\_coords.tsv



awk -F"\\t" 'BEGIN{OFS="\\t"}{

  start=($7<$8?$7:$8);

  end=($7>$8?$7:$8);

  print $2,start,end

}' BA\_best\_hit\_per\_query.tsv > BA\_coords.tsv





**Extract EXACT BLAST-aligned protein regions**



seqkit subseq --bed LP\_coords.tsv LP.faa > LP\_Fe\_exact\_regions.faa



seqkit subseq --bed RP\_coords.tsv RP.faa > RP\_Fe\_exact\_regions.faa



seqkit subseq --bed BR\_coords.tsv BR.faa > BR\_Fe\_exact\_regions.faa



seqkit subseq --bed BA\_coords.tsv BA.faa > BA\_Fe\_exact\_regions.faa









**remove remaining redundancy (FINAL step)**

\*\*Option A — Remove only exact duplicates (SAFE, recommended) \*\*



seqkit rmdup LP\_Fe\_exact\_regions.faa > LP\_Fe\_exact\_regions\_NR.faa

seqkit rmdup RP\_Fe\_exact\_regions.faa > RP\_Fe\_exact\_regions\_NR.faa

seqkit rmdup BR\_Fe\_exact\_regions.faa > BR\_Fe\_exact\_regions\_NR.faa

seqkit rmdup BA\_Fe\_exact\_regions.faa > BA\_Fe\_exact\_regions\_NR.faa





✔️ Keeps biological variation

✔️ Removes literal duplicates only

