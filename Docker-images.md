# Docker images
## Content
* [Docker images](#Docker-images)
* [How to upload an image into a docker account.](#How-to-upload-an-image-into-a-docker-account)
* [How to save docker images](#How-to-save-docker-images)
* [How to start a container](#How-to-start-a-container)
* [How to stop and remove a container](#How-to-stop-and-remove-a-container)

------

## Docker images

|Docker image name|software|Acount|note|
| - | - | - | - |
| swr.cn-north-4.myhuaweicloud.com/gangxu/xtail:1.0  |  Xtail |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/ribocode_ribominer:1.0  | RiboCode RiboMiner  |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/bowtie12:1.1  |  Bowtie1 Bowtie2 |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/samtools2bcftools:1.0   |  Samtools bcftools  |   |   | 
| wr.cn-north-4.myhuaweicloud.com/gangxu/bedtools:1.0   | bedtools  |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/fastx_toolkit:1.0   |  fastx_toolkit |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/cutadapter:1.0   | cutadapter  |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/fastqc:1.0  | fastqc  |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/htseq:1.0  | htseq  |   |   | 

## How to upload an image into a docker account

```sh
# 1. Docker login
docker login
Username (gangxu):yanglab
Password :**********
# 2. tag images
docker tag swr.cn-north-4.myhuaweicloud.com/gangxu/htseq:1.0 yanglab/htseq:1.0
# 3. push images into Docker cloud.
docker push yanglab/htseq:1.0
```

## How to save docker images
```sh
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/ribocode_ribominer:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/ribocode_ribominer.tar.gz
docker load -i ribocode_ribominer.tar.gz
```

## How to start a container
```sh
docker run --name=bioinfo -dt  -h bioinfo_docker --restart unless-stopped -v ~/Desktop/bioinfo_tsinghua_share:/home/test/share bioinfo_tsinghua
# Enter the container
docker exec -it bioinfo bash
# exit container
exit
```

## How to stop and remove a container
```sh
docker stop bioinfo
docker rm bioinfo
```


