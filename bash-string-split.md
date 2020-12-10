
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
```

```sh
name=$(echo $i|rev | cut -f 1 -d '/' | rev| cut -f 1 -d '.');
        echo $name;
```
