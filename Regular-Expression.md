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
<b>1. For Email </b><br>
- Email Must be 8 to 25 characters
- Email Should have only lowercase characters
- Email Should Include "@" & "." Special characters.<br>
<b>Regular Expression = [a-z]{3,50}(@)[a-z]{3,50}(.)[a-z]{2,3}</b>
***
<b>1. For Password </b><br>
- Password Should be minimum of 8 character
- Password Should have atleast 1 capital letter
- Password Should have 1 small letter
- Password Should have atleast 1 special characterfrom => @,_,-</b>
<b>Regular Expression = [a-zA-Z]{8,15}[@,-,_]</b>

