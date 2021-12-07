# Introduction
Besides the possibility to use KMC via a command-line interface (CLI) it is also possible to use it directly from C++ code.
To use the API one needs to include ```kmc_runner.h``` header file and link the application against ```libkmc_core.a```.
KMC depends on zlib and bz2, so these libraries must be also used for linking.

# Simple setup
The simplest way to prepare all necessary files is to run:
```
git clone https://github.com/refresh-bio/KMC/
cd KMC
make bin/libkmc_core.a # -j<n_jobs> recommended for faster compilation
```
As a result, the files needed to use KMC are in following locations:
 * ```include\kmc_runner.h```
 * ```bin\libkmc_core.a```
# Simple working example
Here is a small working example on how to use KMC from C++ code:
```
#include "include/kmc_runner.h"
#include <iostream>
int main()
{
    KMC::Runner runner;

    KMC::Stage1Params stage1Params;
    stage1Params
        .SetKmerLen(31)
        .SetInputFiles({"test1.fq", "test2.fq"});
    
    auto stage1Result = runner.RunStage1(stage1Params);
    
    KMC::Stage2Params stage2Params;

    stage2Params
        .SetOutputFileName("31mers");

    auto stage2Result = runner.RunStage2(stage2Params);

    //print some stats
    std::cout << "total k-mers: " << stage2Result.nTotalKmers << "\n";
    std::cout << "total unique k-mers: " << stage2Result.nUniqueKmers << "\n";
}
```
Assuming the above code is in ```example.cpp``` file the following command may be used to compile the code:
```
g++ -O3 example.cpp bin/libkmc_core.a -o example -lbz2 -lz -lpthread
```
# The philosophy of an API
As it may be seen from the simple example above the KMC run is divided into stages 1 and 2. Each stage has its own parameters set (wrapped in ```Stage1Params``` and ```Stage2Params``` types) and its own results set (wrapped in ```Stage1Results``` and ```Stage2Results``` types).
Everything is contained in the ```KMC``` namespace.
The execution is splitter into two parts to allow the API user to set some of the ```Stage2Params``` parameters basing on ```Stage1Results``` results.
For example, it is possible to determine the memory limit for the second stage basing on the estimated number of unique counted k-mers.
