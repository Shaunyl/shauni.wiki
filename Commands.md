### MonTbs
Allow to retrieve a complete report containing statistics for the spaces of the instance tablespaces.

`montbs [-directory=<dir:.>] [-exclude=<list of tbs>] [-critical=<limit:85>] [-warning=<limit:95] [-undo=<alsoUndo:y>] [-cluster=<#threads:1>]`

* **directory**: report will be generated here
* **exclude**: list of tablespaces to exclude from the report
* **critical**: higher threshold on the percentage of space used
* **warning**: like critical, but the threashold is lower
* **undo**: check also for the Undo tablespaces
* **cluster**: number of thread which will perform the task