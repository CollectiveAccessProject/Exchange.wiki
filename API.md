The Exchange provides an API for searching on and retrieving resources, collections and collection objects. Two endpoints are provided:

### Search

The search endpoint performs searches on Exchange items using the same engine and indexes at the site search. The endpoint can return Exchange resources, collections or collection objects. 

The search API is invoked using a URL in this format:

`https://[server]/api/search/[item_type]/[query]`

Where `item_type` is one of `resources`, `collections` or `collection_objects`
`query` should contain search terms.

You can control how many items are returned in a single request using the `length` parameter. If omitted a maximum of 10 items are returned. The `page` parameter allows you to select which set of `limit` records to return. Using `limit` and `page` in tandem provides a mechanism for paging through large result sets.

The `sort` parameter can be used to control the order of the result set. Possible values are:

* `title` (The item title)
* `idno` (Collection object museum identifier)
* `artist` (Collection object artist name)
* `created_at` (Creation date/time of item)
* `start_date` (Collection object date)
* `rating` (Average user rating)

When the sort parameter is omitted, results will be returned sorted by relevance.

### Detail

https://[server]/api/detail/[id]

### Authentication

No authentication is required to use the API. Without authentication only publicly accessible items will be returned. If the API is used within the context of an authenticated session, the API will return any item to which the currently authenticated user has access.