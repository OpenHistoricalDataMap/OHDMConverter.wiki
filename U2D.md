# TODO

# Order of update process

The update process consists of two separate stages. The first stage updates
IntermediateDB from a complete current OSM snapshot imported into UpdateDB.
After this stage, IntermediateDB represents the current OSM state. UpdateDB
is no longer needed after the first stage. The second stage imports the
resulting changes into OHDM and is not yet implemented.

### 1. Update UpdateDB into IntermediateDB (current implementation)

1. Reset the entity status flags in IntermediateDB (`valid`, `deleted`,
   `geom_changed`, `object_changed` and `object_new`).
2. Mark entities as `valid` when their OSM ID and timestamp match the
   corresponding entry in UpdateDB. Matching timestamps are treated as
   indicating unchanged entities.
3. Mark entities absent from the complete current OSM snapshot in UpdateDB as
   `deleted = true`. Keep their rows in IntermediateDB for later steps.
4. Remove unchanged entities from UpdateDB.
5. Mark entities whose geometry changed as `geom_changed`, including entities
   affected by changed or deleted members and by changes in nested relations.
6. Keep membership rows affected by deleted entities in IntermediateDB and mark
   them `deleted = true`.
7. Mark entities whose object attributes changed with `object_changed = true`.
8. Distinguish new entities from changed entities in UpdateDB.
9. Copy changed entity data and timestamps into IntermediateDB, and insert new
   nodes, ways and relations. New entities do not receive OHDM IDs until the
   later OHDM import.
10. For changed or new ways and relations, retain their old membership rows
    with `deleted = true` and add their current membership rows with
    `deleted = false`.

### 2. Update OHDM from IntermediateDB (partially implemented)

1. Require the OSM snapshot export date as a command-line parameter (`yyyy-MM-dd`).
2. For entities marked unchanged, extend matching `geoobject_geometry` links’ `valid_until` to the snapshot date.
3. Import entities marked new, in node → way → relation order. New links use the snapshot date for `valid_until`.
4. Import entities whos object and/or geometry changed.
5. Remove deleted IntermediateDB rows and record a successful update. Import errors can be logged and processing can continue, so the update does not yet provide a reliable success status for safe cleanup.

**Assumptions/decisions**

- `valid_until` is inclusive: an old version ends the day before the new
  version starts, so the validity periods do not overlap.
- When a new update starts `valid_until` should be set to the date when the osm data was exported.



# How to
<details>
<summary>Generate an automatic update</summary>

The update job can be automated, i.e. a new .osm file should be imported into the database periodically. This may be necessary to keep the map data up to date, as our world is constantly changing.

In order to be able to automate the update job, it must be ensured that the following files exist and ideally are located in one place:
* _OHDMConverter_ - the jar file of the OHDMConverter, i.e. [OHDMConverter_0_5_1.jar](https://github.com/OpenHistoricalDataMap/OHDMConverter/releases/download/v0.5.1/OHDMConverter_0_5_1.jar)
* _jdbc-driver_ - the jar of the PostgreSQL, i.e [postgresql-42.3.3.jar](https://jdbc.postgresql.org/download/postgresql-42.3.3.jar)
* _intermediate_parameter_ - txt file with connection settings for intermediate schema
* _ohdm_parameter_ - txt file with connection settings for ohdm schema
* _update_parameter_ - txt file with connection settings for a temporary update schema

> To ensure that all paths are set correctly in the following explanations, I would recommend working with absolute paths.

**Note** all required schemes should be in the same database
<details>
<summary>Ubuntu 20.04 - CronJob</summary>

The update job is realised in Ubuntu 20.04 via cronjob. To create a cronjob, you need an executable bash script that can later be added to the crontabs.

### Create .sh script for the cronjob
In the [installation instructions section 3](https://github.com/OpenHistoricalDataMap/OHDMConverter/wiki/Installation-Guide#3-preparation-for-the-conversions), a folder was created which also serves as the directory in which the bash script is saved.

create a bash script like `update.sh` and add executive rights to it `chmod +x update.sh`

now open the script and write into it<br>
**NOTE** the following script is an example with small sample data, make sure you change the important entries (e.g. osm link). 
```
bash
#! /bin/bash

cd ~/convert # be sure that all data in these directory
now=$(date +%Y-%m-%d-%H-%M) # for other date formats look at `man date`
filename=htw-$now.osm.bz2 # example name

# download osm.bz2 file, example HTW Berlin area
if wget -O $filename "https://api.openstreetmap.org/api/0.6/map?bbox=13.52157,52.45568,13.52936,52.45923"
then
    bunzip2 -kf $filename
    printf "decompressed $filename \n\n"
else
    printf "Download failed \n"
    exit 0
fi

converter=$(find . -name 'OHDMConverter*.jar')
jdbc_driver=$(find . -name 'postgresql*.jar')
intermediate_parameter=$(find . -name 'interdb.txt')
osm_file=$(find . -name '*'$now'.osm')

# possibly provide further notifications, for example mailto admin
if [ -f $converter ]; then
    printf "find $converter\n"
else exit 0;
fi

if [ -f $jdbc_driver ]; then
    printf "find $jdbc_driver\n"
else exit 0;
fi

if [ -f $intermediate_parameter ]; then
    printf "find $intermediate_parameter\n"
else exit 0;
fi

if [ -f $osm_file ]; then
    printf "find $osm_file\n"
else exit 0;
fi

# TODO change to update
java -p $jdbc_driver -jar $converter -o $osm_file -i $intermediate_parameter

## theoretic update
# java -d [path/to/jdbc-driver.jar] -jar [path/to/OHDMConverter.jar]\
# -o [path/to/yourFile.osm]\
# -u [path/to/update_database_parameter.txt]\
# -i [path/to/intermediate_database_parameter.txt]\
# -d [path/to/ohdm_database_parameter.txt]
```

### Add the script to crontab
In order for the script to be executed periodically, it must be added to the crontab.

`sudo crontab -e` to open crontab as root

and add at the end of the file

`*\10 * * * * /path/to/sh_file >> /path/to/logfile-$(date +\%Y-\%m-\%d-\%H-\%M).log 2>&1` &larr; execute script every 10 minutes

`0 1 01 03 * /path/to/sh_file >> /path/to/logfile-$(date +\%Y-\%m-\%d-\%H-\%M).log 2>&1` &larr; execute every year 3 March 1 a.m

**NOTE:** for other date formats look at `man date`

<details>
<summary>Each star stands for a different parameter</summary>

```
┌───────────── Minute (0 - 59)
│ ┌───────────── Stunde (0 - 23)
│ │ ┌───────────── Tag des Monats (1 - 31)
│ │ │ ┌───────────── Monat (1 - 12)
│ │ │ │ ┌───────────── Wochentag (0 - 6)
│ │ │ │ │
* * * * *   /path/to/sh_file ...
```

### examples

| Minute | Hour | Day of Month | Month | Day of Week | meaning |
|:---:|:---:|:---:|:---:|:---:|:---|
| * | * | * | * | * | Jede Minute, rund um die Uhr, sieben Tage die Woche |
| 0 | 0 | * | * | * | Täglich null Uhr |
| 5	| * | * | * | * | Fünf Minuten nach jeder vollen Stunde | 
| */5 | * | * | * | * | Alle 5 Minuten |
| 1-59/2 | * | * | * | * | Jede ungerade Minute |
| 5-59/20 | * | * | * | * | 5, 25 und 45 Minuten nach jeder vollen Stunde | 
| 59 | 23 | * | * | 0 | Jeden Sonntag um 23:59 Uhr. Manche Cron-Syntax erlaubt neben 0 für Sonntag auch 7 für Sonntag. |
| 20,30 | 1 | * | * | 1-5 | Montags bis Freitags jeweils um 01:20 und 01:30 Uhr |
| 0 | 1 | 1-7 | 12 | 1 | Das Programm wird um 1:00 an jedem Tag zwischen 1. bis 7. Dezember UND zusätzlich an jeden Montag im Dezember aufgerufen, da hier der Sonderfall greift, dass nur entweder der Tag des Monats oder der Tag der Woche übereinstimmen muss (siehe oben). |

</details>

</details>

<br><br>

<details>
<summary>Windows - schtask</summary>

**TODO**

</details>

</details>

# Problems

<details>

<summary>How to deal with problems in the update process?</summary>

There is a possibility that the update process between UpdateDB and IntermediateDB or from IntermediateDB to OHDM could fail.
Considering that the time needed to update the OHDM database is probably a lot, the probability for an interruption of the process rises.

Current solutions to the problem could be:
- Packing the operations of Update -> Intermediate and Intermediate -> OHDM into a transaction. The update process would need to start again from the start of the transaction.
- Finding out the point of interruption and starting the update process after the last successful operation again

</details>

<details>
<summary>dummy-ohdm-objects</summary>

In the `OHDMImporter.java`-Class we assign nameless OSM-Elements a dummy OHDM-Object. A dummy OHDM-Object always consists of an OHDM-ID of *1*. As we are relying on the OHDM-ID for OHDM-related access and manipulation in the Intermediate -> OHDM Import, this could lead to propagating problems. For instance, deleting a nameless OSM-Element based on its ID would lead to a removal of every nameless OSM-Element in the same table.

Possible solutions to the shared dummy-ID problem include:

- **Exclude unnamed entities from the import.** Set `namedEntitiesOnly` to `true` and ensure that unnamed entities with a class ID are also skipped.
- **Assign each unnamed entity a unique OHDM object ID.** This avoids sharing the dummy ID, but gives every unnamed OSM entity its own OHDM object identity, which may imply semantics that the entity does not have.
- **Keep the shared dummy object and store OSM provenance for each link.** Record the OSM entity type and ID on each `geoobject_geometry` link, or in a separate mapping table.

</details>

<details>
<summary>osm-content-not-persisted</summary>

The importer currently does not persist the OSM-content-field to OHDM. `OHDMImporter.addContentAndURL()` reads the `description` tag, but the content insert is commented out and URL handling is not implemented. Therefore, there are no OSM-derived `content` or `geoobject_content` records to update.

</details>

<details>
<summary>external-manipulation-of-ohdm-database</summary>

The assumption that the last changes to the OHDM database occurred during the last import is incorrect:

* External users can also make changes to the OHDM database. A comparison between Intermediate and OHDM would therefore be necessary, to identify changes since the last import.

</details>

<details>
<summary>valid-flag-uncertainty</summary>

The `valid` flag currently only indicates that the OSM element still **exists** and the OSM **timestamp has not changed**.

It is unclear whether the object has changed since then without the timestamp changing.

</details>