`````
rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*.bam' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/120DPI/mapeo3final_isoformas/ \
/home/marianarozor/toxo_dexseq2/

````

````
rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*.bam' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/28DPI/mapeo3final_isoformas/ \
/home/marianarozor/toxo_dexseq2/
````

````
cd /home/marianarozor/toxo_dexseq2
mkdir -p conteos
````

````
library(Rsamtools)
base <- "/home/marianarozor/toxo_dexseq2/"
for (trat in c("28DPI","120DPI")) {
  dir_bams <- file.path(base,trat,"mapeo_only_toxo","mapeo_final_toxo")
  bams <- list.files(dir_bams,pattern="Aligned.sortedByCoord.out.bam$",full.names=TRUE)
  for (bam in bams) {
    out <- sub("Aligned.sortedByCoord.out.bam$","_namesorted",bam)
    sortBam(bam,out,byQname=TRUE)
  }
}

