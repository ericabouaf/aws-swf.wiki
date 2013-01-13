Although aws-swf can be installed with npm, it is recommanded to clone the git repository to have access to the activities/ and examples/ directories :

````sh
$ git clone git://github.com/neyric/aws-swf.git
$ cd aws-swf
$ [sudo] npm link
````

If you want to install aws-swf with the node package manager :

````sh
$ [sudo] npm install -g aws-swf
````

The -g option should make the [swf-* commands](https://github.com/neyric/aws-swf/wiki/Command-Line-Tools) available from your shell.

It is then recommended to call the [swf-set-credentials](https://github.com/neyric/aws-swf/wiki/swf-set-credentials-command) command, which will ask you for your AWS credentials, and store them in a config file.
Those credentials will then be used by all others swf-* commands.

````sh
$ [sudo] swf-set-credentials
````

If you don't call set your credentials, you will have to call the commands with the credentials passed as options :


````sh
$ swf-register --accessKeyId "... your accessKeyId ..." --secretAccessKey "... your secret key id..." ...
````


## Install activities dependencies

Each activity must provide a package.json file (standard node.js module).

This file usually contains dependencies to other npm packages. You will need to install those dependencies before using the activity.

    $ cd activities/soap
    $ npm install


TODO: we should provide a script to install npm dependencies recursively in all sub-folders


## Activity configuration

Some activities will require to configure credentials to work properly.

The activity needs configuration if a config.example.js file exist in their directory.

In this case, copy config.example.js to config.js, and edit it with your credentials.