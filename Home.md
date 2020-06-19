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

# Single Attributes List
Choose from the attributes in the [SINGLE_ATTRS](https://github.com/ourcanadian/ocwa-wrapper/wiki/Single-Attributes-List) list, or choose them all by default, when creating a Page or sending a single query.

# Content
Use a [Content](https://github.com/ourcanadian/ocwa-wrapper/wiki/Content) to interact with components of a page's content.

```python
content = wrapper.createContent(id)
```
