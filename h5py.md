
[Quick Start Guide](https://docs.h5py.org/en/stable/quick.html#quick)
```sh
conda install h5py
/home/xugang/anaconda3/bin/python
```

```py
# Appendix: Creating a file
import h5py
import numpy as np
f = h5py.File("/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5", "w")
dset[...] = np.arange(100)
dset = f.create_dataset("mydataset", (100,), dtype='i')
f.close()


# read file

f2=h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5','r')

list(f2.keys())
['mydataset']

dset2 = f2['mydataset']

dset2.shape
(100,)
dset2.dtype
dtype('int32')



```