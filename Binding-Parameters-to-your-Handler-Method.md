In the [previous section](https://github.com/commerceboard/geemvc/wiki/Mapping-Requests-to-your-Controller) we had a look at how we can map our handler to a request. Now we want to be able to pass parameters to the handler method. Almost any part of the request can be passed in to it. These include path parameters, query parameters, headers, cookies and session values. If these are not enough for you, you can also just add the raw request parameter map or the HttpServletRequest object itself to your method signature. geeMVC will automatically make them available for you.

The following parameters come out of the box, although it is easily possible to define your own parameter annotations:

Parameter Annotation | Description
--- | ---
@PathParam | Path Param ...
@Param | Param ...
@Cookie | Cookie Param ...
@Session | Session Param ...
@Header | Header Param ...

#####@PathParam

In this example we create a very simple handler that simply processes "/home". For that we only need to specify a path on the class-level and then tell geeMVC which method is able to handle the request.

```java
@Controller
@Request("/products")
public class ProductController {

    // Maps to /products/view/12345.
    // If the parameter name "Long id" is the same as "{id}" 
    // there is no need to specify a name in @PathParam.
    @Request("/view/{id}")
    public void view(@PathParam Long id) {

    }

    // Maps to /products/another-view/12345.
    // If the parameter name "Long anotherId" does not match "{id}"
    // you must specify the name in your @PathParm annotation.
    @Request("/another-view/{id}")
    public void anotherView(@PathParam("id") Long anotherId) {

    }
}
```
