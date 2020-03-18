### Creating a book store

- Create a client book-store-client (ADMIN)
```
POST /dynamoplus/client_authorization
Headers:
    Authorization: base64(username:password)
Body:
{
    "client_id": "book-store-client",
    "client_scopes": [
        {
            "collection_name: "book",
            "scope_types": [
                "CREATE",
                "UPDATE", 
                "DELETE",
                "QUERY", 
                "GET"]
        },
        {
            "collection_name: "category",
            "scope_types": [
                "CREATE",
                "UPDATE", 
                "DELETE",
                "QUERY", 
                "GET"]
        }],
        "api_key" : "secret1234"
}
```

- Create a book category collection (ADMIN)

    ```
    POST /dynamoplus/collection
    {
        "name": "category",
        "id_key": "id",
        "ordering": "ordering"
    }
    ```

- Create a book collection (ADMIN)

    ```
    POST /dynamoplus/collection
    {
        "name": "book",
        "id_key": "id",
        "ordering": "rating"
    }
    ```
- Create a some indexes on book (ADMIN)
    
    ```
    POST /dynamoplus/index (book by title)
    {
        "collection": {
            "name": "book"
        },
        "name": "title"
    }
    ```
    ```
    POST /dynamoplus/index (book by isbn)
    {
        "collection": {
            "name": "book"
        },
        "name": "isbn",
        "fields": ["isbn"]
    }
    ```
    ```
    POST /dynamoplus/index (book by category name)
    {
        "collection": {
            "name": "book"
        },
        "name": "category.name",
        "fields": ["category.name"]
    }
    ```
    ```
    POST /dynamoplus/index (book by author)
    {
        "collection": {
            "name": "book"
        },
        "name": "author",
        "fields": ["author"]
    }
    ```

- For CLIENT request use the following headers:
    ```
    Authorization: dynamoplus-api-key secret1234
    dynamoplus-client-id: book-store-client
    ``` 
- Query the indexes just created (CLIENT)
    ```
    POST /dynamoplus/index/query/collection.name
    {
        "matches":{
            "collection":{
                "name": "book"
            }
        }
    }
    ```
    **Response**
    ```
    {
        "data": [
            {
            "creation_date_time": "2019-10-02T13:51:14.953604",
            "collection": {
                "name": "book"
            },
            "id": "b37a7ea8-e51b-11e9-ac9d-12cf86817cbb",
            "name": "isbn"
            },
            {
            "creation_date_time": "2019-10-02T13:51:25.956478",
            "collection": {
                "name": "book"
            },
            "id": "ba0962f2-e51b-11e9-ac9d-12cf86817cbb",
            "name": "category.name"
            },
            {
            "creation_date_time": "2019-10-02T13:52:07.315643",
            "collection": {
                "name": "book"
            },
            "id": "d2b04b86-e51b-11e9-ac9d-12cf86817cbb",
            "name": "title"
            },
            {
            "creation_date_time": "2019-10-02T13:51:20.053744",
            "collection": {
                "name": "book"
            },
            "id": "b684b424-e51b-11e9-ac9d-12cf86817cbb",
            "name": "author"
            }
        ],
        "lastKey": null
        }
    ```

- Create a new category (CLIENT)
    ```
    POST /dynamoplus/category
    {
        "name": "Pulp",
        "ordering": "1"
    }
    ```
- Create some books (CLIENT)
    ```
    POST /dynamoplus/book
    {
        "isbn": "11121421",
        "author": "Chuck Palhaniuk",
        "title": "Fight Club",
        "category": {
            "id": "1",
            "name": "Pulp"
        },
        "rating": "10"
    }
    ```
    ```
    POST /dynamoplus/book
    {
        "isbn": "11121421",
        "author": "Chuck Palhaniuk",
        "title": "Choke",
        "category": {
            "id": "1",
            "name": "Pulp"
        },
        "rating": "9"
    }
    ```
    ```
    POST /dynamoplus/book
    {
        "isbn": "11121421",
        "author": "Chuck Palhaniuk",
        "title": "Haunted",
        "category": {
            "id": "1",
            "name": "Pulp"
        },
        "rating": "8"
    }
    ```
- Query books by author (CLIENT)
    ```
    POST /dynamoplus/book/query/author
    {
        "matches":{
            "author": "Chuck Palhaniuk"
        }
    }
    ```
- Query books by category name (CLIENT)
    ```
    POST /dynamoplus/book/query/category.name
    {
        "matches": {
            "category": {
                "name": "Pulp"
            }
        }
    }
    ```
- Query books by title (CLIENT)
    ```
    POST /dynamoplus/book/query/title
    {
        "matches: {
            "title": "Fight Club"
        }
    }
    ```