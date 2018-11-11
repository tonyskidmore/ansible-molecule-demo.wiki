If the debug output shows the following `msg` output:  

```
     },
        "msg": "Aborting, target uses selinux but python bindings (libselinux-python) aren't installed!"
    }

```
This is cause by the fact that the selinux libraries are not available in the virtualenv.  Refer to [Can't run a basic test](https://github.com/ansible/molecule/issues/1209) for more details on this issue.  

But basically run the following commands after activating the virtualenv:  
```
cp -r /usr/lib64/python2.7/site-packages/selinux $VIRTUAL_ENV/lib/python2.7/site-packages
```