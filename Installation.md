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

For consistency of processing protein chain descriptions found in the PDB file to that performed in MuPIT, we use BioJava to annotate each chain and add that label as a column in the input file to our pipeline. Place the following jar files into a directory called "lib":  [BioJava 4.2 core](https://repo1.maven.org/maven2/org/biojava/biojava-core/4.2.0/biojava-core-4.2.0.jar), [BioJava 4.2 structure](https://repo1.maven.org/maven2/org/biojava/biojava-structure/4.2.0/biojava-structure-4.2.0.jar), [BioJava 4.2 alignment](https://repo1.maven.org/maven2/org/biojava/biojava-alignment/4.2.0/biojava-alignment-4.2.0.jar), [slf4j](http://repo2.maven.org/maven2/org/slf4j/slf4j-api/1.7.21/slf4j-api-1.7.21.jar), and [vecmath](http://central.maven.org/maven2/javax/vecmath/vecmath/1.5.2/vecmath-1.5.2.jar).