```c#
            using System.ComponentModel.DataAnnotations;

            // create object to test
            var req = new RegisterSerialNumberChangedRequest();
            // assign value to tested field
            req.PreviousSerialNumber = "asdasdad,@!@#$$";

            // validation context with the property to validate
            var validationContext = new ValidationContext(req) { MemberName = "PreviousSerialNumber" };
            // list to collect results
            var validationResults = new List<ValidationResult>();

            Validator.TryValidateProperty(req.PreviousSerialNumber, validationContext, validationResults);
```