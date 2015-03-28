### Refactor init() and make start.js.

Export init() from ./lib/index.js and make ./start.js to invoke the init(). <br/>
Configure package.json to execute the start.js script.<br/>
start.js should invoke init() to use port 8000 and a callback that outputs <br/>
the server details to console when started. <br/>
This file is not covered in tests.

In respect to init():<br/>
  The method should accept a port and a callback. <br/>
  The callback should execute if there are errors or not.<br/>
  The callback will always have two parameters passed to it:<br/>
    1. err<br/>
    2. server.

### Error Handling and the callback().
Different scripts are going to execute the init().  <br/>
In this assignment start.js and test scripts are going to use/consume it. <br/>

So, if there is an error when executing the init() different scripts <br/>
may handle the error in different ways.  This is why we pass the error state back up
the callback chain. In other words, we pass error state as a parameter to the callback().    
    
When writing error handling code either you pass the error up the call back chain
or just make the application shutdown. Passing errors up the callback chain makes 
your errors "throw safe" and does not asplode the person's application when your module 
does not work. 

This is important when writing plugins that other people will use.  <br/>
Imagine that you are using a plugin developed by someone else and it throws an error
and shuts your whole application down because it failed when you called it.  If it just 
passed the error state back up the callback() chain to you, then you could decide if you want
to shut the application down or not etc. ect.....

Above observation was based on discussion with @TheAlphaNerd for this assignment.

### server object and the callback().
The callback() in the init() also receives a server object as the second parameter. 
This is important because it allows tests to stop and restart the server.