geeMVC will go even further than simple bean population when it:

1. Finds the _@Data_ annotation.
2. Recognizes that the object is a JPA bean.

In the following example we will show you a very simplistic JPA bean so that you get the general idea. Obviously there is a lot more to JPA and geeMVC plays very well with it, but to get a more in-depth understanding of what JPA is and what you can do with it, you may want to check out the tutorial [Understanding JPA, Part 1](http://www.javaworld.com/article/2077817/java-se/understanding-jpa-part-1-the-object-oriented-paradigm-of-data-persistence.html).

### The Controller

In the [previous section](https://github.com/commerceboard/geemvc/wiki/Binding-a-Bean-to-your-Handler-Method) we created the _AccountController_ with the 2 simple methods _showForm()_ and _processForm(AccountForm accountForm)_. Here we showed you how you can directly populate a standard Java bean. That is nice, but what if we wanted to update an existing object? We would need to load the data from the database first. With the _@Data_ annotation geeMVC can take care of this for you - provided that we are dealing with a JPA bean.

geeMVC recognizes a JPA bean by looking for its _@javax.persistence.Entity_ annotation. In order to find the concrete bean however, geeMVC also needs the unique id or primary key property. geeMVC solves this by searching the bean for a field marked with a _@javax.persistence.Id_ annotation. Once found, the name of the bean property is resolved and an attempt is made to find a matching request parameter - which can be a path parameter or a query string parameter. Should everything succeed up to this point, geeMVC will inject the JPA entity manager and load the bean.

If request parameters exist for that bean, i.e. _beanName.propertyName_, these will automatically override the existing bean values. In your controller you will now have the updated bean object and you simply need to tell the _javax.persistence.EntityManager_ to update the database.

```java
package com.example;

@Controller
@Request("/accounts")
public class AccountController {

    @Request("form")
    public String showForm() {
        return "forward: account/form";
    }

    @Request(path = "add")
    public String createAccount(AccountForm accountForm) {

        // Form bean is processed and saved to database ...

        return "forward: account/success";
    }

    @Request(path = "update/{id}")
    public String updateAccount(@Data AccountBean accountBean) {

        // Update the account bean with an injected entity manager ...
        entityManager.merge(accountBean);

        return "forward: account/success";
    }
}
```

### The JPA Entity Bean

The following code shows an example of a JPA entity bean. Note two important things so that geeMVC can automatically find the correct bean:

1. The bean must be annotated with _@javax.persistence.Entity_.
2. The bean must have a field marked with the _@javax.persistence.Id_ annotation.

```java
package com.example;

@Entity
@Table(name = "account")
public class AccountBean implements Serializable {
    private static final long serialVersionUID = 2624141428167987843L;

    @Id
    @GeneratedValue
    protected Long id = null;
    protected String username = null;
    protected String password = null;
    protected String forename = null;
    protected String surname = null;
    protected String email = null;
    protected int age;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getUsername() {
        return username;
    }

    public void setUsername(String username) {
        this.username = username;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getForename() {
        return forename;
    }

    public void setForename(String forename) {
        this.forename = forename;
    }

    public String getSurname() {
        return surname;
    }

    public void setSurname(String surname) {
        this.surname = surname;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

***

Now that we have learnt how to bind parameters to our handler method, lets find out [how we can validate them](https://github.com/commerceboard/geemvc/wiki/Validating-Incoming-Parameters).