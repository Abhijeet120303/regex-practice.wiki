# Regular Expression

1)In a Spring Boot application, the Data Transfer Object (DTO) pattern is often used to encapsulate data being transferred between different layers of the application, such as between the controller and the service layer.<br>
2) Regular expressions (regex) can be employed within DTOs to enforce specific patterns for the data being transferred.<br>
3) This is particularly useful for validating and ensuring the integrity of the input data. Here's a guide on how you can use regex in DTOs within a Spring Boot application.<br>
***
# Annotation-Based Validation with @Pattern in DTOs:
Spring provides the @Pattern annotation as part of the javax.validation.constraints package. This annotation can be used to enforce that a field in a DTO adheres to a specific regex pattern.

## Example 

import javax.validation.constraints.Pattern;

public class UserDTO {

    @Pattern(regexp = "[A-Za-z]+", message = "Username must contain only letters")
    private String username;

    // other fields, getters, and setters
}
***
# 10 Examples on Regular Expressions
<b>1. For Username </b><br>
- Username should have 5 to 15 characters<br>
- Username should have only small letters and digits<br>
<b>Regular Expression = [a-z0-9]{5,15}</b>
***
<b>2. For Email </b><br>
- Email Must be 8 to 25 characters
- Email Should have only lowercase characters
- Email Should Include "@" & "." Special characters.<br>
<b>Regular Expression = [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}</b>
***
<b>3. For Password </b><br>
- Password Should be minimum of 8 character
- Password Should have atleast 1 capital letter
- Password Should have 1 small letter
- Password Should have atleast 1 special characterfrom => @, _ ,- <br>
<b>Regular Expression =^(?=.*[a-z])(?=.*[A-Z])(?=.*[@_,\\-]).*$</b>
***
<b>4. For age </b><br>
- Age Should be Positive Integer
- Age is between 0 to 120<br>
<b>Regular Expression = [0-9]{0,120}</b>
***
<b>5. For Mobile Number </b><br>
- Mobile Number Should be Positive Integer
- Mobile Number size is 10 digits<br>
<b>Regular Expression =^\\+?[0-9]{10,}$</b>
***
<b>6. For Credit Card Number </b><br>
- Credit Card Number Should be Positive Integer
- Credit Card Number size is 16 To 19 digits<br>
<b>Regular Expression = [0-9]{16-19}</b>
***
<b>6. For Vehicle Registration Number </b><br>
- Should start with two uppercase letters.
- Followed by 1-2 digits and optional letters.
- Length should be between 4 and 10 characters.<br>
<b>Regular Expression = [A-Z]{2}\d{1,2}[A-Z]{0,3} </b>
***
<b>7. For Currency Code </b><br>
- Should be a three-letter uppercase code (e.g., USD, EUR).<br>
<b>Regular Expression = [A-Z]{3} </b>
***
<b>8. For Product Code </b><br>
- Should start with a letter.
- Followed by alphanumeric characters.
- Length should be between 4 and 15 characters.<br>
<b>Regular Expression = [A-Za-z][A-Za-z0-9]{3,14} </b>
***
<b>9. For Postal Code</b><br>
- Should be alphanumeric.
- Length should be between 5 and 10 characters.<br>
<b>Regular Expression = [A-Za-z0-9]{5,10} </b>
***
<b>10. For Hex Color Code</b><br>
- Should start with "#" followed by 6 characters representing a hex color code.<br>
<b>Regular Expression = #([A-Fa-f0-9]{6}) </b>
***





