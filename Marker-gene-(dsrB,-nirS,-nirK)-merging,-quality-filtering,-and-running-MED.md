# Steps for all maker genes
1.  I downloaded each of the marker gene files nirS, dsrB, and nrfA from a (google drive) [https://drive.google.com/drive/u/1/folders/0B77oGC7t35HOTmxfQXJIa1g0WGM] and set up a separate directory for each sample within a directory of the marker gene.  There are 48 total samples for each of the genes.  
2.  Do something like this to create a directory for each of the samples that will contain each R1 and R2 file/sample

     ls *.gz | cut -f 1 -d "_" | sort | uniq > samples.txt
     for i in `cat samples.txt`; do mkdir $i; done
     for i in `cat samples.txt`; do mv $i*.fastq $i; done

3.  Make a file that resembles the 00_DEMULTIPLEXING_REPORT(since these reads are already demultiplexed).  The file looks like this

    sample	r1	r2
    P1-0-0-5	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-0-0-5/P1-0-0-5_S25_L001_R1_001.fastq	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-0-0-5/P1-0-0-5_S25_L001_R2_001.fastq
    P1-1-5-2	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-1-5-2/P1-1-5-2_S26_L001_R1_001.fastq	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-1-5-2/P1-1-5-2_S26_L001_R2_001.fastq
    P1-16-16-6	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-16-16-6/P1-16-16-6_S30_L001_R1_001.fastq	/Users/joevineis/Dropbox/oxygen_gradient/nirS/P1-16-16-6/P1-16-16-6_S30_L001_R2_001.fastq

# nirS

