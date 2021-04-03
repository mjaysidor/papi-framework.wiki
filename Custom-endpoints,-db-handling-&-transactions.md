## What, how & why:
If you need to create endpoint which does more than just a standard REST handling you need to know a few things:

### Responses
Papi controllers should return a Response object. Following are currently available:
* AccessDeniedResponse
* ErrorResponse
* JsonResponse
* MethodNotAllowedResponse
* NotFoundResponse
* OKResponse
* ValidationErrorResponse  

**Keep in mind that all of the above are json encoded responses.**
 
This is how you return a sample response:  
```
return new OKResponse(
    [
        'some_key'    => 'some_value',
        'another_key' => 'another_value',
    ]
);
```
### Database handling
Papi comes with a database handler PostgresDb(). To manage resources in a custom way, instead of using ResourceCRUDHandler, you can use resource objects directly. This is how you handle CRUD operations on resources:
```
// create database connection
$dbConnection = new PostgresDb();

// create resource handler object
$resource = new Comment();

// get resource collection from database
$resource->get($dbConnection);

// get resource collection

// SELECT content 
// WHERE id > 99 AND content = sample_content
// ORDER BY id DESC

$resource->get(
    $dbConnection,
    ['id>' => 99, 'content=' => 'sample_content'],
    ['content'],
    'id',
    'desc'
);

// get resource by id
$resource->getById($dbConnection, '117');

// create resource
$resource->create(
    $dbConnection,
    ['content' => 'the content of the comment']
);
                
// update resource
$resource->update(
    $dbConnection,
    '117',              
    ['content' => 'changed content of the comment']
);
                
// delete resource by id 
$resource->delete(
    $dbConnection,
    '117'
);
```
Alternatively, if you need something even more custom, you can use PostgresDb handler directly:
```
// create database connection
                
$dbConnection = new PostgresDb();

// get resource             
$dbConnection->select('comment');
          
// get fields "id" and "content" of comment resource by id = '117'
$dbConnection->select(
    'comment',
    [
        'id',
        'content',
    ],
    [
        'id=' => '117',
    ],
);
             
// create new resource   
$dbConnection->insert(
    'comment',
    ['content' => 'new_content'],
);

// update resource      
$dbConnection->update(
    'comment',
    ['content' => 'new_content'],
    ['id=' => '117']
);

// delete resource by id
$dbConnection->delete(
    'comment',
    ['id=' => '117']
);

// execute a custom query
$dbConnection->query('select * from comment');
```

 
 