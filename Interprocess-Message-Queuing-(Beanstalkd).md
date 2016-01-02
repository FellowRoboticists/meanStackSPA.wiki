# Overview

A number of applications I'm involved with require interprocess message queuing using beanstalkd. This allows us to spread out the work to multiple processors or even multiple machines.

Messages may be placed in a beanstalk tube by any number of sources: the application server itself, cron jobs or other manually run scripts. There may be one or more processes that are listening for messages on one or more tubes: the application server or perhaps dedicated work processors on other machines.

There is a bit of a challenge when working with beanstalk. If you have a beanstalk connection that you are using for listening on one or more tubes, you cannot use the same connection to put messages into the tube. It's kind of a conflict between 'watch'ing a tube and 'use'ing a tube, I guess.

# Beanstalk Support

All the low-level functionality related to beanstalk is located in 'services/queue.js'. We are using the 'fivebeans' NPM package as the beanstalkd driver.

What you'll notice about the queue service is that it support having multiple connections established. For clarity, I use arbitrary connection names to keep track of things.

# Application Server Integration

The meanStackSPA application needs to have two beanstalk connections available: one for listening and one for 'talking' (putting messages in the queue). 

Take a look at the bottom of the 'app.js' file to see how this is implemented. Note that the listener, registers a working on a particular tube. That worker is implemented in 'services/messaging.js'. This worker gets called when a new message appears in the 'messageQueue' tube. It will use WebSockets to let the front-end know about the new message (now shows up as a notification).

In the section on WebSockets, I had added a route for messages (you can click on the 'Message' link on the navigation bar to send a message to the application). I extended that a bit. Take a look at the 'routes/messages.js' file to see how I've modified it to enqueue a message in beanstalk in the 'messageQueue' tube.

# Utility Functionality

When you have a process like beanstalkd that you depend upon, you need to have some utility functions to manage the tubes and clean things up or just look to see activity.

There is a new script under 'scripts' called 'jobstats.js'. Here is the usage for this utility. It doesn't do everything, but it does a lot.

    $ scripts/jobstats.js -h
    
      Usage: jobstats [options]
    
      Options:
    
        -h, --help              output usage information
        -V, --version           output the version number
        --host <host>           Hostname of beanstalk server (default: localhost)
        -p --port <port>        Port number of beanstalk server (default: 11300)
        -c --command <command>  Specify the command to run (default: tubes)
        -t --tube <tube>        The tube to use (default: default)
        -v --verbose            Be verbose when processing
        --priority <priority>   Set the priority of the job to be queued (default: 100)
        --delay <delay>         Number of seconds to delay before making the job ready (default: 0)
        --ttr <ttr>             Maximum number of seconds allocated to run the job (default: 30)
