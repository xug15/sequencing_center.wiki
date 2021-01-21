
## List

* [[h5py]]  
* [[h5py File Objects]] 
* [[h5py group]] 
* [[h5py datasets]] 

Datasets are very similar to NumPy arrays. They are homogeneous collections of data elements, with an immutable datatype and (hyper)rectangular shape. Unlike NumPy arrays, they support a variety of transparent storage features such as compression, error-detection, and chunked I/O.

They are represented in h5py by a thin proxy class which supports familiar NumPy operations like slicing, along with a variety of descriptive attributes:

* shape attribute  
* size attribute  
* ndim attribute  
* dtype attribute  
* nbytes attribute  

```py
>>> import h5py
>>> import numpy as np
>>> f=h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/mit.hdf5','a')
```

## Creating datasets
New datasets are created using either Group.create_dataset() or Group.require_dataset(). Existing datasets should be retrieved using the group indexing syntax (dset = group["name"]).

To initialise a dataset, all you have to do is specify a name, shape, and optionally the data type (defaults to 'f'):
```py
>>> dset = f.create_dataset("default", (100,))
>>> dset = f.create_dataset("ints", (100,), dtype='i8')
```

You may also initialize the dataset to an existing NumPy array by providing the data parameter:
```py
>>> arr = np.arange(100)
>>> dset = f.create_dataset("init", data=arr)
```

## Reading & writing data
HDF5 datasets re-use the NumPy slicing syntax to read and write to the file. Slice specifications are translated directly to HDF5 “hyperslab” selections, and are a fast and efficient way to access data in the file. The following slicing arguments are recognized:

* Indices: anything that can be converted to a Python long  
* Slices (i.e. [:] or [0:10])  
* Field names, in the case of compound data  
* At most one Ellipsis (...) object  
* An empty tuple (()) to retrieve all data or scalar data  

Here are a few examples (output omitted).
```py
>>> dset = f.create_dataset("MyDataset", (10,10,10), 'f')
>>> dset[0,0,0]
>>> dset[0,2:10,1:9:3]
>>> dset[:,::2,5]
>>> dset[0]
>>> dset[1,5]
>>> dset[0,...]
>>> dset[...,6]
>>> dset[()]
```

There’s more documentation on what parts of numpy’s fancy indexing are available in h5py.

For compound data, it is advised to separate field names from the numeric slices:
```py
>>> dset.fields("FieldA")[:10]   # Read a single field
>>> dset[:10]["FieldA"]          # Read all fields, select in NumPy
```
It is also possible to mix indexing and field names (dset[:10, "FieldA"]), but this might be removed in a future version of h5py.

To retrieve the contents of a scalar dataset, you can use the same syntax as in NumPy: result = dset[()]. In other words, index into the dataset using an empty tuple.

For simple slicing, broadcasting is supported:
```py
>>> dset[0,:,:] = np.arange(10)  # Broadcasts to (10,10)
f.close()
```

Broadcasting is implemented using repeated hyperslab selections, and is safe to use with very large target selections. It is supported for the above “simple” (integer, slice and ellipsis) slicing only.

## Multiple indexing
Indexing a dataset once loads a numpy array into memory. If you try to index it twice to write data, you may be surprised that nothing seems to have happened:
```py
>>> f=h5py.File('/home/xugang/data/ZJR-Nanopore/tests/minion_test_reads/mC/my_hdf5_file.h5','a')
>>> dset = f.create_dataset("test", (2, 2))
>>> dset[0][1] = 3.0  # No effect!
>>> print(dset[0][1])
0.0
```
The assignment above only modifies the loaded array. It’s equivalent to this:
```py
>>> new_array = dset[0]
>>> new_array[1] = 3.0
>>> print(new_array[1])
3.0
>>> print(dset[0][1])
0.0
# To write to the dataset, combine the indexes in a single step:

>>> dset[0, 1] = 3.0
>>> print(dset[0, 1])
3.0
```






