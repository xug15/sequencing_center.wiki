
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







