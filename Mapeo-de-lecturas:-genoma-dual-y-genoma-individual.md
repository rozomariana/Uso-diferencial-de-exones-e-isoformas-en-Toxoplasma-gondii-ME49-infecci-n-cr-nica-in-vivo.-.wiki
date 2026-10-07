## Indexación Genoma Dual
````
nano index_genoma.sh
````
````
#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=50G
#SBATCH -t 5-12:00:00
#SBATCH -o salida_index_final.out
#SBATCH -e error_index_final.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
dir_ini=$(pwd)
dir_index="${dir_ini}/STAR_index_dual_clean"
mkdir -p "$dir_index"
STAR \
    --runThreadN 8 \
    --runMode genomeGenerate \
    --genomeDir "$dir_index" \
    --genomeFastaFiles "${dir_ini}/dual_genome.fa" \
    --sjdbGTFfile "${dir_ini}/dual_annotation_clean.gtf" \
    --sjdbOverhang 125
````
## Indexación Genoma Toxoplasma gondii (MGA)

## MAPEO STAR 
````
#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=45G
#SBATCH -t 8-00:00:00
#SBATCH -o salida_mapeo_star.out
#SBATCH -e error_mapeo_star.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
dir_ini="/home/mariana.rozor/data/toxo/proyecto/archivos"
dir_genoma_index="/home/mariana.rozor/data/toxo/genomas/STAR_index_dual_clean"
tratamientos=("28DPI" "120DPI" "90DPI")

for trat in "${tratamientos[@]}"; do
    outdir="${dir_ini}/${trat}/mapeos"
    mkdir -p "$outdir"

    for dir_muestra in "${dir_ini}/${trat}"/muestra*/; do
        muestra_nombre=$(basename "$dir_muestra")

        r1=$(ls "${dir_muestra}fastqconcatenado"/*_R1_paired.fastq.gz 2>/dev/null | head -n1)
        r2=$(ls "${dir_muestra}fastqconcatenado"/*_R2_paired.fastq.gz 2>/dev/null | head -n1)
        prefix=$(basename "$r1" "_R1_paired.fastq.gz")

        if [ -n "$r1" ] && [ -n "$r2" ]; then
            STAR \
                --runThreadN 8 \
                --genomeDir "$dir_genoma_index" \
                --readFilesIn "$r1" "$r2" \
                --readFilesCommand zcat \
                --outFileNamePrefix "${outdir}/${prefix}_" \
                --outSAMtype BAM SortedByCoordinate \
                --twopassMode Basic \
                --outFilterScoreMinOverLread 0.3 \
                --outFilterMatchNminOverLread 0.3 \
                --outFilterMultimapNmax 1
        fi
    done
done
````

## Extracción de reads mapeados solo al genoma de Toxoplasma gondii

####FALTA PASAR ESTO AL GITHUB
OBTENER SOLO LO DE TOXO FATQ
VAN A QUEDA R EN:
/home/mariana.rozor/data/toxo/proyecto/archivos/28DPI/mapeo_only_toxo/toxo_fastq/
/home/mariana.rozor/data/toxo/proyecto/archivos/90DPI/mapeo_only_toxo/toxo_fastq/
/home/mariana.rozor/data/toxo/proyecto/archivos/120DPI/mapeo_only_toxo/toxo_fastq/


````
nano index_toxo.sh
````
````
#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH --mem=50G
#SBATCH -t 5-12:00:00
#SBATCH -o salida_index_toxo.out
#SBATCH -e error_index_toxo.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b
dir_genomas="/home/mariana.rozor/data/toxo/genomas"
dir_index="${dir_genomas}/STAR_index_toxo_clean"
mkdir -p "$dir_index"
STAR \
    --runThreadN 8 \
    --runMode genomeGenerate \
    --genomeDir "$dir_index" \
    --genomeFastaFiles "${dir_genomas}/toxo_limpio.fa" \
    --sjdbGTFfile "${dir_genomas}/toxo_limpio.gtf" \
    --sjdbOverhang 125 \
    --genomeSAindexNbases 11
````



### MAPEO 2. solo contra genoma de Toxoplasma gondii

````
nano mapeo2toxo.sh
````

`````
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5-12:00:00
#SBATCH --mem=45G
#SBATCH -o salida_mapeo_final_toxo.out
#SBATCH -e error_mapeo_final_toxo.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module load star/2.7.10b

dir_raiz="/home/mariana.rozor/data/toxo/proyecto/archivos"
dir_index_toxo="/home/mariana.rozor/data/toxo/genomas/STAR_index_toxo_clean"

for trat in 28DPI 90DPI 120DPI; do

    dir_fastq="${dir_raiz}/${trat}/mapeo_only_toxo/toxo_fastq"
    dir_out="${dir_raiz}/${trat}/mapeo_only_toxo/mapeo_final_toxo"

    [ ! -d "$dir_fastq" ] && continue
    mkdir -p "$dir_out"

    for r1 in "${dir_fastq}"/*_toxo_r1.fastq.gz; do
        [ ! -f "$r1" ] && continue

        prefix=$(basename "$r1" "_toxo_r1.fastq.gz")
        r2="${dir_fastq}/${prefix}_toxo_r2.fastq.gz"

        [ ! -f "$r2" ] && continue

        STAR \
            --runThreadN 8 \
            --genomeDir "$dir_index_toxo" \
            --readFilesIn "$r1" "$r2" \
            --readFilesCommand zcat \
            --outFileNamePrefix "${dir_out}/${prefix}_" \
            --outSAMtype BAM SortedByCoordinate \
            --quantMode TranscriptomeSAM \
            --twopassMode Basic \
            --outFilterScoreMinOverLread 0.3 \
            --outFilterMatchNminOverLread 0.3 \
            --outFilterMultimapNmax 1
    done
done

``````


**DE LO ANTERIOR LOS BAM SE USARON PARA ANALISIS DIFERENCIAL DE EXONES Y NUEVAMNETE LOS Aligned.sortedByCoord.out.bam POR MUESTRA SE USARON PARA CREAR UNA NUEVA ANOTACION GTF QUE INCLUYA GTF CON VARIAS ISOFROMAS POR GENES ARCHIVO IMPORTANTE PARA ANALIS DIFERNCIAL DE ISOFORMAS.**


### Strigie

````
awk 'BEGIN{FS=OFS="\t"}
/^#/ {print; next}
($3=="transcript" || $3=="exon") && $9 ~ /gene_id "[^"]+"/ && $9 ~ /transcript_id "[^"]+"/ {
    print
}' toxo_limpio.gtf > toxo_limpio_stringtie.gtf
````

````
nano stringtie.sh
````
````
#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -c 8
#SBATCH --mem=40G
#SBATCH -t 2-00:00:00
#SBATCH -o salida_stringtie.out
#SBATCH -e error_stringtie.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module purge
module load miniconda3/4.8.3
source activate stringtie_env

genomas="/home/mariana.rozor/data/toxo/genomas"
archivos="/home/mariana.rozor/data/toxo/proyecto/archivos"

gtf="${genomas}/toxo_limpio_stringtie.gtf"
out="${archivos}/stringtie_isoformas"

mkdir -p "${out}/gtf_individuales"

# StringTie por muestra
for trat in 28DPI 90DPI 120DPI; do

    in="${archivos}/${trat}/mapeo_only_toxo/mapeo_final_toxo"

    for bam in "${in}"/*Aligned.sortedByCoord.out.bam; do

        muestra=$(basename "$bam" "_Aligned.sortedByCoord.out.bam")

        stringtie "$bam" \
            -G "$gtf" \
            -p 8 \
            -o "${out}/gtf_individuales/${muestra}.gtf"

    done
done

# Lista de GTF
ls "${out}/gtf_individuales/"*.gtf > "${out}/mergelist.txt"

# Unir todos los transcritos
stringtie --merge \
    -G "$gtf" \
    -p 8 \
    -o "${out}/toxo_merge_final.gtf" \
    "${out}/mergelist.txt"
````

### Nuevo archivo sin rRNA y tRNA

````
awk 'NR==FNR{e[$1]=1;next} {g="";r=""; if(match($9,/gene_id "([^"]+)"/,a)) g=a[1]; if(match($9,/ref_gene_id "([^"]+)"/,b)) r=b[1]; if(!(g in e) && !(r in e)) print}' genes_rRNA_tRNA.txt toxo_merge_final.gtf > toxo_merged_sin_rRNA_tRNA.gtf
````

### Mapeo 3 para obtener archivos adecuados para el análisis de isoformas (use toxo_merge_final.gtf)
````
nano mapeo3.sh
````

#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 8
#SBATCH -t 5-12:00:00
#SBATCH --mem=45G
#SBATCH -o salida_mapeo3_isoformas.out
#SBATCH -e error_mapeo3_isoformas.err
#SBATCH --mail-user=mariana.rozor@urosario.edu.co
#SBATCH --mail-type=ALL

module purge
module load star/2.7.10b
dir="/home/mariana.rozor/data/toxo/proyecto/archivos"
dir_index="/home/mariana.rozor/data/toxo/genomas/STAR_index_toxo_isoformas"

for trat in 28DPI 90DPI 120DPI; do

    dir_fastq="${dir}/${trat}/mapeo_only_toxo/toxo_fastq"
    dir_out="${dir}/${trat}/mapeo3final_isoformas"

    mkdir -p "$dir_out"

    for r1 in "${dir_fastq}"/*_toxo_r1.fastq.gz; do

        [ -f "$r1" ] || continue

        prefix=$(basename "$r1" "_toxo_r1.fastq.gz")
        r2="${dir_fastq}/${prefix}_toxo_r2.fastq.gz"

        [ -f "$r2" ] || continue

        STAR \
            --runThreadN 8 \
            --genomeDir "$dir_index" \
            --readFilesIn "$r1" "$r2" \
            --readFilesCommand zcat \
            --outFileNamePrefix "${dir_out}/${prefix}_" \
            --outSAMtype BAM SortedByCoordinate \
            --quantMode TranscriptomeSAM \
            --twopassMode Basic \
            --outFilterScoreMinOverLread 0.3 \
            --outFilterMatchNminOverLread 0.3 \
            --outFilterMultimapNmax 1

    done
done


````
### CONTEOS RSEM PARA ISOFROMAS
``````


``````

## CONTEOS RSEM DEBO CAMBIARKO COMO HALLA QUEDADO:

``````
mkdir -p ~/perl_rsem
cp /usr/share/perl5/vendor_perl/Env.pm ~/perl_rsem/
srun --pty bash --noprofile --norc
module purge
module load rsem/1.3.3
export PERL5LIB="$HOME/perl_rsem"
perl -MEnv -e 'print $INC{"Env.pm"},"\n"'
rsem-prepare-reference --help
dir_bam <- file.path(base,"120DPI","mapeo_only_toxo","mapeo_final_toxo")
bams <- list.files(dir_bam, pattern="_namesorted\\.bam$", full.names=TRUE)
for (bam in bams) {
  prefix <- sub("_namesorted\\.bam$","",basename(bam))
  salida <- file.path(conteos,paste0(prefix,"_counts.txt"))
  system2(python,args=c(file.path(DEXSEQ_SCRIPTS,"dexseq_count.py"),"-p","yes","-s","no",shQuote(flattened),shQuote(bam),shQuote(salida)))
}
``````