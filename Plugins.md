TODO: Plugin API

Example:
```python
from pithos.plugin import PithosPlugin

class MyPlugin(PithosPlugin):
    preference = 'enable_myplugin'
    
    def on_enable(self):
        print('loaded')
        
    def on_disable(self):
        print('unloaded')
```