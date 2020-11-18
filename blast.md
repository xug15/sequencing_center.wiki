# blast
## 1. make database.
```sh
# make nucletide.
makeblastdb -in file_name -input_type fasta -title databasename -dbtype nucl -out output

# make peptied.  
makeblastdb -in file_name -input_type fasta -title databasename -dbtype prot -out output -num_threads 3  

```

## 2. blastn.

```sh
blastn -query input_file -db database -word_size -outfmt -num_alignments 300


```