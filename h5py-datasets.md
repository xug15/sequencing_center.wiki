
## List

* [[h5py]]  
* [[h5py File Objects]] 
* [[h5py group]] 
* [[h5py datasets]] 
* [[h5py dimension scales]] 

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

## Chunked storage
An HDF5 dataset created with the default settings will be contiguous; in other words, laid out on disk in traditional C order. Datasets may also be created using HDF5’s chunked storage layout. This means the dataset is divided up into regularly-sized pieces which are stored haphazardly on disk, and indexed using a B-tree.

Chunked storage makes it possible to resize datasets, and because the data is stored in fixed-size chunks, to use compression filters.

To enable chunked storage, set the keyword chunks to a tuple indicating the chunk shape:
```py
>>> dset = f.create_dataset("chunked", (1000, 1000), chunks=(100, 100))
```
Data will be read and written in blocks with shape (100,100); for example, the data in dset[0:100,0:100] will be stored together in the file, as will the data points in range dset[400:500, 100:200].

Chunking has performance implications. It’s recommended to keep the total size of your chunks between 10 KiB and 1 MiB, larger for larger datasets. Also keep in mind that when any element in a chunk is accessed, the entire chunk is read from disk.

Since picking a chunk shape can be confusing, you can have h5py guess a chunk shape for you:
```py
>>> dset = f.create_dataset("autochunk", (1000, 1000), chunks=True)
```
Auto-chunking is also enabled when using compression or maxshape, etc., if a chunk shape is not manually specified.

The chunk_iter method returns an iterator that can be used to perform chunk by chunk reads or writes:
```py
>>> for s in dset.chunk_iter():
>>>     arr = dset[s]  # get numpy array for chunk
```
## Resizable datasets
In HDF5, datasets can be resized once created up to a maximum size, by calling Dataset.resize(). You specify this maximum size when creating the dataset, via the keyword maxshape:
```py
>>> dset = f.create_dataset("resizable", (10,10), maxshape=(500, 20))
```
Any (or all) axes may also be marked as “unlimited”, in which case they may be increased up to the HDF5 per-axis limit of 2**64 elements. Indicate these axes using None:
```py
>>> dset = f.create_dataset("unlimited", (10, 10), maxshape=(None, 10))
```
## Filter pipeline

Chunked data may be transformed by the HDF5 filter pipeline. The most common use is applying transparent compression. Data is compressed on the way to disk, and automatically decompressed when read. Once the dataset is created with a particular compression filter applied, data may be read and written as normal with no special steps required.

Enable compression with the compression keyword to Group.create_dataset():
```py
>>> dset = f.create_dataset("zipped", (100, 100), compression="gzip")
# Options for each filter may be specified with compression_opts:

>>> dset = f.create_dataset("zipped_max", (100, 100), compression="gzip", compression_opts=9)
f.close()
```






