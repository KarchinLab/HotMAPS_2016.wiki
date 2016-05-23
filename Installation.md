HotMAPS is intended to be ran on linux operating systems.

## Python

The python code depends on the following python libraries (listed in requirements.txt):

* numpy
* scipy
* biopython

The necessary python libraries can be installed through pip.

```bash
$ pip install -r requirements.txt
```

The exact version numbers may not be necessary but are what it was tested on.

## Java

For consistency of processing protein chain descriptions found in the PDB file to that performed in MuPIT, we use BioJava to annotate each chain and add that label as a column in the input file to our pipeline. Download the BioJava 3.1 core and structure jar files and place them in a directory called "lib".