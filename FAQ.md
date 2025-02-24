FAQ

# When I make an HTTP request with an authorization token I get back Unauthorized and the header is gone

If a request is made to an API and a redirect is applied by the API then the HttpClient removes the authorization header for security before redirecting the request to the redirected URL. To get behind the redirect URL you can set a breakpoint where the request is executed. Then when the response comes back, which is Unauthorized, the `RequestUri` of the request contains the URL on which the Unauthorized was given. Compare this with the URL initially sent and modify it as needed.