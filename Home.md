The shell script assumes that the experiment been carried out following the DAMe protocol in Zepeda-Mendoza et al. (2016, BMC Research Notes) and that the files are organised into three subfolders (analysis/, data/, & scripts/) with the fastq.gz sequence files kept in a subsubfolder (data/seqs/).  

Home  
Home/analysis/   
Home/data/seqs/  
Home/scripts/  

or in detail:  

| Home  &nbsp;&nbsp;# ${HOMEFOLDER} in the script  
&nbsp;&nbsp;&nbsp;&nbsp;|-analysis  &nbsp;&nbsp;# OTU tables and representative seqs are eventually moved to here  
&nbsp;&nbsp;&nbsp;&nbsp;|-data     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|-seqs &nbsp;&nbsp;#  Most of the work will occur in this folder  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; *.R1.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; *.R2.fastq.gz  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ....  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Primers.txt  &nbsp;&nbsp;# DAMe primers list  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; PSinfo.txt   &nbsp;&nbsp;# DAMe PCR Sets information  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Tags.txt     &nbsp;&nbsp;# Tags per PCR  
&nbsp;&nbsp;&nbsp;&nbsp;|-scripts   &nbsp;&nbsp;# location of the scripts  