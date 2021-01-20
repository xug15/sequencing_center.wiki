# File Objects

## List
* [[h5py]]  
* [[File Objects]]  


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
```