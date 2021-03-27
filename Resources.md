### What, how & why:
Resource classes are used to represent an API resource. They are stored in Postgresql database as tables. Creating resource classes allows you to create controllers with automated CRUD endpoints and migrations which bring database schema up to date, no more custom SQL statements! 
There are two ways to create a resource - recommended way is to use CLI module ("php cli make:resource"), but you can simply create a class extending \papi\Resource\Resource. **The CLI way saves you some time by creating corresponding CRUD controller on the spot.**

### Elements of resource class:
* **getTableName()** - sets the name of the corresponding Postgresql database table
* **getFields()** - manages the fields of the resource. Fields are stored in format 'field_name' => new FieldType(params), ex. 'content' => new Varchar(100). Changing the content of this method will result in being able to generate a migration to bring db schema up to date. Apart from plain fields - relations are also stored in this method.
* **getDefaultSELECTFields()** - specifies which fields are being returned by default on GET requests to resource endpoints. Simply store field names as strings, no array keys needed, ex. ['id', 'content'].
* **getEditableFields()** - specifies which of the fields can be edited via user PUT requests after the creation of the resource object, ex. ['content']. 
* **getPUTValidators()** - stores validators for PUT (edit resource) requests. Multiple validators may be specified for a field. Validators are stored in following format: 'field_name' => [new SomeValidator(options), new SomeOtherValidator(options)]. 
* **getPOSTValidators()** - same as above, but for POST (create resource) requests.