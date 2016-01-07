# Overview

We have a significant requirement to be able to upload files and store them in GridFS. We also need to be able to download those files out of GridFS.

# GridFS

Mongo provides a way of dealing with the storage of large files in an efficient way. The challenge is to access the GridFS API using mongoose. Fortunately, we found the 'gridfs-stream' package which provides a streaming interface to GridFS. This means we won't need to do a lot of file IO in our controllers. This library talks very nicely with mongoose. We are able to leverage the mongoose connection, which was somewhat of a problem in the Sails environment.

I put together a service (services/grid.js) that encapsulates four major feature requirements:

1. Given a file on the filesystem, stream it into GridFS
2. Remove the file from GridFS
3. Stream a file out of GridFS onto the file system
4. Stream a file out of GridFS into a buffer to download

So far, these things have done everything I could ask of them.

# File Uploads

There are two sides to this feature (as usual): Client and Server side.

## Client Side 

We are using the Angular File Uploader bower package to provide the uploading service. (See bower.json and gulpfile.js/config.json.

You can see how this is used in the application under 'src/document/add'. The Angular File Uploader provides support for multiple files to be uploaded at once.

## Server Side

To deal with file uploads, we needed to use some middleware. In our case, we chose the 'multer' npm package. See the 'routes/documents.js' file to see how multer is being used. In these routes you can see how everything ties together.

# Fixed Issues

The key remaining issue was that when we use an unadorned anchor tag in the HTML to download the file, we aren't getting the Authorization header to be populated. Clearly, the Angular $httpProvider is being bypassed. 

I got some great advice on this one. What we are now doing is a two-phase approach. AngularJS will first make an async (authorized) GET call to retrieve a token from the server that will serve as authentication. Then a subsequent synchronous GET call will be made with the same URL, but a with a query-parameter of token and the token value provided by the previous post.

The token itself is a JWT where the payload is the URL of the resource to be accessed and the expiration time of the token (roughly five minutes). When the GET call receives the request, it verifies that the expiration date is still good and the URL is the same as the GET call. If these things are true, then the download request will be fulfilled. Take a look at the routes/documents.js file for the route actions and service/authentication.js for the middleware support and JWT creation for this use-case.

Thanks Brian for providing an AngularJS directive (fileDownload.js) to make the client-side operational.