This package is designed to deliver some benefits to the end user, not to be just another HTTP client. They are all listed below.

## Correct use of HttpClient

HttpClient is supposed to be reused across your code, that's why it provides a 
`BaseAddress`, a default `Timeout`, a `DefaultRequestHeaders`, etc.
Still most people use it incorrectly, with `using` block that triggers a Dispose()
at the end. That may be responsible for socket exhaustion in your production server.

This one makes HttpClient static and you can't touch it.

#### It honors DNS changes

When making HttpClient static it's very likely it will not close active connections 
on constant load servers. By constant load I mean that at least once in a minute there's
a request arriving in you app. The idle timeout is usually greater than that, what
makes that time short enough to consider as active a previous established connection.
(_Creating a new connection is an expensive process, though connections should be reused._)

You may be asking: What's the problem with that?  
The problem is that if the connection is never closed, DNS changes are not honoured.
If a service you're consuming changes it's IP address, you are not told about that.
It's "your" job to lookup the new IP address, they gave you a name for that.

In order to solve this, we changed the default connection lease timeout of HttpClient 
(original is infinite). That forces a connection to close after some time.
No requests are lost, it's ok.

## Register as Singleton

Because it makes sense. But, you can register as you want and it will work as expected. Any instance will use the same HttpClient.

## Dispose() not implemented

One could want to call Dispose() on HttpService to "force" the release of resources as soon as possible. If HttpClient was disposed on this call, a subsequent use of the class would throw an exception.`IDisposable` was not implemented on purpose in order to discourage its use.  

However, the major motivation is when class lifecycle is managed by a DI container and set to scoped. In this case, the `Dispose()` would be called implicitly by some DI frameworks, that would lead to this wrong behavior and goes against the goal of what this package tries to solve.

## Interface to mock

This could be a static class. There's no need to have a contract.
It's only one implementation that differs from all others available out there.
But many mock frameworks don't allow you to mock a static class o a static method.
That's why we provide you an interface. Now you can unit test your service agents.