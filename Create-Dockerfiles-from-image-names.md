The below error may occur when running something like `molecule test` after creating a new role with `molecule init`: 

```
--> Scenario: 'default'
--> Action: 'create'

    PLAY [Create] ******************************************************************

    TASK [Log into a Docker registry] **********************************************
    skipping: [localhost] => (item=None)

    TASK [Create Dockerfiles from image names] *************************************
    failed: [localhost] (item=None) => {"censored": "the output has been hidden due to the fact that 'no_log: true' was specified for this result", "changed": false}
    fatal: [localhost]: FAILED! => {"censored": "the output has been hidden due to the fact that 'no_log: true' was specified for this result", "changed": false}

    PLAY RECAP *********************************************************************
    localhost                  : ok=0    changed=0    unreachable=0    failed=1

```

If you get this you can begin troubleshooting by running with the `--debug` parameter (here we are limiting the molecule command to the create section as that is where we are getting the error):  
```
molecule --debug create
```
Some specific errors and solutions observed can be seen below:  
[Aborting, target uses selinux but python bindings (libselinux-python) aren't installed!](https://github.com/tonyskidmore/ansible-molecule-demo/wiki/Aborting,-target-uses-selinux-but-python-bindings-(libselinux-python)-aren't-installed!)