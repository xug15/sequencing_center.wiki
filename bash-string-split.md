
```sh
IN='ab;cd;ef;ge;'

IFS=';' read -ra ADDR <<< "$IN"
for i in "${ADDR[@]}"; do
    # process "$i"
done
```

```sh
array=($(ls|grep err))


echo ${array[@]}

for i in "${array[@]}";
do
        echo $i;
done
```