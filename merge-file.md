```sh
array=($(ls|grep err))


#echo ${array[@]}

head='gene'

for i in "${array[@]}";
do
	#echo $i;
	head+=":${i}";
done

echo -e $head > merge.txt
# file with name add .count
# extract the first and second elements.
begin1=${array[0]};
begin2=${array[1]};
# array remove the first and second element.
array2=("${array[@]:2}");
# join the frist and second file.
join -t ':' ${begin1} ${begin2} > merge.tmp
# use the loop to join each file into the merge file.
for i in ${array2[@]};
do
#echo ${i};
join -t ':' merge.tmp ${i} >>merge.tmp2;
mv merge.tmp2 merge.tmp
done
# merge header and
cat merge.txt merge.tmp > merge2.tmp;
# delete the merge.tmp file.
rm merge.tmp merge.txt
# rename the file.
mv merge2.tmp merge.tsv
# replace plates with blanks.
sed -i 's/:/\t/g' merge.tsv
```

```sh
#!/bin/bash
# sample name.
name=(riboseq_L4h riboseq_Dark RNAseq_L4h)
# file name
file_name=(riboseq_L4h.txt riboseq_Dark.txt RNAseq_L4h.txt)
# set the gene column
head='gene'
# paste each column name.
for i in ${name[@]};
do
 head+=" ${i}";
done
# export the header into the merge.counter.
echo -e $head >merge.counter;

# file with name add .count
# extract the first and second elements.
begin1=${file_name[0]};
begin2=${file_name[1]};
# array remove the first and second element.
file_name2=("${file_name[@]:2}");
# join the frist and second file.
join ${begin1} ${begin2} >merge.tmp
commander='join';
# use the loop to join each file into the merge file.
for i in ${file_name2[@]};
do 
echo ${i};
join merge.tmp ${i} >>merge.tmp2;
mv merge.tmp2 merge.tmp
done
# merge header and 
cat merge.counter merge.tmp > merge2.tmp;
# delete the merge.tmp file.
rm merge.tmp
# rename the file.
mv merge2.tmp merge.counter
# replace plates with blanks.
sed -i 's/ \+/\t/g' merge.counter
# remove the lines with ___
grep -v '^__' merge.counter > merge.counter2
# rename the file.
mv merge.counter2 merge.counter 
```


```sh
# sample name.
name=(riboseq_L4h riboseq_Dark RNAseq_L4h RNAseq_Dark riboseq_L4h_2 riboseq_Dark_2 RNAseq_L4h_2 RNAseq_Dark_2)
# set the gene column
head='gene'
# paste each column name.
for i in ${name[@]};
do
 head+=" ${i}";
done
# export the header into the merge.counter.
echo -e $head >merge.counter;
# file with name add .count
# extract the first and second elements.
begin1=${name[0]};
begin2=${name[1]};
# array remove the first and second element.
name2=("${name[@]:2}");
# join the frist and second file.
join ${begin1}.count ${begin2}.count >merge.tmp
commander='join';
# use the loop to join each file into the merge file.
for i in ${name2[@]};
do 
echo ${i}.count;
join merge.tmp ${i}.count >>merge.tmp2;
mv merge.tmp2 merge.tmp
done
# merge header and 
cat merge.counter merge.tmp > merge2.tmp;
# delete the merge.tmp file.
rm merge.tmp
# rename the file.
mv merge2.tmp merge.counter
# replace plates with blanks.
sed -i 's/ \+/\t/g' merge.counter
# remove the lines with ___
grep -v '^__' merge.counter > merge.counter2
# rename the file.
mv merge.counter2 light.counter 
```