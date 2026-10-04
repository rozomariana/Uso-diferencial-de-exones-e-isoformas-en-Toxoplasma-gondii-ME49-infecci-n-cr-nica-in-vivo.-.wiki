````
rsync -avzm -e 'ssh -i mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*mapeo_final_toxo/*.bam' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/ \
/mnt/c/Users/Mariana\ Rozo/toxo_dexseq/archivos/
cd /home/marianarozor/toxo_dexseq
mkdir conteos
````

## UBUNTU 
### Actualizar la lista de paquetes de Ubuntu
````
sudo apt update
````
### Instalar R, Python y samtools

````
sudo apt install -y r-base python3 python3-pip samtools
R --version
python3 --version
samtools --version
````
### Entorno virtual de Python 
````
sudo apt install -y python3-venv
python3 -m venv ~/toxo_dexseq/venv
source ~/toxo_dexseq/venv/bin/activate
pip install HTSeq
````

### Ordenamiento de BAM por nombre de lectura

````
library(Rsamtools)
base <- "/home/marianarozor/toxo_dexseq/archivos"
for (trat in c("28DPI","90DPI","120DPI")) {
  dir_bams <- file.path(base,trat,"mapeo_only_toxo","mapeo_final_toxo")
  bams <- list.files(dir_bams,pattern="Aligned.sortedByCoord.out.bam$",full.names=TRUE)
  for (bam in bams) {
    out <- sub("Aligned.sortedByCoord.out.bam$","_namesorted",bam)
    sortBam(bam,out,byQname=TRUE)
  }
}
````

## R studio 
### Definición de rutas y archivos de trabajo

````
python <- "/home/marianarozor/toxo_dexseq/venv/bin/python"
DEXSEQ_SCRIPTS <- system.file("python_scripts", package="DEXSeq")
base <- "/home/marianarozor/toxo_dexseq/archivos"
gtf <- "/home/marianarozor/toxo_dexseq/archivos/toxo_TGA4_sin_rRNA_tRNA.gtf"
flattened <- "/home/marianarozor/toxo_dexseq/toxo_TGA4_sin_rRNA_tRNA.flattened.gff"
conteos <- "/home/marianarozor/toxo_dexseq/conteos"
figuras <- "/home/marianarozor/toxo_dexseq/figuras"
````

### Aplanamiento de la anotación GTF para DEXSeq
````
system2(python, args=c(
  file.path(DEXSEQ_SCRIPTS, "dexseq_prepare_annotation.py"),
  shQuote(gtf),
  shQuote(flattened)
))
````


````
for (trat in c("28DPI","120DPI")) {
  dir_bam <- file.path(base,trat,"mapeo_only_toxo","mapeo_final_toxo")
  bams <- list.files(dir_bam, pattern="_namesorted\\.bam$", full.names=TRUE)

  for (bam in bams) {
    prefix <- sub("_namesorted\\.bam$","",basename(bam))
    salida <- file.path(conteos,paste0(prefix,"_counts.txt"))
    system2(python,args=c(file.path(DEXSEQ_SCRIPTS,"dexseq_count.py"),"-p","yes","-s","no",shQuote(flattened),shQuote(bam),shQuote(salida)))
  }
}
````
## Análisis y graficos R studio

````
cp toxo_TGA4_sin_rRNA_tRNA.flattened.gff "/mnt/c/Users/Mariana Rozo/Downloads/proyecto_toxo/Expresion de exones/"
````

````
cp -r /home/marianarozor/toxo_dexseq/conteos/* "/mnt/c/Users/Mariana Rozo/Downloads/proyecto_toxo/Expresion de exones/"
````
