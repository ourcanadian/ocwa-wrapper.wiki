Instantiate a `Wrapper` ([read here](https://github.com/ourcanadian/ocwa-wrapper/wiki/Wrapper)) in order to create a `Content` object.
```python
import ocwa

wrapper = ocwa.Wrapper(api_token=None, slack_url=None)
page = wrapper.createPage(id, called_attrs=SINGLE_ATTRS)
```
_Note: SINGLE_ATTRS is the variable name for the Single Attributes List._

### Get Methods
| function | description |
| ---------------------- | ------------------ |
| `getContent()` | All content on page as a string |
| `getDescription()` | Subtitle of page |
| `getId()` | Id of page |
| `getPath()` | Relative path from wiki.ourcanadian.ca/en/ |
| `getTitle()` | Title of page |
| `getUrl()` | First string that matches `regex/> (.*)\s/` |