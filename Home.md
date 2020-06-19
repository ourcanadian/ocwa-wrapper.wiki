# Wrapper
Use a [Wrapper](https://github.com/ourcanadian/ocwa-wrapper/wiki/Wrapper) to interact with the Wiki API

```python
import ocwa

wrapper = ocwa.Wrapper(api_token=None, slack_url=None)
```

# Page
Use a [Page](https://github.com/ourcanadian/ocwa-wrapper/wiki/Page) to interact with components of a wiki page.

```python
page = wrapper.createPage(id, called_attr=SINGLE_ATTRS)
```

# Content
Use a [Content](https://github.com/ourcanadian/ocwa-wrapper/wiki/Content) to interact with components of a page's content.

```python
content = wrapper.createContent(id)
```
