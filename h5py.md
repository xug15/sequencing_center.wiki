```sh
conda install h5py
/home/xugang/anaconda3/bin/python
```

```py

>>> import h5py
>>> f = h5py.File('mytestfile.hdf5', 'r')

>>> list(f.keys())
['mydataset']

>>> dset = f['mydataset']

>>> dset.shape
(100,)
>>> dset.dtype
dtype('int32')

>>> dset[...] = np.arange(100)
>>> dset[0]
0
>>> dset[10]
10
>>> dset[0:100:10]
array([ 0, 10, 20, 30, 40, 50, 60, 70, 80, 90])
```