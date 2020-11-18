# blast
## 1. make database.
```sh
# make nucletide.
makeblastdb -in file_name -input_type fasta -title databasename -dbtype nucl -out output

# make peptied.  
makeblastdb -in file_name -input_type fasta -title databasename -dbtype prot -out output  

```