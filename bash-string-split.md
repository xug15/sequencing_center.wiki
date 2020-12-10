# split string by character.
```sh
IN='ab;cd;ef;ge;'

IFS=';' read -ra ADDR <<< "$IN"
for i in "${ADDR[@]}"; do
    # process "$i"
echo $i;
done

echo ${ADDR[0]}

```
# ls to array.

```sh
array=($(ls|grep err))
echo ${array[@]}
```
# reverse cut rev.
```sh
name=$(echo $i|rev | cut -f 1 -d '/' | rev| cut -f 1 -d '.');
        echo $name;
```
# replace
```sh
#!/bin/bash
firstString="I love Suzi and Marry"
secondString="Sara"
echo "${firstString/Suzi/$secondString}"  
name="${i/Aligned.sortedByCoord/:}";
echo $name  
# prints 'I love Sara and Marry'
```

