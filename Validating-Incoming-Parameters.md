We have seen how easy it is to bind parameters to our handler method. On numerous occasions you will want to ensure that  incoming parameters are valid. geeMVC offers various possibilities for validating your data. These include:

###Validation Methods

1. [Using the @Check annotation in your request handler.](#using-the-check-annotation-in-your-request-handler)
2. Using validation annotations directly on request handler parameters.
3. Using validation annotations directly on bean properties.
4. Using a custom validator to check bean.

####Using the @Check annotation in your request handler.
