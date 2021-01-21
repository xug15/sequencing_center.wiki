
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










