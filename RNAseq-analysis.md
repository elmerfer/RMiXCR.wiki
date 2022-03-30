we will assume that you already download the subject1.R1.fastq and subject1.R2.fastq files. and they are stored at "/home/RNAseq/"
We are also assuming here that you are running RNAseq from a human sample

```
library(RMiXCR)
subject.file <- "home/RNAseq/subject1.R1.fastq" #Only read pair 1 is requiered
out <- RunMiXCRseq(sbj = subject.file)
print(out)

```