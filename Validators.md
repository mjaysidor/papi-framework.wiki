### What, how & why:
Validators are used to validate data on incoming resource POST/PUT requests. In getPUTValidators/getPOSTValidators methods of resource class validators are specified in following format: 'field_name' => [new SomeValidator(options), new SomeOtherValidator(options)]. Each validator class extends AbstractValidator and contains 2 methods - isValid, which performs any checks to confirm or deny provided data validity, and getErrorMessage, which specifies what message is returned to client on validation failure. 

### Available validators:
* **Email()**
* **InArray(array $allowedValues)**
* **MaxLength(int $maxLengthOfString)**
* **MinLength(int $minLengthOfString)**
* **NotBlank()** - not null, nor empty string
* **NotNull()**
* **PositiveInteger()** - integer no less than zero
* **Regex(string $regex)** - string compliant with provided regular expression
* **Url()** - valid URL string