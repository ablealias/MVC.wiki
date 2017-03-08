**`Data Annotation validators`** to perform _**validation**_ in an ASP.NET MVC application. The advantage of using the Data Annotation validators is that **_they enable you to perform validation simply by adding one or more attributes_** – such as the _Required_ or _StringLength_ attribute – to a class property.<br>
Use validator attributes to perform validation. Below are several popular built-in validation attributes:<br>
* **[CreditCard]:** Validates the property has a credit card format.
* **[Compare]:** Validates two properties in a model match.
* **[EmailAddress]:** Validates the property has an email format.
* **[Phone]:** Validates the property has a telephone format.
* **[Range]:** Validates the property value falls within the given range.
* **[RegularExpression]:** Validates that the data matches the specified regular expression.
* **[Required]:** Makes a property required.
* **[StringLength]:** Validates that a string property has at most the given maximum length.
* **[Url]:** Validates the property has a URL format.

````
public class Movie
{
    public int Id { get; set; }

    [Required]
    [StringLength(100)]
    public string Title { get; set; }

    [Required]    
    [DataType(DataType.Date)]
    public DateTime ReleaseDate { get; set; }

    [Required]
    [StringLength(1000)]
    public string Description { get; set; }

    [Required]
    [Range(0, 999.99)]
    public decimal Price { get; set; }

    [Required]
    public Genre Genre { get; set; }

    public bool Preorder { get; set; }
}
````
## Custom validation
Validation attributes work for most validation needs. However, some validation rules are specific to your business, as they're not just generic data validation such as ensuring a field is required or that it conforms to a range of values. For these scenarios, _custom validation attributes_ are a great solution. Creating your own custom validation attributes in MVC is easy. Just inherit from the **`ValidationAttribute`**, and override the **`IsValid`** method. The IsValid method accepts two parameters, the first is an object named **`value`** and the second is a **`ValidationContext`** object named _validationContext_. Value refers to the actual value from the field that your custom validator is validating.
````
public class ClassicMovieAttribute : ValidationAttribute, IClientModelValidator
{
    private int _year;

    public ClassicMovieAttribute(int Year)
    {
        _year = Year;
    }

    protected override ValidationResult IsValid(object value, ValidationContext validationContext)
    {
        Movie movie = (Movie)validationContext.ObjectInstance;

        if (movie.Genre == Genre.Classic && movie.ReleaseDate.Year > _year)
        {
            return new ValidationResult(GetErrorMessage());
        }

        return ValidationResult.Success;
    }
}
````
## Remote validation
Remote validation is a great feature to use when you need to _validate data on the client against data on the server_. For example, your app may need to verify whether an email or user name is already in use, and it must query a large amount of data to do so. Downloading large sets of data for validating one or a few fields consumes too many resources. It may also expose sensitive information. An alternative is to make a round-trip request to validate a field.<br>
You can implement remote validation in a two step process. First, you must annotate your model with the **`[Remote]`** attribute. The **`[Remote]`** attribute accepts multiple overloads you can use to direct client side JavaScript to the appropriate code to call. The example points to the `VerifyEmail` action method of the _`Users controller`_.
````
public class User
{
    [Remote(action: "VerifyEmail", controller: "Users")]
    public string Email { get; set; }
}
````
The second step is putting the validation code in the corresponding action method as defined in the [Remote] attribute. It returns a `JsonResult` that the client side can use to proceed or pause and display an error if needed.
````
[AcceptVerbs("Get", "Post")]
public IActionResult VerifyEmail(string email)
{
    if (!_userRepository.VerifyEmail(email))
    {
        return Json(data: $"Email {email} is already in use.");
    }

    return Json(data: true);
}
````
Now when users enter an email, JavaScript in the view makes a remote call to see if that email has been taken, and if so, then displays the error message. Otherwise, the user can submit the form as usual.