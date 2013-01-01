Most of the activities expect parameters to be passed in JSON format

### 1. Create the package.json

 * name of the activity type
 * main: worker module

+ add dependencies

 * "private": true, because those packages are not meant to be published...

### 2. create the worker module

````javascript
exports.worker = function(task, config) {
   
   var input_parameters = task.config.input; // or JSON.parse(task.config.input)
   
   var result = f(input_parameters); // might be asynchronous
   
   // Send the response to AWS SWF
   task.respondCompleted(result, function(err) {
      if(err) { console.error(err); return; }
      console.log("echo: respondComplete");
   });
   
};
````

### 3. Config files (optional)

Write config files into config.js.

They should contains private stuff: credentials, passwords, oauth token, etc...


### 4. Write a test (optional)

Usually test.js


### 5. Test on SWF

* create a decider which will just perform your task
* run a swf-activity worker
* run a swf-decider
* start your workflow
