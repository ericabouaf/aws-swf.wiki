
## swf-decider

Start a decider-poller for AWS SWF.

Usage: swf-decider


    Options:
      -f, --file      file to execute in a node spawed process  [default: "/Users/neyric/git/aws-swf/cli/decider-worker.js"]
      -d, --domain    SWF domain                                [default: "aws-swf-test-domain"]
      -t, --tasklist  tasklist                                  [default: "aws-swf-tasklist"]
      -i, --identity  identity of the poller                    [default: "Decider-new-host-4.home-95630"]
      -h, --help      show this help                          
      -c, --fetchcodefile  js file which exports the fetch_code method  [default: "/Users/neyric/git/aws-swf/cli/fetch_code_file.js"]
      --accessKeyId        AWS accessKeyId                            
      --secretAccessKey    AWS secretAccessKey                        


Examples :

      # Start an decider poller for all workflow modules in the working directory
      $ cd examples/workflows
      $ swf-decider
      
      # Same thing but on a different domain & taskList
      $ cd examples/workflows
      $ swf-decider -t my-decider-taskList -d my-domain-name

### How it works

What does swf-decider do :

 * Creates a *Decider*, which polls SWF for new decision tasks
 * For each new decision task received, spawns a node process (specified by -f), passing the decision task as an argument in JSON.
 * The default process file (decider-worker.js), will use the 'fetchcodefile' to retreive the code for the decider. (by default, it looks for a node.js module in the current working directory with the same name as the workflow) and call *workflow(decisionTask)*
 * When the spawed process exits, polls for new decision tasks


Advantages of spawning the decider in a new process :

 * When a decider crashes, the poller still continues to poll for new decision tasks
 * In development mode, you don't need to restart the poller to change the decider


### Writing deciders

Here is a list of API methods available on the *decisionTask* passed to the workflow module :


Query the state of the workflow :

 * just_started : true if no activity has been scheduled yet (workflow just started)
 * completed('step1') : returns true if the activityId 'step1' is completed
 * scheduled('step2') : returns true if the activityId 'step2' has been scheduled (event if it's completed, failed, timedout, ...)
 
Respond some decisions :

 * schedule('step1', { activityType: 'hello-activity' }) : schedule a new activity task. 'step1' will be used as the activityId. The second parameter can contain any SWF property (timeouts, tasklists, etc...)
 * waiting_for('step1','step2') : respond no decision, but assert that step1 and step2 can eventually finish. If not, throws an exception, which will result in a FailWorkflowExecution.


Get the data :

 * workflow_input() : returns the string passed as "input" at workflow start
 * results('step1') : returns the result value of activity 'step1'

End workflow executions :

 * stop("finished !") : stops the workflow execution (CompleteWorkflowExecution)
 * fail("reason of failure") : stops the workflow execution (FailWorkflowExecution)
