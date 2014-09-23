Rescu provides support for [Basic HTTP Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication). If the server you are connecting to with rescu requires Basic Authentication, here's what you need to do.

###  Add an extra parameter to all methods that implement the API calls that require Basic Authentication:

     `@HeaderParam("Authorization") BasicAuthCredentials basicAuth`

The name of the parameter doesn't matter, but it must be annotated with `@HeaderParam("Authorization")`.

### Provide this parameter when calling the method:

    `new BasicAuthCredentials("username", "password")`

That's all. See [ExampleService](/mmazi/rescu/blob/develop/src/test/java/si/mazi/rescu/ExampleService.java#L62) and [the test](/mmazi/rescu/blob/develop/src/test/java/si/mazi/rescu/RestInvocationHandlerTest.java#L86) for an example with some more context.