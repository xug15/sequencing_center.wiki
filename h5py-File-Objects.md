
## List

* [[h5py]]  
* [[h5py File Objects]] 
* [[h5py group]] 
* [[h5py datasets]] 
* [[h5py dimension scales]] 


# File Objects

HDF5 files work generally like standard Python file objects. They support standard modes like r/w/a, and should be closed when they are no longer in use. However, there is obviously no concept of “text” vs “binary” mode.

```py
f = h5py.File('myfile.hdf5','r')
```
| | |
|-|-|
|r	|Readonly, file must exist (default)|
|r+	|Read/write, file must exist|
|w	|Create file, truncate if exists|
|w- or x	|Create file, fail if exists|
|a	|Read/write if exists, create otherwise|

# File drivers

HDF5 ships with a variety of different low-level drivers, which map the logical HDF5 address space to different storage mechanisms. You can specify which driver you want to use when the file is opened:

```py
f = h5py.File('myfile.hdf5', driver=<driver name>, <driver_kwds>)
f=h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5','r')
```