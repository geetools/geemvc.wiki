We have seen how easy it is to bind parameters to our handler method. On numerous occasions you will want to ensure that  incoming parameters are valid. geeMVC offers various possibilities for validating your data. These include:

###Validation Methods

1. [Using the @Check annotation in your request handler.](#using-the-check-annotation-in-your-request-handler)
2. [Using validation annotations directly on request handler parameters.](#using-validation-annotations-directly-on-request-handler-parameters)
3. [Using validation annotations directly on bean properties.](#using-validation-annotations-directly-on-bean-properties)
4. [Using a custom validator to check bean.](#using-a-custom-validator-to-check-bean)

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

The controller now looks like this:

```java
package com.example;

// @Check validation rules can be set on the class level or on the method handler level.
@Check(param = "accountForm.username", required = true, minLength = 8, maxLength = 30, on = "/add")
@Check(param = "accountForm.password", required = true, minLength = 8, maxLength = 30, on = "/add")

@Controller
@Request("/accounts")
public class AccountController {

    @Request("form")
    public String showForm() {
        return "forward: account/form";
    }

    @Request(path = "add", onError = "account/form")
    public String createAccount(AccountForm accountForm) {

        // Form bean is processed and saved to database ...

        return "forward: account/success";
    }

    // Here we set the @Check validation rule on the method handler level.
    @Check(param = "accountForm.forename", minLength = 3, maxLength = 30)
    @Check(param = "accountForm.surname", minLength = 3, maxLength = 30)
    @Request(path = "update/{id}", onError = "account/form")
    public String updateAccount(@Data AccountBean accountBean) {

        // Account bean is processed and saved to database ...

        return "forward: account/success";
    }
}
```

If you have followed the previous steps and made the validation changes accordingly, try starting the servlet-container again with ```mvn jetty:run``` and then opening up ```http://localhost:8080/accounts/form``` in your browser. You should see the following form:

![Account Form](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/account-form-webpage.png)

> If you are unsure what the current project structure should now look like, check the following [screenshot](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/eclipse-new-project-files.png).

Notice how when we leave the fields blank and send off the form, you simply get sent back to the form page with no errors being shown? The reason you are being sent back to the form is because geeMVC has validated your data and knows that both fields are required. And because you specified ```onError="account/form"``` in your _@Request_ annotation, geeMVC knows where to go when a validation error occurs. OK, but why are we not seeing validation errors? This is simply because we are not using geeMVC taglibs for creating our form yet. If we were, geeMVC would automatically display the errors for you. We'll improve on that next.

This is how our JSP form page looks like with taglibs:
```jsp
<%@ taglib uri="http://geetools.com/jsp/geemvc/form" prefix="f" %>

<h3>Please enter your username and password:</h3>

<!-- Simple form with 2 fields. -->
<f:form action="/accounts/add">
	<!-- geeMVC will automatically populate these for you in the form bean. -->
	<f:text name="accountForm.username" label="Username" />
	<f:password name="accountForm.password" label="Password" />
	<input type="submit" value="Send form!" />
</f:form>
```

This will not only show our error messages, but also create the general HTML markup, including labels. If we had not passed our labels manually here, geeMVC would look for them in the corresponding _message.properties_ - but more on that later in the [i18n section](https://github.com/commerceboard/geeMVC-Java-MVC-Framework/wiki/Internationalization-(i18n)).

The result should now look something like this after leaving the fields blank again:

![JSP with taglibs](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/account-form-with-taglibs.png)

If we had entered incorrect values instead of leaving the fields blank, geeMVC would automatically re-populate them. The password field of course is exempt from this for security reasons. See below:

![Re-populated form fields after validation error](https://raw.githubusercontent.com/commerceboard/geemvc/master/extras/wiki/img/account-form-with-taglibs-and-data.png)

The form is still not very pretty but this is easy to change with CSS as the generated HTML markup makes this very straightforward - we'll come to this later however in the section "[Creating a Standard Reusable Layout for your Website](https://github.com/commerceboard/geemvc/wiki/Creating-a-Standard-Reusable-Layout-for-your-Website)". Notice how geeMVC generates CSS classes and element-ids for you to simplify working with CSS and JavasScript. Of course all classes and ids can be overriden by specifying them in the taglibs.

```html
<!-- HTML snippet generated by geeMVC taglibs. -->
<h3>Please enter your username and password:</h3>

<!-- Simple form with 2 fields. -->
<form id="el-create-account" name="create_account"
	action="/accounts/add">

	<!-- geeMVC will automatically populate these for you in the form bean. -->
	<fieldset id="fs-el-account-form-username" class="form-field has-error">
		<label for="el-account-form-username">Username</label>
		<div>
			<input id="el-account-form-username" name="accountForm.username"
				value="abc" class="form-el" type="text" /><small class="error">
				Please ensure that Username has a minimum length of 8.</small>
		</div>
	</fieldset>

	<fieldset id="fs-el-account-form-password" class="form-field has-error">
		<label for="el-account-form-password">Password</label>
		<div>
			<input id="el-account-form-password" name="accountForm.password"
				class="form-el" type="password" value="" /><small class="error">
				Please ensure that Password has a minimum length of 8.</small>
		</div>
	</fieldset>

	<input type="submit" value="Send form!" />
</form>
```
**&#x2912;** [Back to the top](#validation-methods)

####Using validation annotations directly on request handler parameters.

In this section you will learn how to validate handler method parameters. Although you can use the _@Check_ annotation here too, a recommended practice is to use the javax.validation.constraints annotations. geeMVC comes with an additional annotation with the name _@Required_ as javax.validation.constraints.NotNull is not very useful when parameters are mostly not null anyway. _@Required_ will check for emptiness, rather than not-null. The following javax.validation.constraints annotations are currently supported by geeMVC:

#####javax.validation.contraints annotations

Annotation|Description|Example
---|---|---
@AssertFalse|The value of the parameter must be false.|@AssertFalse boolean isInactive;
@AssertTrue|The value of the parameter must be true.|@AssertTrue boolean isActive;
@DecimalMax|The value of the parameter must be a decimal and lower or equal to the specified element value.|@DecimalMax("1000.00") BigDecimal price;
@DecimalMin|The value of the parameter must be a decimal and greater or equal to the specified element value.|@DecimalMin("10.00") BigDecimal price;
@Future|The value of the parameter must be a date in the future.|@Future Date deliveryDate;
@Max|The value of the parameter must be an integer and lower or equal to the specified element value.|@Max(30) int qty;
@Min|The value of the parameter must be an integer and greater or equal to the specified element value.|@Min(10) int qty;
@NotNull|The value of the parameter must not be null.|@NotNull Long id;
@Null|The value of the parameter must be null.|@Null String mustBeNull;
@Past|The value of the parameter must be a date in the past.|@Past Date birthday;
@Pattern|The value of the parameter must match the provided regular expression.|@Pattern(regexp="[\\\\d]{5}") String zipCode;
@Size|Checks that a String, Collection or Map has a minimum and/or maximum length of the specified value.|@Size(min=2, max=30) String forename;
@Required|Additional annotation that checks for a none-empty value.|@Required String username;

#####Example
Let's start again by creating a concrete example. First we will add a new handler method to our AccountController:

```java
    @Request("view")
    public View viewAccount(@Required @Param Long id, Errors errors, Notices notices) {
        // Add global error.
        if (!errors.isEmpty()) {
            errors.add("Unable to find account for the provided data.");
        } else {
            notices.add("Perfect, your account id is {0}!", id);
        }

        AccountBean account = null;

        // If an id exists we'll pretend to get an account object from the database.
        if (id != null) {
            account = new AccountBean();
            account.setId(id);
            account.setForename("Tom");
            account.setSurname("Smith");
            account.setUsername("tom.smith");
        }

        // Finally we'll bind the account object to the view.
        return Views.forward("account/view")
                .bind("account", account);
    }
```

In this case we are not forwarding to an error page or back to a form, but instead add a message to the Errors object. If no validation errors exist, we simply add a success message to our Notices object and create an Account bean that we bind to our view.

_/WEB-INF/jsp/pages/account/view.jsp_
```jsp
<!-- Useful JSTL taglibs. -->
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/fmt" prefix="fmt"%>
<!-- geeMVC taglibs. -->
<%@ taglib uri="http://geetools.com/jsp/geemvc/form" prefix="f"%>
<%@ taglib uri="http://geetools.com/jsp/geemvc/html" prefix="h"%>

<h1>Your Account Details</h1>

<f:haserrors>
	<f:errors />
</f:haserrors>

<f:hasnotices>
	<f:notices />
</f:hasnotices>

<br />
<br />

<c:if test="${not empty account}">
	Welcome ${account.forename} ${account.surname}, your username is ${account.username}.
</c:if>
```

We have included two JSTL taglibs, which come in very handy for formatting and interacting with our objects. Once done, restart the servlet container and enter ```http://localhost:8080/accounts/view/``` into your browser. As expected, you should now see an error message:

![Account view page with validation error](https://raw.githubusercontent.com/commerceboard/geeMVC-Java-MVC-Framework/master/extras/wiki/img/view-account-with-error.png)

If you add the missing id parameter to the URI (```http://localhost:8080/accounts/view/?id=123```), you will see the correct output:

![Account view page without validation error](https://raw.githubusercontent.com/commerceboard/geeMVC-Java-MVC-Framework/master/extras/wiki/img/view-account-without-error.png)

**&#x2912;** [Back to the top](#validation-methods)

####Using validation annotations directly on bean properties.
When you are using form beans it makes sense to add your validation rules directly on the fields or properties. In this section we will improve our form bean by adding some validation rules. In the following example we will begin by extending our _createAccount()_ handler method. If we want geeMVC to ensure the validity of our bean, we must tell it to do so with the @Valid annotation. 

```java
    // We have added the @Valid annotation to the form bean.
    @Request(path = "add", onError = "account/form")
    public String createAccount(@Valid AccountForm accountForm) {

        // Form bean is processed and saved to database ...

        return "forward: account/success";
    }
```

Now we'll add some validation rules to our bean.

```java
public class AccountForm implements Serializable {
    private static final long serialVersionUID = 1883126717314828072L;

    protected String username = null;
    protected String password = null;
    protected String forename = null;
    protected String surname = null;
    
    @Required
    @Pattern(regexp = "^\\S+@\\S+$")
    @On("/add")
    protected String email = null;

    @Min(18)
    @On("/add")
    protected int age;

    // ...
```

Notice that we are also telling geeMVC _when_ to validate using the _@On_ annotation. Alternatively, you could replace the 3 annotations above the email field with just 1 _@Check_ annotation.

Our HTML form does not have the new fields yet, so let's add them now:

```jsp
<%@ taglib uri="http://geetools.com/jsp/geemvc/form" prefix="f" %>

<h3>Please enter your username and password:</h3>

<!-- Simple form with 2 fields. -->
<f:form action="/accounts/add">

	<!-- geeMVC will automatically populate these for you in the form bean. -->
	<f:text name="accountForm.username" label="Username" />
	<f:password name="accountForm.password" label="Password" />
	<f:text name="accountForm.age" label="Age" />
	<f:text name="accountForm.email" label="Email" />
	<input type="submit" value="Send form!" />
</f:form>
```
Again, you can check the result by running ```mvn jetty:run``` and then opening up ```http://localhost:8080/accounts/form``` in your browser.

![Form bean validation](https://raw.githubusercontent.com/commerceboard/geeMVC-Java-MVC-Framework/master/extras/wiki/img/account-form-bean-validation.png)

**&#x2912;** [Back to the top](#validation-methods)

####Using a custom validator to check bean

Sometimes you need more flexibility to cover complex validation rules. geeMVC gives you complete freedom by letting you create custom validators. Let's dive straight into an example.

We will be making a couple of changes to our existing update handler to turn it into a working i18n example. Then we'll create the actual custom validator for our bean. First let's get acquainted with the _@CheckBean_ annotation that we will need.

#####@CheckBean
|Element|Type|Default|Description|Example|
|---|---|---|---|---|
|value|java.lang.Class|Object.class|The bean type to be validated. Must be set when the type element is empty.|AccountBean.class|
|type|java.lang.Class|Object.class|The bean type to be validated. Must be set when the value element is empty.|AccountForm.class|
|on|java.lang.String[]|Empty array|Array of paths to validate|POST /update/{id}, /accounts/update/{id}, /accounts/add|
|weight|int|0|Defines the importance of the validator. The validator with the highest weight is used if more than one validator is found for the specified type and path.|10|

#####The Validator
Your custom validator must comply with two things:

1. Your custom validator must be annotated with _@CheckBean_.
2. You must implement the _Validator_ interface.

The rest is fairly simple. If you want geeMVC to forward to an error page or back to the form in case of validation errors, you must either return a _View_ here, add the onError element to your _@Request_ annotation or handle the error in your request handler itself.

Notice how we are adding i18n message keys here (e.g. "account.error.forename.empty") instead of plain text. We'll come to  that once we have covered the validation part.

```java
package com.example;

@CheckBean(type = AccountBean.class, on = "POST /update/{id}")
public class AccountValidator implements Validator {

    @Override
    public Object validate(RequestHandler requestHandler, ValidationContext validationCtx, Errors e) {
        // Here we are retrieving the bean that geeMVC has already populated.
        AccountBean account = (AccountBean) validationCtx.typedValues().get("account");

        // Now we check the values of our bean and add our own custom error message.
        // Error messages are located in src/main/resources/locale/messages.properties.
        if (account.getForename() == null || account.getForename().length() < 3) {
            e.add("account.forename", "account.error.forename.empty", account.getForename());
        }

        if (account.getSurname() == null || account.getSurname().length() < 3) {
            // It is important that we add the field name if we want the error to appear directly by the form-field.
            e.add("account.surname", "account.error.surname.empty", account.getSurname());
        }

        // If errors were found we return the user back to the form page.
        return e.isEmpty() ? null : "forward: account/update-form";
    }
}
```

As in the previous example, we need to tell geeMVC to validate our bean using the _@Valid_ annotation in the handler method signature. Note that we also need to remove the _@Data_ attribute for now as we have not set up JPA yet, which would lead to geeMVC not being able to find the JPA EntityManager. Below is our new _showUpdateForm()_ request handler and the altered version of our _updateAccount()_.

#####AccountController

```java
    @Request("update-form/{id}")
    public View showUpdateForm(@PathParam Long id, AccountBean accountBean) {
        // We'll pretend that the data has come from the database.
        accountBean.setId(id);
        accountBean.setForename("Marc");
        accountBean.setSurname("Check");

        // Forward to the view and bind the account-bean to it.
        return Views.forward("account/update-form")
                .bind("account", accountBean);
    }

    @Request(path = "update/{id}", method = HttpMethod.POST)
    public View updateAccount(@PathParam Long id, @Valid AccountBean account) {

        // Account bean is processed and saved to database ...

        // Forward to the view and bind the updated account-bean to it.
        return Views.forward("account/update-success")
                .bind("account", account);
    }
```

Next we will need to create our JSP pages so that we have a working example:

#####/WEB-INF/jsp/pages/account/update-form.jsp
```jsp
<%@ taglib uri="http://geetools.com/jsp/geemvc/form" prefix="f" %>
<%@ taglib uri="http://geetools.com/jsp/geemvc/html" prefix="h" %>

<!-- Title will be retrieved from locale/messages.properties. -->
<h3><h:message key="accountform.update.title" /></h3>

<f:form action="/accounts/update/${account.id}" method="post">

	<!-- Labels and error messages will be retrieved from locale/messages.properties. -->
	<f:hidden name="account.id" />
	<f:text name="account.forename" />
	<f:text name="account.surname" />
	<f:button name="accountform-button"><h:message key="accountform.button" /></f:button>
</f:form>
```

#####/WEB-INF/jsp/pages/account/update-success.jsp
```jsp
<!-- geeMVC taglibs. -->
<%@ taglib uri="http://geetools.com/jsp/geemvc/html" prefix="h"%>

<!-- Title will be retrieved from locale/messages.properties. -->
<h1><h:message key="account.success.title" /></h1>

<!-- Text will be retrieved from locale/messages.properties. -->
<p><h:message key="account.success.message" p1="${account.forename}" p2="${account.surname}" /></p>
```

In our previous examples we would now have a working example, but in this case we added i18n messages. Let's quickly create these so that we can start viewing our work in the browser.

##### src/main/resources/locale/messages.properties
```properties
# Update form header.
accountform.update.title=Please provide your full name:

# Field labels.
accountform.button=Send form!
account.forename=Forename
account.surname=Surname

# Success messages.
account.success.title=Success!
account.success.message=You successfully updated the name to {0} {1}!

# Error messages.
account.error.forename.empty=Please provide your forename. It must be at least 3 characters long.
account.error.surname.empty=Please provide your surname. It must be at least 3 characters long.
```

##### src/main/resources/locale/messages_de.properties
```properties
# Update form header.
accountform.update.title=Bitte geben Sie Ihren vollen Namen ein:

# Field labels.
accountform.button=Formular abschicken!
account.forename=Vorname
account.surname=Nachname

# Success messages.
account.success.title=Erfolg!
account.success.message=Sie haben erfolgreich den Namen zu {0} {1} verändert!

# Error messages.
account.error.forename.empty=Bitte geben Sie Ihren Vornamen ein. Er muss mindestens 3 Zeichen lang sein.
account.error.surname.empty=Bitte geben Sie Ihren Nachnamen ein. Er muss mindestens 3 Zeichen lang sein.
```

As you can see we have created an English and a German version of our properties file. When you switch the "Accept-Language" header in your browser you should see different text being displayed. We used the Chrome extension [quick language switcher](https://chrome.google.com/webstore/detail/quick-language-switcher/pmjbhfmaphnpbehdanbjphdcniaelfie) here to keep it nice and simple. If you want to try it for yourself, just execute ```mvn clean jetty:run``` and open up ```http://localhost:8080/accounts/update-form/123``` in your browser. You will hopefully see something like this after sending off the form with incorrect data:

#####Accept-Language: en
![Page with i18n messages in English](https://raw.githubusercontent.com/commerceboard/geeMVC-Java-MVC-Framework/master/extras/wiki/img/account-update-form-en.png)

#####Accept-Language: de
![Page with i18n messages in German](https://raw.githubusercontent.com/commerceboard/geeMVC-Java-MVC-Framework/master/extras/wiki/img/account-update-form-de.png)

**&#x2912;** [Back to the top](#validation-methods)
