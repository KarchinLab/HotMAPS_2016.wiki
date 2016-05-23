Please see the initial setup section for [3D HotMAPS tutorial](https://github.com/KarchinLab/HotMAPS/wiki/Tutorial) before proceeding to do the 1D version.

### 1D Version

This is very similar to the 3D detection one but instead of the 3D versions
of the make commands, the 1D versions are used instead. If you have 
a SGE cluster, the code can be executed in parallel:

```bash
$ make runParallelHotspot1D OUTPUT_DIR=myoutput_dir
```

If not, then run the non-parallel version:

```bash
$ make runNormalHotspot1D OUTPUT_DIR=myoutput_dir
```

Only for the parallel execution do you need to execute the
next merging step. Otherwise continue without running.

```bash
$ make mergeHotspotFiles1D OUTPUT_DIR=myoutput_dir
```

Perform multiple testing correction on the p-values.

```bash
$ make multipleTestCorrect1D OUTPUT_DIR=myoutput MUPIT_ANNOTATION_DIR=annotation_dir Q_VALUE=myqvalue 
```

Construct hotspot regions for each structure.

```bash
$ make findHotregionStruct1D OUTPUT_DIR=myoutput_dir Q_VALUE=myqvalue MUPIT_ANNOTATION_DIR=annotation_dir
```

Construct merged hotspot regions evidenced from all PDBs to form the gene-level
regions.

```bash
$ make findHotregionGene1D OUTPUT_DIR=myoutput_dir Q_VALUE=myqvalue MUPIT_ANNOTATION_DIR=annotation_dir