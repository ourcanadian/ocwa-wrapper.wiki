Instantiate a `Wrapper` in order to be able send queries or slack messages.
```python
import ocwa

wrapper = ocwa.Wrapper(api_token=None, slack_url=None)
```

### Create Page
`createPage()` returns a [Page()](https://github.com/ourcanadian/ocwa-wrapper/wiki/Page)
 
With an API Token you can get a lot of information from a single page by using a Single Query. This function streamlines that by only needing an `id` to fetch a page, and you can narrow down what attributes you want. Look at the [Single Attributes List]((https://github.com/ourcanadian/ocwa-wrapper/wiki/Single-Attributes-List)) to see all your options.

```python
attrs = [
  'authorName',
  'content',
  'title'
]
# fetch a Page Object (id=2) with access to the `authorName`, `content`, and `title`
page = wrapper.createPage(2, attrs)
```

### Create Content
`createContent()` returns a [Content()](https://github.com/ourcanadian/ocwa-wrapper/wiki/Content)  

With an API Token you can get a lot of information from a page's content by using a Single Query. This function streamlines that by only needing an `id` to fetch a page's important information.

```python
# fetch a Content Object for page with id=2
content = wrapper.createContent(2)
```

### Send Query
`sendQuery()`  

Without an API Token, this is the only function that will work for you. This allows you to send basic [GraphQL](https://graphql.org/) queries to the wiki, something you can practice on the [Requarks playground](https://docs.requarks.io/graphql). 

```python
query = {
  "query": '''
    {
      pages {
        list {
          id
          path
          title
        } 
      }
    }
  '''
}

response = wrapper.sendQuery(query)
```

### Send Single Query
`sendSingleQuery()` returns a [response](https://github.com/ourcanadian/ocwa-wrapper/wiki/Response)  

With an API Token you can get a lot of information from a single page by using a Single Query. This function streamlines that by only needing an `id` to fetch a page, and you can narrow down what attributes you want. Look at the [Single Attributes List]((https://github.com/ourcanadian/ocwa-wrapper/wiki/Single-Attributes-List)) to see all your options.

```python
attrs = [
  'authorName',
  'content',
  'title'
]
# fetch a JSON response returning the `authorName`, `content`, and `title` of page with id=2
response = wrapper.sendSingleQuery(2, attrs)
```

### Slack
`slack()`  

With a Slack Webhook Url you can send messages directly to the Slack. Be careful with some symbols in the message, we currently don't account for things like quotation marks, which can break the curl command.

```
wrapper.slack("Hello World")
```




