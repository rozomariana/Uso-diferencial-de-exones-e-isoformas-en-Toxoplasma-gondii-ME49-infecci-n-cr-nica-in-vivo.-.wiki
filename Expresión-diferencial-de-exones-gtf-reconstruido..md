`````
rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*Aligned.sortedByCoord.out.bam' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/120DPI/mapeo3final_isoformas/ \
/home/marianarozor/toxo_dexseq2/

````

````
rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*Aligned.sortedByCoord.out.bam' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/28DPI/mapeo3final_isoformas/ \
/home/marianarozor/toxo_dexseq2/
````

rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*sin_rRNA_tRNA.gtf' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/stringtie_isoformas/ \
/home/marianarozor/toxo_dexseq2/




````
cd /home/marianarozor/toxo_dexseq2
mkdir conteos
````

````
library(Rsamtools)
base <- "/home/marianarozor/toxo_dexseq2"
bams <- list.files(base,pattern="(28DPI|120DPI).*Aligned.sortedByCoord.out.bam$",full.names=TRUE)
for(bam in bams){
  out <- sub("Aligned.sortedByCoord.out.bam$","namesorted",bam)
  sortBam(bam,out,byQname=TRUE)
}
python <- "/home/marianarozor/toxo_dexseq/venv/bin/python"
DEXSEQ_SCRIPTS <- system.file("python_scripts",package="DEXSeq")
gtf <- "/home/marianarozor/toxo_dexseq2/toxo_merged_sin_rRNA_tRNA.gtf"
flattened <- "/home/marianarozor/toxo_dexseq2/toxo_merged_sin_rRNA_tRNA.flattened.gff"
conteos <- "/home/marianarozor/toxo_dexseq2/conteos"
dir.create(conteos,showWarnings=FALSE,recursive=TRUE)
dir.create(figuras,showWarnings=FALSE,recursive=TRUE)
system2(python, args=c(
  file.path(DEXSEQ_SCRIPTS, "dexseq_prepare_annotation.py"),
  shQuote(gtf),
  shQuote(flattened)
))

for(bam in bams){
  prefix <- sub("_namesorted\\.bam$","",basename(bam))
  salida <- file.path(conteos,paste0(prefix,"_counts.txt"))
  system2(python,args=c(file.path(DEXSEQ_SCRIPTS,"dexseq_count.py"),
                        "-p","yes","-s","no",
                        shQuote(flattened),shQuote(bam),shQuote(salida)))
}