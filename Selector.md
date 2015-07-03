A selector creates [[instances|Instance]].

> Also known as [[Collector|Selector]]

<br>
<br>
<br>

### Example

```python
import pyblish.api as pyblish


@pyblish.log
class MySelector(pyblish.Selector):
    """Documentation goes here"""

    families = ["myFamily"]
    hosts = ["maya"]

    def process(self, context):
        instance = context.create_instance(name='MyInstance')
        instance.set_data('family', value='myFamily')
```
