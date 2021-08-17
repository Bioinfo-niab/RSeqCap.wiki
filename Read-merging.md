#!/usr/bin/bash
## 7. Read merging
      find rRNACleanReads -name "*_1.fq.gz"|sort|while read FW
        do
                FILEBASE=$(basename "${FW%-sortmerna_1.fq.gz}")
                RV=$(echo $FW|sed 's/_1/_2/');
                echo -e "R1="$FW"\tR2="$RV"\t"SampleName:$FILEBASE
                pear -f $FW -r $RV -o Merge_rRNACleanRead/$FILEBASE
       done
