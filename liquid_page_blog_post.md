# Posts collection
Has the same methods as [Default Collection](liquid_page_default_collection).

# Blog post
* id
* name
* handle - id for url
* content
* url - an URL to guide user 
* prev - previous blog post 
* next - next blog post  
* published_at - if not set then no constraints are used

### Example
```
<a href="{{ url.logout }}">Logout</a>
```