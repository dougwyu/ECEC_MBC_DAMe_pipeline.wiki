Welcome to the ECEC_MBC_DAMe_pipeline wiki!

The shell script assumes that the files are organised as follows:

Home  
Home/analysis  
Home/data  
Home/data/seqs  
Home/data/seqs/fastq.gz  
Home/scripts  

or 

| Home  # ${HOMEFOLDER} in the script  
&nbsp;&nbsp;&nbsp;&nbsp;|-analysis  # OTU tables and representative seqs are eventually moved to here  
&nbsp;&nbsp;&nbsp;&nbsp;|-data   # sequences  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-seqs       # fastq.gz files.  Most of the work will occur in this folder  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|- *.R1.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|- *.R2.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|- ....  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Primers.txt  # DAMe primers list  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PSinfo.txt   # DAMe PCR Sets information  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tags.txt     # Tags per PCR  
&nbsp;&nbsp;&nbsp;&nbsp;|-scripts   # location of the scripts  