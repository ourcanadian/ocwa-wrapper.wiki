Instantiate a `Wrapper` ([read here](https://github.com/ourcanadian/ocwa-wrapper/wiki/Wrapper)) in order to create a `Page` object.
```python
import ocwa

wrapper = ocwa.Wrapper(api_token=None, slack_url=None)
page = wrapper.createPage(id, called_attrs=SINGLE_ATTRS)
```
_Note: SINGLE_ATTRS is the variable name for the [Single Attributes List](https://github.com/ourcanadian/ocwa-wrapper/wiki/Single-Attributes-List)._

### Get Methods
| function | returns | description |
| ---------------------- | ------------ | ------------------ |
| `getAuthorId()` | `"authorId"` | Id of last author |
| `getAuthorName()` | `"authorName"` | Name of last author |
| `getContent()` | `"content"` | All content on page as a string |
| `getContentType()` | `"contentType"` | |
| `getCreatedAt()` | `"createdAt"` | Time of creation returnType? |
| `getCreatorId()` | `"creatorId"` | Id of first author |
| `getCreatorName()` | `"creatorName"` | Name of first author |
| `getDescription()` | `"description"` | Subtitle of page |
| `getEditor()` | `"editor"` | Editor used for page (should always be Markdown) |
| `getId()` | `"id"` | Id of page |
| `getIsPublished()` | `"isPublished"` | Boolean |
| `getIsPrivate()` | `"isPrivate"` | Boolean |
| `getPath()` | `"path"` | Relative path from wiki.ourcanadian.ca/en/ |
| `getPrivateNS()` | `"privateNS"` | |
| `getPublishEndDate()` | `"publishEndDate"` | When `"isPublished"` will change to `False`|
| `getPublishStartDate()` | `"publishStartDate"` | When `"isPublished"` will change to `True`|
| `getRender()` | `"render"` | |
| `getTitle()` | `"title"` | Title of page |
| `getUpdatedAt()` | `"updatedAt"` | Time of last update returnType? |