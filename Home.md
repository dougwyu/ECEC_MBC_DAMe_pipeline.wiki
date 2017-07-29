Welcome to the ECEC_MBC_DAMe_pipeline wiki!

The shell script assumes that the files are organised as follows

| Home  # ${HOMEFOLDER} in the script  
     |-analysis  # OTU tables and representative seqs are eventually moved to here  
     |-data   # sequences  
        Primers.txt  # DAMe primers list  
        PSinfo.txt   # DAMe PCR Sets information  
        Tags.txt     # Tags per PCR  
        |-seqs       # fastq.gz files.  Most of the work will occur in this folder  
          |- *.R1.fastq.gz  
          |- *.R2.fastq.gz  
          |- ....  
     |-scripts   # location of the scripts  
  

