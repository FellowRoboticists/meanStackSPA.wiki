Authentication is a necessary evil, but implementing it shouldn't require a pact with the devil.

Since we are developing a single-page application (SPA) that hits a RESTful API, it would be in our best interest to use some sort of stateless authentication mechanism. In particular, we want to stay away from sessions and session cookies. The current fad in authenticating APIs is to use JWT ([JSON Web Token](http://jwt.io/)). This page will be a short introduction into how JWT is implemented in the meanStackSPA project.

As usual, there are two sides to the problem: the server side and the browser side. We'll cover each in a separate section:

## Server side

The server side is the arbiter of authentication, so things will start here. We'll be using a third-party library to simplify the encoding and decoding of the JWT tokens (jsonwebtoken - see package.json).

The first thing to deal with is the creation of the JWT token and passing it to the browser. We do this when we authenticate. So, in our case, take a look at the POST method of 'routes/token.js'. After we've verified the supplied credentials, we make a call to 'authentication.createJWTToken(user, res)'. You can find the implementation of this in 'services/authentication.js'. This function creates a JWT token with a payload of the user id of the user that was authenticated and a random string to use for a CSRF token (additionally, the token is set to expire in 24 hours). The JWT token and the CSRF token are set up as cookies on the response. The name of the CSRF token MUST be 'XSRF-TOKEN' to allow AngularJS to do it's default thing with it.

When the browser needs to make a request to the API, it will read the value of the JWT-TOKEN cookie and place it in the 'Authorization' request header as: 'Bearer <token-string>'. AngularJS will automatically read the value of the XSRF-TOKEN cookie and place it in the 'X-XSRF-TOKEN' request header. I'll explain how this works in the next section.

The server API will be set up to have the appropriate middle-ware attached to the various routes depending on the requirements of the route.

* For unauthenticated routes, no middleware is attached for authentication
* For authenticated routes using GET, two middleware functions will be attached: authentication.processJWTToken and authentication.verifyAuthenticated
* For authenticated routes using POST, PUT or DELETE, three middleware functions will be attached: authentication.processJWTToken, authentication.verifyAuthenticated and authentication.verifyRequest.

The implementation of these middleware functions can be found in 'services/authentication'.

### authentication.verifyRequest

This function performs a couple of tasks. It reads the 'Authorization' request header and extracts the JWT Token. The payload of the token is decoded. The user is loaded from the database using the user ID in the payload and is set as 'current_user' on the request. The CSRF token is pulled from the payload and set as '__csrfToken' on the request.

### authentication.verifyAuthenticated

This function succeeds if the 'current_user' has been set on the request.

### authentication.verifyRequest

This function succeeds if the value of the token in the 'X-XSRF-TOKEN' request header matches the value of the '__csrfToken' set on the request.

---

When it comes time to log out, we take the opportunity to invalidate the cookies set up at login. You can see how this is done in the DELETE method of the '/token' route ('routes/token.js').

That's it for the server side. Not really very complicated.

## Browser side

Despite the fact that we server-side developers tend to think that we always have to do all the work, there is a little effort required on the client-side to make this all work. In particular (as noted above), the client-side must send the 'Authorization' header with every request to the server.

The way this is done is to set up an 'interceptor' on the $httpProvider angular object. An interceptor is a way of providing hooks that will be called by the provider on HTTP requests or responses. In our case, we want each request to have an 'Authorization' header for each outbound request (if we have a JWT-TOKEN cookie).

The intercepter we have developed is located in 'src/auth-interceptor/auth-interceptor-factory.js'. Notice that all it does is to set up the 'Authorization' header using the JWT-TOKEN cookie (as I said).

The interceptor must be registered with the $httpProvider. This is done in 'src/app-config.js'.

And that's it. As I mentioned before, the transfer of the XSRF-TOKEN from the cookie to the X-XSRF-TOKEN request header is handled automatically by AngularJs, so there's nothing additional to do here.