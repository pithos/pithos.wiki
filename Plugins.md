TODO: Plugin API

Example:
```python
from pithos.plugin import PithosPlugin

class MyPlugin(PithosPlugin):
    preference = 'enable_myplugin'
    description = 'Does things'

    def on_prepare(self):
        if not test_some_functionality():
            # If this returns an error string on_enable()
            # is never called.
            return 'Functionality not found'

    def on_enable(self):
        print('loaded')
        
    def on_disable(self):
        print('unloaded')
```