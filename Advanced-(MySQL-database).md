The input data for HotMAPS can also be prepared by directly using the MuPIT MySQL database. A MySQL dump of the MuPIT database containing mutation counts in our study and associated tables that map genome coordinates to PDB structures is available [here](http://karchinlab.org/data/HotMAPS/mupit_modbase.sql.gz). The MuPIT database has a fairly large file size, you may want to directly download and upload to MYSQL.

```bash
$ wget http://karchinlab.org/data/HotMAPS/mupit_modbase.sql.gz
$ gunzip mupit_modbase.sql.gz
$ mysql [options] < mupit_modbase.sql
```

This will create a database named `mupit_modbase`, where `[options]` is the necessary MySQL parameters to login.

Next, the input files need to be generated before starting the `Running 3D HotMAPS` section. The initial input information
is retrieved from the MuPIT MySQL database, in contrast to downloading already made files (done in the `Initial Setup` section). To prepare the input files simply invoke the following make command.

```bash
$ make MYSQL_USER=myuser MYSQL_HOST=myhost MYSQL_DB=mydb prepareHotspotInput
```

Where `myuser` is your MySQL user name, `myhost` is the host name for MySQL, and `mydb` is the database name
for Mupit (Default: mupit_modbase).