# install tensorflow from windows.

# use Docker
```sh

docker pull tensorflow/tensorflow:latest-jupyte
docker run -it --name tensorflow --rm -v d:/xugang:/tf/notebooks -p 8888:8888 tensorflow/tensorflow:latest-jupyte
# if need save
docker commit tensorflow tensorflow/tensorflow:save
 
```

[Install anaconda](https://mirrors.tuna.tsinghua.edu.cn/anaconda/archive/)

* Search Anaconda Prompt 

```sh
# set the mirror
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/　
conda config --set show_channel_urls yes
# create specific python version and envirnment.
conda create -n tensorflow python=3.5
# go into the envirnment.
activate tensorflow
#install tensorflow cpu version
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple tensorflow
# update pip
python -m pip install --upgrade pip
# install jupyter notebook
pip install jupyter notebook
#start jupyter notebook
jupyter notebook
#end it
ctrl+C or ctrl+D
# Finish 
conda deactivate
```

# Start tensorflow

* Search Anaconda Prompt 

```sh
activate tensorflow
d:
cd xugang
jupyter notebook
ctrl+C
conda deactivate

```


