The following might be seen using the version specifics describe in this repo during the `Action: 'verify'` section:  

```
...
...
  File "/home/tony/venv/ansible-molecule-demo/lib/python2.7/site-packages/_pytest/stepwise.py", line 102, in pytest_sessionfinish
    self.config.cache.set("cache/stepwise", [])
AttributeError: 'Config' object has no attribute 'cache'
```

Refer to the following links for more information:  
['Config' object has no attribute 'cache'](https://github.com/ansible/molecule/issues/1566)  
[Possible bug with the 3.10.0 release](https://github.com/pytest-dev/pytest/issues/4304)  

To workaround this issue I created a `molecule/default/pytest.ini` file with the following content:  
```
[pytest]
addopts = -p no:cacheprovider -p no:stepwise
```