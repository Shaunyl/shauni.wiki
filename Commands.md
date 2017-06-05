## Following is an up to date list of all the supported commands
The following options are available for **every** command:

* **help** through --help or -h
  * Prints an help message listing all the available options for the command  
```java
Example:  
-montbs --help
```
* **parfile** through -parfile=/path/to/file
  * External file where to move/add options. Direct options will be merged with parfile options  
```java
Example:
-exp -parfile=shauni.par -directory=out  

### shauni.par ###
queries=dba_registry:;
        dba_users(user_id, username, account_status):WHERE profile = 'DEFAULT';
        v$database:WHERE rownum <= 5
cluster=1
parallel=5
Cusername=30
Caccount_status=20
```

### Tablespace Monitoring
Allow to retrieve a complete report containing statistics for the spaces of the instance tablespaces.

```java
montbs [-directory=<val>]
       [-exclude=<list>]
       [-critical=<val>]
       [-warning=<val>]
       [-undo=<y|n>]
       [-cluster=<val>]
```

* **directory**: report will be generated here
* **exclude**: list of tablespaces to exclude from the report
* **critical**: higher threshold on the percentage of space used
* **warning**: like critical, but the threashold is lower
* **undo**: check also for the Undo tablespaces
* **cluster**: number of thread which will perform the task

### Data Export
Export tables or datasets from databases to files in different formats.

![exp-shauni-diagram](https://github.com/Shaunyl/shauni/blob/master/exp-shauni.PNG)

The **cluster** parameter specifies how many sessions (connections) should be fired, whilst the **parallel** parameter specifies how many workers (separate threads) should be forked.

```java
exp <-tables>=<list>|<-queries>=<list>
    [-directory=<val>]
    [-filename=<val>]
    [-format=<val>]
    [-parallel=<val>]
    [-cluster=<val>]
```

Only for tab format

```java
 [-C=<val>]+
```

Only for csv format

```java
 [-start=<val>]
 [-end=<val>]
 [-delimiter=<val>] 
```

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

#### Export Modes
The are two main export modes: _query_ and _table_.  
Query mode let you write complex queries whose result set is going to be exported.  
Table mode let you export full tables.  

Command **queries** syntax is as follows:

```java
-queries=table1[ alias][,table2[ alias2]]+[(field1,..fieldN)]:filter clauses;+
```

Example:

```java
-queries=dba_users(user_id,username):WHERE profile = 'DEFAULT';dba_registry:WHERE comp_id = 'CONTEXT'
```

Command **tables** syntax is as follows:
```java
-tables=[userX]table1,[userY]table2,..[userZ]tableN
```
#### Options
The option **filename** can be dynamically modified using the following preconfigured wildcards:

* **%t**: name or expression containing the table to export  
* **%d**: timestamp representing the time where the dumpfile has been generated  
* **%w**: worker Id (!=0 if parallel > 1)  
* **%u**: object Id is a incremental id which identifies the object exported by a specific worker  
* **%n**: thread name denoting the name of the thread or session which is running the task (thread-1 for cluster = 1)  

Example:  

`-filename=%t-%d-n-[%w%u]` could stand for instance for `SYS.DBA_TABLES-030617-1718-thread-1[10].txt`.  
It means that the worker 1 running in the thread-1 (so the 1° of a possibly longer list..) exported its 1° object called `sys.dba_tables` the `June 3th of 2017 at 17:18`.

#### Export Formats
Data can be exported in two different formats: _tabular_ and _csv_.  
Tabular mode export data SQL*Plus-like. You can customize the column width.  
CSV mode export data in a CSV-like format. You can customize the delimiter and choose the range of line to export.  
