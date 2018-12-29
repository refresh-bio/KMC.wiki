Python wrapper for C++ KMC API is made to mimic C++ API interface. C++ are python are very different languages, so some compromise needs to be made. For example in python it is not possible to pass integer by reference, but in C++ KMC API this is the way the counter of k-mer is returnet. One (rather ugly) workaroud is to wrap integer in a class that is passed by reference in python.

```py_kmc_api``` module contains following classes:
* CountVec - it contains one filed (value) which is a list of integers being an output parameter of ```GetCountersForRead``` method of ```CKMCFile``` class.
* Count - it contains on filed (value) which is a single integer  being an output parameter of ```ReadNextKmer``` and ```CheckKmer``` methods of ```CKMCFile``` class.
* CKMCFileInfo - contains base information of KMC database.
* CKmerAPI - represents a single k-mer.
* CKMCFile - represents a KMC database, that may be opened in one of two modes: listing(only part of it is loaded into memory, privides sequential access to the database), random access (whole database is loaded into memory, provides existence query of a specific k-mer).

The public interface of this classes is described below.

***
CKMCFileInfo class
=


