In the [previous section](https://github.com/commerceboard/geemvc/wiki/Mapping-Requests-to-your-Controller) we had a look at how we can map our handler to a request. Now we want to be able to pass parameters to the handler method. Almost any part of the request can be passed in to it. These include path parameters, query parameters, headers, cookies and session values. If these are not enough for you, you can also just add the raw request parameter map or the HttpServletRequest object itself to your method signature. geeMVC will automatically make them available for you.

The following parameters come out of the box, although it is easily possible to define your own parameter annotations:

Parameter Annotation | Description
--- | ---
[@PathParam](#pathparam-annotation) | Makes a path parameter available to the handler method.
[@Param](#param-annotation-for-retrieving-query-string-parameters) | Makes a query string parameter available to the handler method.
[@Cookie](#cookie-annotation) | Makes a cookie value available to the handler method.
@Session | Makes a session attribute available to the handler method.
@Header | Makes a header value available to the handler method.

#####@PathParam Annotation

Sometimes paths themselves can contain useful information, like the id of an object that we want to retrieve. In the following example we have included the id _12345_ in our path, which could be our productId. With the @PathParam we can now retrieve this id and make our service call to the backend to fetch the requested object.

```java
@Controller
@Request("/products")
public class ProductController {

    // Maps to /products/view/12345.
    // If the parameter name "Long id" is the same as "{id}" 
    // there is no need to specify a name in @PathParam.
    @Request("/view/{id}")
    public View view(@PathParam Long id) {
        // Fetch the product from some service or repository.
        Product product = products.havingId(id);

        // Forward to the view page and make the product 
        // object available to the JSP or template.
        return Views.forward("product/view")
            .bind("product", product);
    }

    // Maps to /products/another-view/12345.
    // If the parameter name "Long anotherId" does not match "{id}"
    // you must specify the name in your @PathParm annotation.
    @Request("/another-view/{id}")
    public View anotherView(@PathParam("id") Long anotherId) {
        // Fetch the product from some service or repository.
        Product product = products.havingId(anotherId);

        return Views.forward("product/view")
            .bind("product", product);
    }
}
```

#####@PathParam with Regular Expressions

When a static parameter mapping is not sufficient you can add more flexibility with regular expressions. Check the following example to see how. The parameter here is made up of two parts. The left part is the name of the parameter and on the right we have the actual regular expression.

```java
@Controller
@Request("/products")
public class ProductController {

    // Maps to /products/view/some-sef-url-12345.
    // The following regular expression extracts the id from the end of the URI,
    // which then gets passed to the method with the @PathParam annotation.
    @Request("/view/{id:^.+\\-[\\d]+$}")
    public View view(@PathParam Long id) {
        // Fetch the product from some service or repository.
        Product product = products.havingId(id);

        // Forward to the view page and make the product 
        // object available to the JSP or template.
        return Views.forward("product/view")
            .bind("product", product);
    }
}
```

#####@Param Annotation for Retrieving Query String Parameters

Quite often you will be dealing with query string parameters, e.g. /my-uri/**?my-param=someValue&another-param=anotherValue**. geeMVC also makes it very easy to retrieve these. Simply use @Param instead of @PathParam and specify the name of the parameter that you want.

```java
@Controller
@Request("/products")
public class ProductController {

    // Maps to /products/list?page=3&limit=25.
    // Retrieve both query string parameters by using the @Param annotation. 
    @Request("/list")
    public View view(@Param Integer page, @Param Integer limit) {
        // Fetch the list of products from some service or repository.
        List<Product> products = products.all(page, limit);

        // Forward to the list page and make the product 
        // objects available to the JSP or template.
        return Views.forward("product/list")
            .bind("products", products);
    }
}
```

#####@Cookie Annotation

Retrieving cookie values is just as trivial. All you need is the @Cookie annotation. Setting cookies is also very straightforward, but requires some extra code. First you will need to add the _HttpServletResponse_ object to your method-signature, which geeMVC will then automatically inject for you. You can then use the _HttpServletResponse_ object for setting your cookie.

```java
@Controller
@Request("/products")
public class ProductController {
    protected static final int DEFAULT_LIMIT = 25;
    protected static final String DEFAULT_SORT_BY = "price asc";

    // Maps to /products/update-limit-and-sort.
    // Updates the cookie values when the user changes either limit or sort value.
    @Request("update-limit-and-sort")
    public String updateLimitAndSortBy(@Param Integer limit, @Param String sort, HttpServletResponse response) {
        // Update the "limit" cookie value.
        if (limit != null)
            response.addCookie(new javax.servlet.http.Cookie("limit", String.valueOf(limit)));

        // Update the "sort" cookie value.
        if (sort != null)
            response.addCookie(new javax.servlet.http.Cookie("sort", sort));

        // Fetch the list of products from some service or repository.
        List<Product> products = products.all(limit, sort);

        // Forward to the list page and make the product
        // objects available to the JSP or template.
        return Views.forward("product/list").bind("products", products);
    }

    // Maps to /products/list.
    // Uses the cookie limit and sort values if they exist,
    // otherwise falls back to default values.
    @Request("list")
    public String list(@Cookie("limit") Integer limit, @Cookie("sort") String sortBy) {
        // Fetch the list of products from some service or repository.
        List<Product> products = products.all(limit == null ? DEFAULT_LIMIT : limit, sortBy == null ? DEFAULT_SORT_BY : sortBy);

        // Forward to the list page and make the product
        // objects available to the JSP or template.
        return Views.forward("product/list").bind("products", products);
    }
}
```
