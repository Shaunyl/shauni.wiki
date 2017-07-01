## **Following is a changelog of the major devlopments of Shauni**  
**1.0.3** _(Not released yet)_  
 Added option _-growing_ to **montbs**  
 Fixed some bugs and code refactored  
 Added local database Apache Derby to store Montbs data (JPA/Hibernate 5 - Spring Data JPA)  
 
**1.0.2**  
 Used Template design pattern to write a CommandAction to represent the base workflow of a command    
 Code refactored multiple times  
 Fixed some bugs.  
 Added option _-auto_ to **montbs**  
 Added option _-unit_ to **montbs**  
 Added parfile option. Usage:  
```java
exp -parfile=/exp/shauni.par -format=csv -delimiter=;
 
 ### shauni.par ###
filename=%t-%d-%w%u
queries=dba_users(user_id,username):WHERE profile = 'DEFAULT';
        dba_registry(comp_id,comp_name):;
        dual:;
        v$session(sid,event):WHERE type != 'BACKGROUND'
directory=out
parallel=4
cluster=2
```
 The parfile does not support boolean options (_must be added inline_)!  
 
**1.0.1**  
 Used Chain of Responsability design pattern to cope with the filename building through wildcards. 
 Enhanced parallelism:
 * Introduced a way to run jobs simultaneously on different servers/instances through the parameter **cluster**
 * Added further parallelism to the **exp** through the parameter **parallel**. 
 ![exp-shauni-diagram](https://github.com/Shaunyl/shauni/blob/master/exp-shauni.PNG)
 
 Added the property **database.timeout** to specify the timeout of database connections.<br/>
 Up bounded the parameter **cluster**.<br/>