The **Java 8 MVC Framework** geeMVC also lets you bind beans to your handler method, which is particularly useful when working with forms. geeMVC will also populate and validate the beans for you if the appropriate request parameters and validation annotations exist.

Notice how in the following example we have not annotated the parameter _AccountForm accountForm_. geeMVC will recognize automatically that the object is a bean and instantiate it for you. If request parameters exist with the name _beanName.propertyName_, geeMVC will also populate the bean values for you. In the following example such a field could be _accountForm.username_.

```java
@Controller
@Request("/accounts")
public class AccountController {

    @Request("form")
    public String showForm() {
        return "forward: account/form.jsp";
    }

    @Request("add")
    public String processForm(AccountForm accountForm) {
        return "forward: success.jsp";
    }
}
```