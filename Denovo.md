#!/usr/bin/bash

LEFT=$(find rRNACleanReads/ -name "*-sortmerna_1.fq.gz"|tr "\n" ","|sed 's/,$//')

RIGHT=$(find rRNACleanReads/ -name "*-sortmerna_2.fq.gz"|tr "\n" ","|sed 's/,$//')

echo -e $LEFT"\n"$RIGHT

/bioinfo/trinityrnaseq-Trinity-v2.5.0/Trinity --seqType fq --left $LEFT --right $RIGHT --CPU 20 --max_memory 256G  --full_cleanup

