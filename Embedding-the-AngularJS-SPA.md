# Overview

This is kind of a complicated topic. There are really two completely separate topics here: the SPA development files and the tool chain used to compile the index.html, app.js and app.css files that actually comprise the SPA application.

## The SPA Development Environment

Everything under the 'src' directory at the top-level of the project is related to the implementation of the Single Page Application (SPA).

I'm not going to describe everything under here at this point except to say a couple of things:

* All scripting is done using coffeescript. There are legacy reasons for this. At some point I would love to convert all this to ES6 Javascript. The tool chain will compile the coffescript into Javascript and build up the app.js file.
* All HTML is written as HTML and compiled into templates using the tool chain.
* All the CSS is written as scss (Sass) and compiled into css using the tool chain.

In general, if you are familiar with AngularJS, you can figure this stuff out.

## Bower Components

The template application uses some third party tools (bootstrap, angular, etc) and uses bower to pull them down.

The tool chain understands how to pull these components into the necessary app.js/app.css files. (See the tool chain description, below).

## The SPA Tool Chain

The tool chain was developed using gulp, which you must npm install into your global area.

All gulp tasks are provided in the gulpfile.js directory in the root directory of the project.

A key file in the gulpfile.js directory is 'config.json'. This file defines which vendor files should be pulled into the app.js/app.css files respectively. This is how the bower components and some of the Javascript files in the src directory are specified to be processed.

The results of the tool chain compilation will be linked or copied into the public directory in the root of the project.

To compile up the resources into the SPA:

    gulp

During development it is convenient to have gulp compile the resources whenever a file changes:

    gulp watch

When you're ready to push your application to production, you can use:

    gulp prod

This will copy, rather than link, the compiled files into the public directory.

## Telling Express to Present the SPA

After initially creating the express project, remove the views/index.ejs file. 

Then make sure that express application app.js file specifies that static files will be delivered from the public directory (the generator has it that way by default).

    app.use(express.static(path.join(__dirname, 'public')));

