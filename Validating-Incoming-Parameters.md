We have seen how easy it is to bind parameters to our handler method. On numerous occasions you will want to ensure that  incoming parameters are valid. geeMVC offers various possibilities for validating your data. These include:

###Validation Methods

1. [Using the @Check annotation in your request handler.](#using-the-check-annotation-in-your-request-handler)
2. Using validation annotations directly on request handler parameters.
3. Using validation annotations directly on bean properties.
4. Using a custom validator to check bean.

####Using the @Check annotation in your request handler.

Incoming request data can be validated by annotating the request handler method using the _@Check_ annotation. _@Check_ provides the following elements:

#####@Check
|Element|Type|Default|Description|
|---|---|---|---|
|param|java.lang.String[]|Empty array|List of parameter names to be validated.|
|required|boolean|false|Determines if the parameter is required.|
|on|java.lang.String[]|Empty array|List of paths that this check is valid for.|
|min|double|-1|Checks that a number is greater or equal to the specified minimum value.|
|max|double|-1|Checks that a number is smaller or equal to the specified maximum value.|
|minLength|int|-1|Checks that a string, collection or map has a minimum length of the specified value.|
|maxLength|int|-1|Checks that a string, collection or map has a maximum length of the specified value.|
|is|java.lang.String|Empty string|Allows script based evaluation with either simple comparison, regular expression, JavaScript, Groovy or MVEL.|
|message|java.lang.String|empty string|Specifies a custom error message for this validation rule.|

In the previous section [Binding a Bean to your Handler Method](https://github.com/commerceboard/geemvc/wiki/Binding-a-Bean-to-your-Handler-Method) we created a controller and form bean for holding our form values. Subsequently we extended our controller with a new [update handler method and a JPA bean](https://github.com/commerceboard/geemvc/wiki/Automatically-Populating-a-JPA-Bean). Now lets extend the controller class again and add the _@Check_ validation rules.
