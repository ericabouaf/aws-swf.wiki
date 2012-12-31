## swf-register

Register a new activity-type, workflow or domain on AWS SWF.

Usage: swf-register -k resource-kind resource-name

    Options:
      -k, --kind     Kind of resource to register. "activity", "workflow", or "domain"  [default: "activity"]
      -d, --domain   SWF domain of the activity-type or workflow to register            [default: "aws-swf-test-domain"]
      -v, --version  version of the activity-type or workflow to register               [default: "1.0"]
      -h, --help     show this help                                                   


Examples :

    # Register all workflows and activities in the working directory
    $ swf-register
    
    # Register a new domain
    $ swf-register -k domain my-domain-name
    
    # Register a new activity
    $ swf-register -k activity -d my-domain-name -v 2.0
    
    # Register a new workflow
    $ swf-register -k workflow -d my-domain-name -v 1.0

