
[Quick Start Guide](https://docs.h5py.org/en/stable/quick.html#quick)
```sh
conda install h5py
/home/xugang/anaconda3/bin/python
```

```py

>>> import h5py
>>> f=h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/miten_PC_DD_580_R7.3_ZYMO_mC_2_09_11_15_1851_1_ch25_file11_strand.fast5','r')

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

# Appendix: Creating a file
>>> import h5py
>>> import numpy as np
>>> f = h5py.File("/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5", "w")
>>> dset = f.create_dataset("mydataset", (100,), dtype='i')

>>> import h5py
>>> import numpy as np
>>> with h5py.File("mytestfile.hdf5", "w") as f:
>>> dset = f.create_dataset("mydataset", (100,), dtype='i')


```