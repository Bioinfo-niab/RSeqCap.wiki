#!/usr/bin/bash

#### 1. Merging of Genotype replicates in Genotype
   cat Genotype.ids |while read line; do echo $line

   find rRNACleanReads -name "*.fq.gz"|grep $line|grep "_1"|xargs zcat|gzip -9 >SNPs/$line"_R1.fq.gz"

   find rRNACleanReads -name "*.fq.gz"|grep $line|grep "_2"|xargs zcat|gzip -9 >SNPs/$line"_R2.fq.gz"

  done 

#### 2. mapping
`` REF="GENOME_data/150831_barley_pseudomolecules.fasta"
#GTF="Hv_IBSC_PGSB_r1_HighConf.gtf"
#INDEX="GENOME_data"
MAPPING="SNPs_Mapping"
#THREAD=1
#READS="SNPs_Reads"
        ## TO run first pass mapping
        for i in $READS/*_R1.fq.gz
        do
          Basename=$(basename "${i%_R1.fq.gz}"); R1=$i; R2=$READS/$Basename"_R2.fq.gz"; echo $Basename $R1 $R2
          STAR --genomeDir $INDEX/star --sjdbGTFfile $INDEX/$GTF --readFilesIn $R1 $R2 --readFilesCommand zcat --outSAMtype BAM SortedByCoordinate \
          --outFilterMultimapNmax 10 --outSAMunmapped Within --quantMode TranscriptomeSAM GeneCounts --twopassMode Basic --runThreadN $THREAD \
          --outFileNamePrefix $MAPPING/$Basename --sjdbOverhang 100 --outSAMattrRGline ID:$Basename PL:illumina PU:$Basename"-201710" LIB:KAPA SM:$Basename LB:$Basename"-3RNAseq"
        done``


#### 3. FreeBayes running
#ls SNPs_Mapping/*Aligned.sortedByCoord.out.bam >BAM_list_forSNPs
#freebayes --fasta-reference ${REF} --bam-list BAM_list_forSNPs --vcf $MAPPING/Barley_SeqCap.vcf


### 4. Summary generation and filtering
rtg vcfstats $MAPPING/Barley_SeqCap.vcf >$MAPPING/Barley_SeqCap_Vcf_RTG_result.txt

# separate indels
#vcftools --vcf $vcf --keep-only-indels --recode --recode-INFO-all --out output_indels-only.vcf
vcftools --vcf $MAPPING/Barley_SeqCap.vcf --keep-only-indels --recode --recode-INFO-all --out $MAPPING/BarleySeqCap_indels-only.vcf

# separate SNPs
#vcftools --vcf $vcf --remove-indels --recode --recode-INFO-all --out output_snps-only.vcf
vcftools --vcf $MAPPING/Barley_SeqCap.vcf --remove-indels --recode --recode-INFO-all --out $MAPPING/BarleySeqCap_snps-only.vcf

### Filtering
vcftools --vcf $MAPPING/BarleySeqCap_snps-only.vcf.recode.vcf --max-missing 1 --mac 3 --minQ 30 --recode --recode-INFO-all --out $MAPPING/BarleySeqCap_snps-only_max_missing_1_mac_3_minq_30.vcf
