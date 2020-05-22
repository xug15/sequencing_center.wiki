# CPU Memery
cat  /proc/cpuinfo
model name就是cpu的名称，型号，主频
cpu Mhz       是实际主频
physical id    单个cpu的标号。
cpu cores      逻辑核所处cpu的物理核
siblings         单cpu的逻辑核数

```sh
#查看单个cpu的物理核数
cat /proc/cpuinfo| grep "cpu cores"| uniq

#查看总逻辑核数
cat /proc/cpuinfo| grep "processor"| wc -l

cat /proc/cpuinfo|grep 'model name'


```
执行top命令，然后按1
可以查看所有逻辑核的负载。

# Memery
```sh
free -g

```

