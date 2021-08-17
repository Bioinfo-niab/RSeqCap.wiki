#!/bin/bash
### 1. Genome Indexing
       ### Variables for running
        SLEN=74 #(1 - read length :if read 2 x 100 PE, this value is 99)
               # length of the genomic sequence around the annotated junction to constructing the splice-junctions database
        GTF="Hv_IBSC_PGSB_r1_HighConf.gtf"             #gtf annotation file
        FNA="150831_barley_pseudomolecules.fasta"            #full path to genome fasta
        THREAD=20                                    #(Number of threads)
        INDEX="GENOME_data"                          #(Genome index folder name)
        READS="rRNACleanReads"
        MAPPING="StarMapping"
        ### Runing
        mkdir -p $INDEX/star
        STAR --runMode genomeGenerate -runThreadN $THREAD --sjdbGTFfile $INDEX/$GTF --genomeDir $(pwd)/$INDEX/star --genomeFastaFiles $INDEX/$FNA

#### 2. Rsem reference preparation
        mkdir -p $INDEX/rsem
        rsem-prepare-reference --gtf $INDEX/$GTF $INDEX/$FNA $INDEX/rsem/rsem

#### 3. Read mapping with STAR (2-pass mode)
        mkdir $MAPPING
        ## TO run first pass mapping
        for i in $READS/*_1.fq.gz
        do
          Basename=$(basename "${i%-sortmerna_1.fq.gz}"); R1=$i; R2=$READS/$Basename"-sortmerna_2.fq.gz"; echo $Basename $R1 $R2
          STAR --genomeDir $INDEX/star --sjdbGTFfile $INDEX/$GTF --readFilesIn $R1 $R2 --readFilesCommand zcat --outSAMtype BAM SortedByCoordinate \
          --outFilterMultimapNmax 10 --outSAMunmapped Within --quantMode TranscriptomeSAM GeneCounts --twopassMode Basic --runThreadN $THREAD \
          --outFileNamePrefix $MAPPING/$Basename --sjdbOverhang 100 --outSAMattrRGline ID:$Basename PL:illumina PU:$Basename"-201710" LIB:KAPA SM:$Basename LB:Basename"-3RNAseq"
        done


#### 4. Estimate expression from pre-computed STAR alignments
        # $1 == STAR alignments bam file # $2 == name of STAR index

        ## To run RSEM
        for i in $MAPPING/*Aligned.toTranscriptome.out.bam
        do
          Basename=$(basename "${i%Aligned.toTranscriptome.out.bam}"); echo $Basename $i
          mkdir -p RSEM/$Basename
          rsem-calculate-expression --bam --no-bam-output -p $THREAD --paired-end --forward-prob 1 $i $INDEX/rsem/rsem RSEM/$Basename/resem >&RSEM/$Basename/rsem.log
        done

### 5. Renaming of files
        cd RSEM
        rm *.results *.out
        ls|while read folder; do echo $folder; cp $folder/resem.genes.results $folder".genes.results"; \
        cp $folder/resem.isoforms.results $folder".isoforms.results"; done

## 6. Gene and isoform matrix generation
        GeneSamples=`ls|grep "genes.results"|tr "\n" " "`;
        IsoformsSamples=`ls|grep "isoforms.results"|tr "\n" " "`;

        echo "Gene data matrix construction start "
        rsem-generate-data-matrix $GeneSamples >RSEM_genes_results1.out
        rsem-generate-data-matrix $IsoformsSamples >RSEM_isoforms_results1.out

        `cat RSEM_genes_results1.out|head -n 1|sed 's/.genes.results"//g;s/"//g;s/^\t/Genes\t/' >GeneHeader.txt`
        `cat RSEM_isoforms_results1.out|head -n 1|sed 's/.isoforms.results"//g;s/"//g;s/^\t/Transcripts\t/' >IsoformHeader.txt`

        cat GeneHeader.txt RSEM_genes_results1.out|grep -v ".results"|sed 's/"//g' >RSEM_genes_results.out
        cat IsoformHeader.txt RSEM_isoforms_results1.out|grep -v "results"|sed 's/"//g' >RSEM_isofroms_results.out

        rm RSEM_genes_results1.out RSEM_isoforms_results1.out GeneHeader.txt IsoformHeader.txt

