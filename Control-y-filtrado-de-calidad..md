## Control de calidad con Fastqc:

````
salloc -N 1 -n 4 -p dev

module load fastqc

cd /home/mariana.rozor/data/toxo/proyecto/archivos

for muestra in */*; do
    [ -d "$muestra" ] || continue
    cd "$muestra"
    fastqc -t 4 *.fastq
    mkdir -p fastqcbefore
    mv *.html *.zip fastqcbefore/
    cd /home/mariana.rozor/data/toxo/proyecto/archivos
done
````

### Descargas para revisión.

````
rsync -rvm -e 'ssh -i mariana.rozor -p 53841' \
--include='*/' \
--include='*fastqcbefore/***' \
--include='*.html' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/bio.pt/data/marianarozor/proyecto/archivos/ \
/mnt/c/Users/Mariana\ Rozo/Downloads/
````

## Filtrado con Trimomatic

```` nano trimomatic.sh ````

`````
#!/bin/bash
#SBATCH -p dev
#SBATCH -n 8
#SBATCH -t 01-00:00:00
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL
#SBATCH -o salida_trimmomatic.out
#SBATCH -e error_trimmomatic.err

module load trimmomatic/0.38
module load java11

base_dir="/home/mariana.rozor/data/toxo/proyecto/archivos"
trim_jar="/opt/ohpc/pub/apps/trimmomatic/0.38/bin/trimmomatic-0.38.jar"
adapters="/opt/ohpc/pub/apps/trimmomatic/0.38/bin/adapters/NexteraPE-PE.fa"

find "$base_dir" -type f -name "*_1.fastq" | while read -r r1
do
    base=$(basename "$r1" "_1.fastq")
    dir=$(dirname "$r1")
    outdir="${dir}/trimming_final"
    r2="${dir}/${base}_2.fastq"

    if [ -f "$r2" ]; then
        mkdir -p "$outdir"

        java -jar "$trim_jar" PE \
        -threads 8 \
        -phred33 \
        "$r1" "$r2" \
        "${outdir}/${base}_R1_paired.fastq.gz" \
        "${outdir}/${base}_R1_unpaired.fastq.gz" \
        "${outdir}/${base}_R2_paired.fastq.gz" \
        "${outdir}/${base}_R2_unpaired.fastq.gz" \
        ILLUMINACLIP:${adapters}:2:30:10 \
        LEADING:3 \
        TRAILING:3 \
        SLIDINGWINDOW:4:20 \
        MINLEN:50
    fi
done
````
## Concatenado de réplicas técnicas.

````
#!/bin/bash
#SBATCH -p dev
#SBATCH -n 8
#SBATCH -t 01-00:00:00
#SBATCH -o salida_trimmomatic.out
#SBATCH -e error_trimmomatic.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

base_dir="/home/mariana.rozor/data/toxo/proyecto/archivos"
for tdir in "$base_dir"/*/trimming_final
do
    outdir="$(dirname "$tdir")/fastqconcatenado"
    mkdir -p "$outdir"
    prefix=$(basename "$(ls "$tdir"/*_R1_paired.fastq.gz | head -n1)" | sed 's/_SRR.*//')
    cat "$tdir"/*_R1_paired.fastq.gz > "$outdir/${prefix}_R1_paired.fastq"
    cat "$tdir"/*_R2_paired.fastq.gz > "$outdir/${prefix}_R2_paired.fastq"
done

````

### Visualización y corrección de encabezados de genomas y anotaciones

````
grep "^>" mouse_GRCm39.fa | head
grep "^>" toxo_TGA4_genome.fa | head
head mouse_GRCm39_v115.gtf
head toxo_TGA4.gtf

sed '/^>/ s/ .*//' toxo_TGA4_genome.fa > toxo_limpio.fa
sed '/^>/ s/ .*//' mouse_GRCm39.fa > mouse_limpio.fa
grep -v "^#" toxo_TGA4.gtf > toxo_limpio.gtf
grep -v "^#" mouse_GRCm39_v115.gtf > mouse_limpio.gtf
````

### Concatenación de genomas
````
cat toxo_limpio.fa mouse_limpio.fa > dual_genome.fa
````

### Concatenación de anotaciones
````
cat mouse_final.gtf toxo_final.gtf > dual_annotation_clean.gtf
````

```` sbatch concatenar.sh ````



``````
### GTF sin rRNA y tRNA (Importante para su uso en DEXseq)

````
grep -v -E 'gbkey "rRNA"|gbkey "tRNA"|product "ribosomal RNA"|product "transfer RNA"' toxo_TGA4.gtf | grep -v "^#" > toxo_TGA4_sin_rRNA_tRNA.gtf
````

````
rsync -av -e 'ssh -i /home/marianarozor/mariana.rozor.pem -p 53841' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/genomas/toxo_TGA4_sin_rRNA_tRNA.gtf \
/home/marianarozor/toxo_dexseq/archivos/
````

