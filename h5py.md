
[Quick Start Guide](https://docs.h5py.org/en/stable/quick.html#quick)

## List

* [[h5py]]  
* [[h5py File Objects]] 
* [[h5py group]] 
* [[h5py datasets]] 
* [[h5py dimension scales]] 

## Install
```sh
conda install h5py
/home/xugang/anaconda3/bin/python
```

## Quick start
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
f2.close()
# Groups and hierarchical organization
f = h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5', 'a')
grp = f.create_group("subgroup")

dset = f.create_dataset("mydataset", (100,), dtype='i')


dset2 = grp.create_dataset("another_dataset", (50,), dtype='f')
dset2.name
'/subgroup/another_dataset'

dset3 = f.create_dataset('subgroup2/dataset_three', (10,), dtype='i')
dset3.name
'/subgroup2/dataset_three'

dataset_three = f['subgroup2/dataset_three']

for name in f:
   print(name)

...
mydataset
subgroup
subgroup2

'subgroup' in f
True
'subgroup22' in f
False

>>> def printname(name):
...     print(name)
...
>>> f.visit(printname)
subgroup
subgroup/another_dataset
subgroup2
subgroup2/dataset_three
# attributes
dset.attrs['temperature'] = 99.5
dset.attrs['temperature']
99.5
'temperature' in dset.attrs
True

```