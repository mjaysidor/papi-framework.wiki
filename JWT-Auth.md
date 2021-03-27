READ: https://jwt.io/
### What, how & why:
JWT Authentication system allows you to restrict access to specific endpoints and verify user identity. **In order to create Auth system use "php cli auth:create".** 
### Auth system elements:
* **AuthController**: handles user verification & JWT generation via /auth endpoint.
  * **credentialsValid()** - checks if data passed in request is valid (ex. checks for provided username & password against database table users)
  * **getPayload()** - if credentialsValid() returns true, it returns data to be contained in JWT. Ex. returns roles of user specified in database table users, or expiration date.
  * **getOpenApiDocRequestBody()** - provides OpenAPI request bodydocumentation array for /auth endpoint. Ex. 
> return [
>             'username' => [
>                 'type' => 'string',
>             ],
>             'password' => [
>                 'type' => 'string',
>             ],
>         ];
* OPTIONAL **UserController** - if you decide to handle user identity based on users table with username & password - it handles CRUD operations on database users.
* OPTIONAL **User resource** - a resource containing username, roles and password.
* **JWT class** - creates, encodes & validates JSON Web Tokens.
* **JWTVoters($request)** - extending \papi\Auth\JWTVoter. Used to grant access based on data (payload specified by developer in AuthController) provided in JWT (ex. checks if $this->payload contains user role ADMIN_ROLE). To create custom tokens create classes extending JWTVoter. All you have to do is to override hasValidPayload method.
* **AuthConfig** - sets the secret used in encoding/decoding JSON Web Tokens.