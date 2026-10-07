````
rsync -av -e 'ssh -i /home/marianarozor/mariana.rozor.pem -p 53841' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/genomas/rsem/ref.transcripts.fa \
"/mnt/c/Users/Mariana Rozo/Downloads/proyecto_toxo/Expresion_isoformas/"
````

````
rsync -av -e 'ssh -i /home/marianarozor/mariana.rozor.pem -p 53841' \
--include='*/' \
--include='*.isoforms.results' \
--exclude='*' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/ \
"/mnt/c/Users/Mariana Rozo/Downloads/proyecto_toxo/Expresion_isoformas/"
````

````
rsync -av -e 'ssh -i /home/marianarozor/mariana.rozor.pem -p 53841' \
mariana.rozor@loginpub-hpc.urosario.edu.co:/home/mariana.rozor/data/toxo/proyecto/archivos/stringtie_isoformas/toxo_merge_final.gtf \
"/mnt/c/Users/Mariana Rozo/Downloads/proyecto_toxo/Expresion_isoformas/"
````
