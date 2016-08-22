Once your request handler has done all the work, you will want to send a response to the client, e.g. the browser. In most cases you will want to respond in one of the following ways.

1. [Forward to a JSP page or template.](#forward-to-a-jsp-page-or-template)
2. Redirect to another request handler.
3. Convert objects to a particular media type, such as JSON, and return to some JavaScript API.
4. Stream images or files to the client.

geeMVC can deal with all these scenarios for you. When forwarding to a JSP page or template you will often want to bind parameters beforehand to use therein. Alternatively, when redirecting to another page, you may want to pass parameters to it. Ensuring that objects survive a redirect can be tedious or even a challenge in some cases. geeMVC relieves you from the burden of creating unnecessary boiler-plate code to handle this by making use of flash-variables. Flash variables are added to the HTTP session shortly before the redirection takes place and then recovered prior to calling the next request handler. The _flashed_ variables are now ready for use in the current view.

####Forward to a JSP page or template
geeMVC provides two ways for forwarding to a view.

Forward Type | Description | Example
--- | --- | ---
java.lang.String | Simple forward String when there is no need to bind a parameter. | return "forward: account/view";
com.geemvc.view.bean.View | The View bean is used when you need to bind objects to the view. | return Views.forward("account/view")     .bind("account", account);

We'll continue with the account example and add another 2 methods to demonstrate forwarding to a view.

#####Using a Forward String
```java
    @Request("/view/without-binding")
    public String viewAccountWithoutBinding() {
        return "forward: account/view";
    }
```

#####Bind Objects to your View
```java
    @Request("/view/{id}")
    public View viewAccount(@PathParam Long id) {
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