The shell script assumes that the files are organised as follows and that the experiment has been carried out following the DAMe protocol in Zepeda-Mendoza et al. (2016, BMC Research Notes)

Home  
Home/analysis/  
Home/data/  
Home/data/seqs/  
Home/data/Primers.txt  
Home/data/PSinfo.txt # one for each PCR set  
Home/data/Tags.txt  
Home/data/seqs/fastq.gz  
Home/scripts/  

or 

| Home  # ${HOMEFOLDER} in the script  
&nbsp;&nbsp;&nbsp;&nbsp;|-analysis  # OTU tables and representative seqs are eventually moved to here  
&nbsp;&nbsp;&nbsp;&nbsp;|-data     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-seqs       # fastq.gz files.  Most of the work will occur in this folder  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; *.R1.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; *.R2.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ....  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primers.txt  &nbsp;&nbsp;# DAMe primers list  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; PSinfo.txt   &nbsp;&nbsp;# DAMe PCR Sets information  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Tags.txt     &nbsp;&nbsp;# Tags per PCR  
&nbsp;&nbsp;&nbsp;&nbsp;|-scripts   # location of the scripts  