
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
