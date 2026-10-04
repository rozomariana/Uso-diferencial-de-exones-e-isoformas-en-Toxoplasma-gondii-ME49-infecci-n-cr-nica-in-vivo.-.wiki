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

Dirección inicial: /home/bio.pt/data/marianarozor

### Configuración de la estructura de directorios

```bash
mkdir proyecto
cd proyecto

mkdir originalgenoma
mkdir archivos

cd archivos
mkdir 120DPI
mkdir 28DPI
mkdir 90DPI

cd 120DPI
mkdir muestra1
mkdir muestra2
cd ..

cd 28DPI
mkdir muestra1
mkdir muestra3
cd ..

cd 90DPI
mkdir muestra1
mkdir muestra2
cd ../..

mkdir original_fastq
cd original_fastq
````
````
nano descargaseqfastq.sh
`````

````
#!/bin/bash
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

descargar() {
    url=$1
    out=$2
    wget -c -O "$dir_orig/$out" "$url" || echo "FALLO DESCARGA: $url" >> "$dir_orig/fallos.txt"
}

# 28 DPI muestra 1
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_1.fastq.gz 28DPI_1_SRR9667917_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667917/SRR9667917_2.fastq.gz 28DPI_1_SRR9667917_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_1.fastq.gz 28DPI_1_SRR9667918_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667918/SRR9667918_2.fastq.gz 28DPI_1_SRR9667918_2.fastq.gz

# 28 DPI muestra 3
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_1.fastq.gz 28DPI_3_SRR9667919_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/009/SRR9667919/SRR9667919_2.fastq.gz 28DPI_3_SRR9667919_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_1.fastq.gz 28DPI_3_SRR9667920_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/000/SRR9667920/SRR9667920_2.fastq.gz 28DPI_3_SRR9667920_2.fastq.gz

# 90 DPI muestra 1
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/001/SRR9667921/SRR9667921_1.fastq.gz 90DPI_1_SRR9667921_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/001/SRR9667921/SRR9667921_2.fastq.gz 90DPI_1_SRR9667921_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/002/SRR9667922/SRR9667922_1.fastq.gz 90DPI_1_SRR9667922_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/002/SRR9667922/SRR9667922_2.fastq.gz 90DPI_1_SRR9667922_2.fastq.gz

# 90 DPI muestra 2
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/003/SRR9667923/SRR9667923_1.fastq.gz 90DPI_2_SRR9667923_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/003/SRR9667923/SRR9667923_2.fastq.gz 90DPI_2_SRR9667923_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/004/SRR9667924/SRR9667924_1.fastq.gz 90DPI_2_SRR9667924_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/004/SRR9667924/SRR9667924_2.fastq.gz 90DPI_2_SRR9667924_2.fastq.gz

# 120 DPI muestra 2
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_1.fastq.gz 120DPI_2_SRR9667925_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/005/SRR9667925/SRR9667925_2.fastq.gz 120DPI_2_SRR9667925_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_1.fastq.gz 120DPI_2_SRR9667926_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/006/SRR9667926/SRR9667926_2.fastq.gz 120DPI_2_SRR9667926_2.fastq.gz

# 120 DPI muestra 3
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_1.fastq.gz 120DPI_3_SRR9667927_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/007/SRR9667927/SRR9667927_2.fastq.gz 120DPI_3_SRR9667927_2.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667928/SRR9667928_1.fastq.gz 120DPI_3_SRR9667928_1.fastq.gz
descargar https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR966/008/SRR9667928/SRR9667928_2.fastq.gz 120DPI_3_SRR9667928_2.fastq.gz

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

```nohup bash descargasfastq.sh &```

### **Descomprimir todo.**

````gunzip */*/*.fastq.gz````