## GffRead64 

GFF/GTF utility providing format conversions, filtering, FASTA sequence 
extraction and more. This version has been updated to support large genomes where a single scaffold can exceed 2Gbp.

More details and usage examples can be found in the paper [DOI: 10.12688/f1000research.23297.1](http://dx.doi.org/10.12688/f1000research.23297.1) which can be also used to cite this software.

The official webpage with download packages for this utility can be found online here: 
 http://ccb.jhu.edu/software/stringtie/gff.shtml#gffread

Use `gffread -h` to see the command line usage options.

## Installation
Building this program from source requires the [GCLib](../../../gclib64) source code 
library. The `make` command should automatically fetch the latest gclib version from the repository if no `../gclib64` directory is found.

```
  cd /some/build/dir
  git clone https://github.com/alekseyzimin/gffread64
  cd gffread64
  make release
```
This should create the **gffread** binary in the current directory.


