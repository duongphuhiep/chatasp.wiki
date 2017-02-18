To register a new User

* client (`vuejs+axios`) post to `/api/v1.0/Users/Register`
* which will invoke `UsersController.Register([FromBody] RegisterUserRequest req)` method
* the form data (in the request body) is parsed into the `RegisterUserRequest` model object

* `UsersController.Register()` uses the `ValidateModelAttribute` filter: annotate `[ServiceFilter(typeof(ValidateModelAttribute))]`. 
  * This filter will perform validation on the `RegisterUserRequest`
  * it will return HTTP status 400 (Bad request) with the validation result in details (see: **Sample 1**)
  * it will also slim the validation result to **Sample 2** before returning

* the `RegisterUserRequest` object is validating in 2 levels: attribute-level and object-level
  * The attribute-level validation is performed first
  * The object-level validation is performed only if the attribute-level validation passed
  * the attribute-level validation is declared via Annotation
    * The built-in validation are `[Required]`, `[EmailAddress]`, `[Range(0, 999.99)]`, `[RegularExpression]`, `[StringLength]`, `[Url]`, `[Compare]`...
    * Eg:

      ```
      [Required(ErrorMessage = "The NickName field is required.")]
      [EmailAddress(ErrorMessage = "The Email field is not a valid e-mail address.")]
      [Display(Name = "Dia chi thu dien tu")]
      public string Email { get; set; }
      ```
    * `NickName` uses a custom attribute-level validation

  * The object-level validation is declared by implementing `IValidatableObject` interface. Eg: `Password` and `ConfirmPassword` matching is checked on object-level validation:

      ```
      public class RegisterUserRequest: IValidatableObject
      {
        ...
        public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
        {
          if (Password!=ConfirmPassword) {
            yield return new ValidationResult("Password and Password confirmation mismatched", new[] {nameof(Password), nameof(ConfirmPassword)});
          }
        }
      }
      ```

* so client side `vuejs` must to read the details validation result (**sample ~~1~~ 2**) in order to display validation error in the form accordingly.

## Sample 1
```
{
	"Email": {
		"childNodes": null,
		"children": null,
		"key": "Email",
		"subKey": {
			"buffer": "Email",
			"offset": 0,
			"length": 5,
			"value": "Email",
			"hasValue": true
		},
		"isContainerNode": false,
		"rawValue": null,
		"attemptedValue": null,
		"errors": [{
			"exception": null,
			"errorMessage": "The Email field is not a valid e-mail address."
		}],
		"validationState": 1
	},
	"NickName": {
		"childNodes": null,
		"children": null,
		"key": "NickName",
		"subKey": {
			"buffer": "NickName",
			"offset": 0,
			"length": 8,
			"value": "NickName",
			"hasValue": true
		},
		"isContainerNode": false,
		"rawValue": null,
		"attemptedValue": null,
		"errors": [{
			"exception": null,
			"errorMessage": "empty string"
		}],
		"validationState": 1
	},
	"Password": {
		"childNodes": null,
		"children": null,
		"key": "Password",
		"subKey": {
			"buffer": "Password",
			"offset": 0,
			"length": 8,
			"value": "Password",
			"hasValue": true
		},
		"isContainerNode": false,
		"rawValue": null,
		"attemptedValue": null,
		"errors": [{
			"exception": null,
			"errorMessage": "The Password field is required."
		}],
		"validationState": 1
	},
	"ConfirmPassword": {
		"childNodes": null,
		"children": null,
		"key": "ConfirmPassword",
		"subKey": {
			"buffer": "ConfirmPassword",
			"offset": 0,
			"length": 15,
			"value": "ConfirmPassword",
			"hasValue": true
		},
		"isContainerNode": false,
		"rawValue": null,
		"attemptedValue": null,
		"errors": [{
			"exception": null,
			"errorMessage": "The ConfirmPassword field is required."
		}],
		"validationState": 1
	}
}
```
## Sample 2
it is the slim down version of the **Sample 1** to send over the network
```
{
	"Email": "The Email field is required.",
	"NickName": "empty string",
	"Password": "The Password field is required.",
	"ConfirmPassword": "The ConfirmPassword field is required."
}
```