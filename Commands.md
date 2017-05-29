### Tablespace Monitoring
Allow to retrieve a complete report containing statistics for the spaces of the instance tablespaces.

`montbs [-directory=<dir:.>] [-exclude=<list of tbs>] [-critical=<limit:85>] [-warning=<limit:95] [-undo=<alsoUndo:y>] [-cluster=<#threads:1>]`

* **directory**: report will be generated here
* **exclude**: list of tablespaces to exclude from the report
* **critical**: higher threshold on the percentage of space used
* **warning**: like critical, but the threashold is lower
* **undo**: check also for the Undo tablespaces
* **cluster**: number of thread which will perform the task

### Data Export
Export tables or datasets from databases to files in different formats.

`exp <-tables>=<list of tables>|<-queries>=<list of queries> [-directory=<dir:.>] [-filename=<file:%i-%h_%d_%u>] [-format=<value:tab>] [-parallel=<#workers:1>] [-cluster=<#threads:1>]`

Only for tab format

`[-C=<value>] N times`

Only for csv format

`[-start=<value:1>] [-end=<value:file.length>] [-delimiter=<value:,>] `

* **parallel**: number of worker that in parallel will export the data
* **tables**: list of tables to export (can be used with queries)
* **queries**: list of queries to export (can be used with tables)
* **directory**: output directory
* **filename**: output filename (support wildcards)
* **format**: format of the exported files (tab or csv)
* **cluster**: number of thread which will perform the task
* **C**: stands for colformat. Allow you to adjust the width of the multiple columns in a tabular export file
* **start**: export to csv starting from this line
* **end**: export to csv up to this line
* **delimiter**: the column delimiter in a csv file


