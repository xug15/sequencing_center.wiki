# Docker images

|Docker image name|software|Acount|note|
| - | - | - | - |
| swr.cn-north-4.myhuaweicloud.com/gangxu/bowtie12:1.1  |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/samtools2bcftools:1.0   |   |   |   | 
| wr.cn-north-4.myhuaweicloud.com/gangxu/bedtools:1.0   |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/fastx_toolkit:1.0   |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/cutadapter:1.0   |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/fastqc:1.0  |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/ribocode_ribominer:1.0  |   |   |   | 
| swr.cn-north-4.myhuaweicloud.com/gangxu/htseq:1.0  |   |   |   | 
|   |   |   |   | 



```sh
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/bowtie12:1.1 | gzip > /home/xugang/singularity_image/huawei_file/images/bowtie12.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/samtools2bcftools:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/samtools2bcftools.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/bedtools:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/bedtools.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/fastx_toolkit:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/fastx_toolkit.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/cutadapter:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/cutadapter.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/fastqc:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/fastqc.tar.gz
docker save swr.cn-north-4.myhuaweicloud.com/gangxu/base:1.0 | gzip > /home/xugang/singularity_image/huawei_file/images/base.tar.gz
docker push swr.cn-north-4.myhuaweicloud.com/gangxu/ribocode_ribominer:1.0
docker push swr.cn-north-4.myhuaweicloud.com/gangxu/htseq:1.0
docker tag swr.cn-north-4.myhuaweicloud.com/gangxu/htseq:1.0 gangxu/htseq:1.0
```


