## Descarga Genomas y Anotaciones.

````nano descargas.sh````


````#!/bin/bash
#SBATCH -p normal
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -t 2:00:00
#SBATCH -o salida_descarga_genoma.out
#SBATCH -e error_descarga_genoma.err

dir_orig=/home/mariana.rozor/data/toxo/genomas
dir_archiv=/home/mariana.rozor/data/toxo/originales_genomas

wget -c -O "$dir_orig/toxo_TGA4_genome.fa.gz" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000006565.2_TGA4_genomic.fna.gz"

wget -c -O "$dir_orig/toxo_TGA4.gtf.gz" "https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/000/006/565/GCF_000006565.2_TGA4/GCF_000006565.2_TGA4_genomic.gtf.gz"

wget -c -O "$dir_orig/mouse_GRCm39.fa.gz" "https://ftp.ensembl.org/pub/release-115/fasta/mus_musculus/dna/Mus_musculus.GRCm39.dna.primary_assembly.fa.gz"

wget -c -O "$dir_orig/mouse_GRCm39_v115.gtf.gz" "https://ftp.ensembl.org/pub/release-115/gtf/mus_musculus/Mus_musculus.GRCm39.115.gtf.gz"

cp "$dir_orig/toxo_TGA4_genome.fa.gz" "$dir_archiv/"
cp "$dir_orig/toxo_TGA4.gtf.gz" "$dir_archiv/"
cp "$dir_orig/mouse_GRCm39.fa.gz" "$dir_archiv/"
cp "$dir_orig/mouse_GRCm39_v115.gtf.gz" "$dir_archiv/"
````


````
nohup bash descargas.sh &
tail -f nohup.out
gunzip *.gz
````
---

### Los gemomas fueron descargados en el año 2026:

1. **Toxoplasma TGA4** descargados de [ToxoDB.org](https://toxodb.org/toxo/app/record/dataset/DS_51d58c3848) bajo la versión publicada 2013-08-02 y actualizada 2024-05-07: [GCF_000006565.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000006565.2/)

2. **Mus_musculus.GRCm39.113** ultima version 2025-07-07 [Mus_musculus](https://ftp.ensembl.org/pub/release-115/fasta/mus_musculus/dna/Mus_musculus.GRCm39.dna.primary_assembly.fa.gz) y [gtf](https://ftp.ensembl.org/pub/release-115/gtf/mus_musculus/)

---

## Descarga de fastq por cada condición 28 DPI, 90 DPI y 120 DPI.

````#!/bin/bash
#SBATCH -p dev
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -t 1-00:00:00
#SBATCH -o salida_descargas.out
#SBATCH -e error_descargas.err

dir_orig=/home/mariana.rozor/data/toxo/proyecto/original_fastq
dir_120=/home/mariana.rozor/data/toxo/proyecto/archivos/120DPI
dir_28=/home/mariana.rozor/data/toxo/proyecto/archivos/28DPI
dir_90=/home/mariana.rozor/data/toxo/proyecto/archivos/90DPI

for f in "$dir_orig"/120DPI_*.fastq.gz; do
    [ -f "$f" ] && gzip -t "$f" 2>/dev/null && cp "$f" "$dir_120/"
done

for f in "$dir_orig"/28DPI_*.fastq.gz; do
    [ -f "$f" ] && gzip -t "$f" 2>/dev/null && cp "$f" "$dir_28/"
done

for f in "$dir_orig"/90DPI_*.fastq.gz; do
    [ -f "$f" ] && gzip -t "$f" 2>/dev/null && cp "$f" "$dir_90/"
done

````
### **Descomprimir todo.**

````gunzip */*/*.fastq.gz````