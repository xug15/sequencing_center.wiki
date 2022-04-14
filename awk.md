```sh
awk   '{if($7=="protein_coding") {print $0}}' ribocode.txt  | cut -f 7

awk '{print $1"\t"$3}' file   #打印第一和第三列

awk '{print $0}' file    #打印所有列
awk '{print $1}' file  #打印第一列
awk '{print $1, $3}' file   #打印第一和第三列
cat file | awk '{print $3, $1}'   #打印第三列和第一列，注意先后顺序。
cat file | awk '{print $3, $NF}' #打印第三列和最后一列
awk -F ":" '{print $1, $3}'  #以“:”为分隔符分割列，然后打印第一列和第三列


awk -F: '{if($1=="root") {print $0}}' /etc/passwd 

awk -F "\t" -v OFS='.' '{print $2,$3,$4,$5}' b1.meta.tsv

```