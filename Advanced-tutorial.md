This page currently is still under construction

# HotMAPS pipeline

This tutorial will cover how to go from mutations to identifying hotspot regions in protein structure.
The first step, if you have not done so already, is to follow the [tutorial](Tutorial) to setup directories containing the protein structures. The steps will involve first mapping the mutations to protein structures. Subsequent steps will be similar to the previous tutorial. An important difference is that the MuPIT MySQL database will be needed (see [here](MySQL database)).

## Mapping mutations to protein structure

### Mutations

HotMAPS uses mutations in <a href="https://wiki.nci.nih.gov/display/TCGA/Mutation+Annotation+Format+(MAF)+Specification">MAF format</a> as input. All MAF files should be placed into a single directory, e.g. `data/mutations`. By default, HotMAPS finds the MAF files by examining the filename. The files should be named in the following format: start with `input.TYPE.` and ends with `.maf`. `TYPE` is used to distinguish between multiple MAF files, which may, for example, have a file with "LUAD" for lung adenocarcinoma and a separate file which has "PRAD" for prostate adenocarcinoma.

```bash
$ mkdir data/mutations
$ cd data/mutations
$ wget URL of interest
```

### Mapping mutations

Given the mutations are saved in `data/mutations`, the mutations can be mapped with the `prepMutations` make command.

```bash
$ make prepMutations MUT_DIR=data/mutations \
      MUPIT_ANNOTATION_DIR=data/annotation/mupit_annotations \
      MYSQL_DB=mupit_modbase \
      MYSQL_USER=myuser \
      MYSQL_PASSWD=mypassword \
      HYPERMUT=500 
```
Where `myuser` is your MySQL user name, `mypassword` should be your password, `myhost` is the host name for MySQL, and the database name
for Mupit by default is mupit_modbase. Hypermutated samples (i.e. samples containing many mutations) can often reduce the statistical power of HotMAPS. We include the HYPERMUT parameter to filter out samples with more mutations than a given number. The MUPIT_ANNOTATION_DIR parameter points to the directory where the mapping information from mutation to protein structure is saved.