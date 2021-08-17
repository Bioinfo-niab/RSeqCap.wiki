#!/bin/bash


## 1. Creation of project ##############

       #mkdir -p -v Raw Trim FastQC/FastQC_Raw FastQC/FastQC_Trim FastQC/FastQC_rRNAClean               # FastQC
       #mkdir -p -v MultiQC/MultiQC_Raw MultiQC/MultiQC_Trim MultiQC/MultiQC_rRNAClean                  # multiQC
       #mkdir -p -v Mapping                                                                             # Mapping
       #mkdir -p -v SortmeRNA rRNACleanReads                                                            # SortmeRNA

## 2. Raw data Qaulity assessment  ################

        # FastQC  and multiQC tool for data (Check fastqc availbility from terminal just typing fastqc)
        #fastqc -o FastQC/FastQC_Raw Raw/*.gz -t 10 #  use -t: number of processer
        #multiqc FastQC/FastQC_Raw -o MultiQC/MultiQC_Raw

## 3. Qaulity Control  ################

        #find Raw/ -name "*.fq.gz"|sort|while read FW
        #do
        #       read RV
        #       FILEBASE=$(basename "${FW%-sortmerna_R1.fq.gz}")
        #       Sample=$(echo $FILEBASE|cut -d "_" -f 1-2)
        #       echo -e "R1="$FW"\tR2="$RV "\t" $FILEBASE "\t Sample name=" $Sample
        #       java -jar /bioinfo/Trimmomatic-0.36/trimmomatic-0.36.jar PE $FW $RV \
        #       "Trim/$Sample-SortmeRNAtrim_1.fq.gz" "Trim/$Sample-SortmeRNAtrim-unpaired_1.fq.gz" \
        #       "Trim/$Sample-SortmeRNAtrim_2.fq.gz" "Trim/$Sample-SortmeRNAtrim-unpaired_2.fq.gz"  \
        #       ILLUMINACLIP:"/bioinfo/Trimmomatic-0.36/adapters/TruSeq3-PE-2.fa":2:30:10 \
        #       SLIDINGWINDOW:5:20 MINLEN:50 2> "$Sample-timmomatic.log"
        #done

## 4. Trim data Qaulity assessment  ################

       fastqc -o FastQC/FastQC_Trim Trim/*/*.gz -t 10 #  use -t: number of processer
       multiqc FastQC/FastQC_Trim -o MultiQC/MultiQC_Trim

## 5. rRNA sorting Control ###########
<<Comment
SORTMERNADIR="/bioinfo/sortmerna-2.1b/"
SORTMERNA_DB="/bioinfo/sortmerna-2.1b/rRNA_databases/silva-bac-16s-id90.fasta,/bioinfo/sortmerna-2.1b/index/silva-bac-16s-db:/bioinfo/sortmerna-2.1b/rRNA_databases/silva-bac-23s-id98.fasta,/bioinfo/sortmerna-2.1b/index/silva-bac-23s-db:/bioinfo/sortmerna-2.1b/rRNA_databases/silva-arc-16s-id95.fasta,/bioinfo/sortmerna-2.1b/index/silva-arc-16s-db:/bioinfo/sortmerna-2.1b/rRNA_databases/silva-arc-23s-id98.fasta,/bioinfo/sortmerna-2.1b/index/silva-arc-23s-db:/bioinfo/sortmerna-2.1b/rRNA_databases/silva-euk-18s-id95.fasta,/bioinfo/sortmerna-2.1b/index/silva-euk-18s-db:/bioinfo/sortmerna-2.1b/rRNA_databases/silva-euk-28s-id98.fasta,/bioinfo/sortmerna-2.1b/index/silva-euk-28s:/bioinfo/sortmerna-2.1b/rRNA_databases/rfam-5s-database-id98.fasta,/bioinfo/sortmerna-2.1b/index/rfam-5s-db"


        find Trim/ -name "*R1_001.fastq"|sort|while read FW
        do
                FILEBASE=$(basename "${FW%R1_001.fastq}")
                RV=$(echo $FW|sed 's/_R1_/_R2_/'); Sample=$(echo $FILEBASE|cut -d "_" -f 1)
                echo -e "R1="$FW"\tR2="$RV"\t"SampleName:$Sample

                #gunzip "$FW" "$RV" ## Uncompressing of files
                READ_FW=$FW
                READ_RV=$RV

                #READ_FW="${FW%.gz}"
                #READ_RV="${RV%.gz}"
                echo -e "\n ### 2. Files for merged pair: $READ_FW $READ_RV for $Sample"

                /bioinfo/sortmerna-2.1b/scripts/merge-paired-reads.sh "$READ_FW" "$READ_RV" "${Sample}_interleaved.fq"

                echo -e "### 3. Running SortMeRNA for $Sample"
                sortmerna --ref $SORTMERNA_DB --reads "${Sample}_interleaved.fq" --aligned \
                SortmeRNA/"${Sample}-rRNA-hits" --other "${Sample}-sortmerna" --log -a 30 -v --paired_in --fastx

                echo -e "\n ### 4. Unmerging SortMeRNA filtered pairs for $Sample"
                /bioinfo/sortmerna-2.1b/scripts/unmerge-paired-reads.sh "${Sample}-sortmerna.fq" rRNACleanReads/"${Sample}-sortmerna_1.fq" rRNACleanReads/"${Sample}-sortmerna_2.fq"

                echo -e "\n ### 5. Doing cleanup for $Sample"
                gzip "$READ_FW" "$READ_RV" rRNACleanReads/"${Sample}-sortmerna_1.fq" rRNACleanReads/"${Sample}-sortmerna_2.fq" SortmeRNA/"${Sample}-rRNA-hits.fq"
                rm "${Sample}_interleaved.fq" "${Sample}-sortmerna.fq"

        done

## 6. Trim data Qaulity assessment  ################

        #fastqc -o FastQC/FastQC_rRNAClean rRNACleanReads/*.gz -t 10 #  use -t: number of processer
        #multiqc FastQC/FastQC_rRNAClean -o MultiQC/MultiQC_rRNAClean
Comment

## 7. Read merging
  
       find rRNACleanReads -name "*_1.fq.gz"|sort|while read FW
        do
                FILEBASE=$(basename "${FW%-sortmerna_1.fq.gz}")
                RV=$(echo $FW|sed 's/_1/_2/');
                echo -e "R1="$FW"\tR2="$RV"\t"SampleName:$FILEBASE
                pear -f $FW -r $RV -o Merge_rRNACleanRead/$FILEBASE
       done



