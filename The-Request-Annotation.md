With the [@Controller annotation](https://github.com/commerceboard/geemvc/wiki/The-Controller-Annotation) we told geeMVC that our bean can handle an incoming request. Now we need to inform the framework _when_ the controller is reponsible - i.e. for which URI - and which method to call that can handle the incoming request.

### The @Request Annotation

Element | Type | Required | Description
--- | --- | --- | ---
value | String[] | N | Tells geeMVC for which URI/path this request handler is responsible. Must contain one or more mapped paths when no other element, specifically the path, has been set.
path | String[] | N | Tells geeMVC for which URI/path this request handler is responsible. Must contain one or more mapped paths when other elements have also been set.
name | String | N | Specifies a unique name that identifies the request handler. The name may then be used in the form tag instead of an action-path.
ignore | String[] | N | Indicates one or more paths where this handler should be ignored.
method | String[] | N | Defines one or more HTTP methods that the request handler supports.
params | String[] | N | Specifies one or more parameters that must be in the current request in order to activate this handler method.
headers | String[] | N | Specifies one or more headers that must be in the current request in order to activate this handler method.
cookies | String[] | N | Specifies one or more cookies that must be in the current request in order to activate this handler method.
handles | String | N | Enables a mapping to be freely defined using Javascript, Groovy or MVEL.
consumes | String[] | N | Determines which incoming content-type this handler can process.
produces | String[] | N | Indicates which content-type is sent to the client.
priority | int | N | If two mappings are so similar that geeMVC cannot decide which one to use, you can specify a priority. geeMVC will use the one with the highest priority.
onError | String | N | Tells geeMVC to which view to forward to in case of a validation error. If not specified, geeMVC will call the handler method, whether there is an error or not.

### Examples

**Mapping the Request on the Controller**

In this example we create a very simple handler that simply processes "/home". For that we only need to specify a path on the class-level and then tell geeMVC which method is able to process the request.

```java
@Controller
@Request("/home")
public class HomeController {

    @Request
    public void view() {

    }
}
```

**Mapping the Request on the Controller and Method**

Often it makes sense to group request handlers together into a single controller. Examples for this could be typical CRUD (create-update-delete) scenarios or where you have few related functionalities like list and view products.

```java
@Controller
@Request("/products")
public class ProductController {

    @Request("view")
    public String view() {
        return "view";
    }

    @Request("list")
    public String list() {
        return "list";
    }

    @Request("delete")
    public String delete() {
        return "delete";
    }
}
```
