## Find files contain string
```
grep -r 'text goes here' path_goes_here
grep --color -r "description_check" src/
```
More: [http://www.cyberciti.biz/faq/howto-search-find-file-for-text-string/](http://www.cyberciti.biz/faq/howto-search-find-file-for-text-string/)

## MySQL command
### Show result like table
can use \G, \g
```
SELECT * FROM sometable\G;
```
### Log slow queries
Open `my.cnf` file
```
sudo nano /usr/local/opt/mysql/my.cnf
```
Write these lines to file
```
slow-query-log  = /var/log/mysql/mysql-slow.log
long_query_time  = 1
log-queries-not-using-indexes
```
### Using EXPLAIN to view how MySQL handle the query
```
EXPLAIN SELECT * FROM table;
```
### View precise time in SQL query
```
set profiling=1;
select count(*) from tables;
show profiles;
```
### SCHEMAS Command
```
select COLUMN_NAME from information_schema.COLUMNS where TABLE_NAME='m_shop'; #Show columns name
```
### Links
[Webinar_2013_Advanced_Query_Tuning.pdf](https://www.percona.com/sites/default/files/presentations/Webinar_2013_Advanced_Query_Tuning.pdf)
## SVN
### Revert
```
svn revert -R src/app/views/   //Revert folder
svn revert src/app/views/index.php // revert file
svn propset svn:ignore cache .    // cache is folder you want to ignore
```

### Config file paths
```
/usr/local/opt/mysql/my.cnf // MYSQL config
```

### Import and Export in MySQL
[Import and export in MySQL](http://stackoverflow.com/questions/11407349/mysql-how-to-export-and-import-an-sql-file-from-command-line)

### Find folder
```
mdfind kind:folder "folder_name"
```

[https://github.com/jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line)

#Postgres Command
##Change password of user postgres
```
sudo passwd postgres
```
##Quit postgres interactive commandline
```
\q
```