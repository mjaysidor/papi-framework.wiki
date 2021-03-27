### What, how & why:
Papi handles database schema via migrations. The way it works is that there are two db schemas - the state of actual database and the state of PHP coded resource classes. If there are any differences - an SQL migration with statements to bring the Postgresql database up to date can be created. After creating it - you can execute it via command line.

### Commands:
* **migration:make** Generates migrations based on differences between code (PHP Resource objects) and current database schema   
* **migration:execute** Executes created migrations  