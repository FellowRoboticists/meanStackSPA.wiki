# Overview

A good number of the applications we're currently involved in require asynchronous notifications to the client from the server and the way you do that is with WebSockets.

Of all the things we've configured so far, this one is arguably the most fiddly to configure and get implemented. Since it involves both the client and server side in different ways, it takes a bit of work to get everything set up and organized.

The implementation provided in the meanStackSPA project is pretty much a raw socket.io implementation. I realize there are some modules out there that - in theory - provide a bit more abstraction, they didn't seem to work that well with Express 4, so I stuck with the raw implementation. To be honest, they we use web sockets, we don't get a ton of value from the abstractions, so - well, there you go.

NOTE: The current configuration of the Express server in this project assumes that clients will not be sending web socket messages to the server; communication is only set up for server to client communications. If you need client to server communications, it shouldn't be too difficult to set up the message routes.

# Server Configuration

First things first, install 'socket.io' (see package.json).

Next, you need to configure socket.io with your Express server. Don't be fooled into thinking the configuration would be in the server app.js (although that would be the normal logical place for it). The express configuration is really simple and is actually located in the 'bin/www' file.

Look for the following lines:

    var server = http.createServer(app);
    var io = require('socket.io').listen(server);

    Object.defineProperty(Object.prototype,
                          'socketIO',
                          {
                            set: function() {},
                            get: function() { return io; },
                            configurable: true
                          });

The socket.io server has to be tied to the http server (not the Express app). The bit below it simply registers the variable name 'socketIO' globally so that you can access the server to send messages from anywhere you want without having to require it.

So much for the server side of the configuration.

# AngularJS (Client) Configuration

OK, bear with me. This is one of the fiddly bits. Maybe not so fiddly, but there is certainly a fair amount involved in getting everything tied together.

Pull in the 'angular-socket-io' bower component (see bower.json). When you add a new bower component you have to tell the tool chain about it so that it gets incorporated into the compiled 'app.js'. You do this in the 'gulpfile.js/config.json' file. Finally, you need to inject the module into your application module (it's the 'btford.socket-io' entry in 'src/app-module.coffee').

None of this stuff will work unless you bring in the client-side of socket.io. The way this works is you pull it in from the server (independent of your 'app.js'). (NOTE: I haven't found a better way of doing this yet.) This is accomplished by modifying your 'src/index.html' as follows:

    <script src="/socket.io/socket.io.js"></script>
    <script src="/js/vendor.js"></script>
    <script src="/js/app.js"></script>

If you're wondering, "how does the server resolve this route?", good question. It took me a while to come to grips with this. If you recall when configuring the socket.io server you set it up to listen to the http server. In doing this registration, a route on the http server was attached to serve up the route '/socket.io/socket.io.js'. Indeed, all the messaging goes through the '/socket.io' base route. So there you go.

So far, all we've done is make the AngularJS application aware that this stuff is available. The application won't know what to do with it until you tell it what you want to do.

We'll want to define a service (factory) to make the socket.io stuff usable. In our case, this is located in 'src/common/services/socket.coffee'. The factory returns the socket instance that has an event listener method you can use to register for messages coming from the server and a message emitter to send messages to the server.

We're getting close now. All that's left to do is to register listeners to allow the client to respond to inbound events from the server. In the case of this application, we've registered two listeners for user events (logged out and locked). These provide the example we need for how you register the listeners. This can be found in 'src/usr-run.coffee'. The implementation here is relatively straightforward.

# Does It Work?

Seeing as how this is just an example server, I went ahead and added a test function to verify that the socket.io stuff was actually working. If you bring up the application and log in, you'll notice that there is a 'Message' navigation item at the top of the page. If you click that 'button', it will tell the server (via a standard HTTP POST to send a message to the client application. I have the server responding to this with a message being sent to the 'user:logged_out' listener on the client. There are no visible changes in the application, but if you open up the Javascript console in your browser, you can see messaging indicating that it all worked.

Good luck.