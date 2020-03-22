# API Endpoints

[`/api/posts`](#/api/posts) - General post endpoint.
* [Get all public posts](#get-public-posts)
* [Create a post](#create-post)

[`/api/posts/<uuid:post_id>`](#/api/posts/<uuid:post_id>) - Specific post endpoint.
* [Get a specific post](#get-specific-post)
* [Update a specific post](#update-specific-post)
* [Delete a specific post](#delete-specific-post)

[`/api/posts/<uuid:post_id>/comments`](#/api/posts/<uuid:post_id>/comments) - Specific post comments endpoint.
* [Get the comments on a post](#get-post-comments)

[`/api/author/<uuid:author_id>/posts`](#/api/author/<uuid:author_id>/posts) - Author posts endpoint.
* [Get an author's public posts](#get_specific_author_posts)

[`/api/author/posts`](#/api/author/posts) - Author visible posts endpoint.
* [Get all the posts that are visible to the currently authenticated user](#get_author_posts)

***
<a name="/api/posts"></a>
## `/api/posts`
***

<a name="get-public-posts"></a>
**Description:** Get all public posts on our node.

**Method:** `GET`

**Body:** None

**Response:** JSON containing all public posts on our node (non-paginated for now).

**Example Response:**

```
{
    "query": "posts",
    "count": 2,
    "size": "IMPLEMENT PAGINATION",
    "next": "IMPLEMENT PAGINATION",
    "previous": "IMPLEMENT PAGINATION",
    "posts": [
        {
            "title": "test_title",
            "source": "POST HAS NO ATTRIBUTE SOURCE",
            "origin": "POST HAS NO ATTRIBUTE ORIGIN",
            "description": "test_description",
            "contentType": "text/plain",
            "content": "POST HAS NO ATTRIBUTE CONTENT",
            "author": {
                "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "host": "http://localhost",
                "displayName": "wfenton",
                "github": "http://github.com/willfenton"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 1,
            "size": "IMPLEMENT PAGINATION",
            "next": "IMPLEMENT PAGINATION",
            "comments": [
                {
                    "author": {
                        "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                        "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                        "host": "http://localhost",
                        "displayName": "wfenton",
                        "github": "http://github.com/willfenton"
                    },
                    "comment": "This is a nice post!",
                    "contentType": "text/plain",
                    "published": "2020-03-08T19:12:37.182690+00:00",
                    "id": "a5701158-ff9a-4c8f-8ddc-48e58733c938"
                }
            ],
            "published": "2020-02-12T00:00:00+00:00",
            "id": "069de153-f00e-42f8-9597-dd71b50d53b5",
            "visibility": "PUBLIC",
            "visibleTo": "n/a",
            "unlisted": true
        },
        {
            "title": "Post Title",
            "source": "POST HAS NO ATTRIBUTE SOURCE",
            "origin": "POST HAS NO ATTRIBUTE ORIGIN",
            "description": "Post Description",
            "contentType": "PUBLIC",
            "content": "POST HAS NO ATTRIBUTE CONTENT",
            "author": {
                "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "host": "http://localhost",
                "displayName": "wfenton",
                "github": "http://github.com/willfenton"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": "IMPLEMENT PAGINATION",
            "next": "IMPLEMENT PAGINATION",
            "comments": [],
            "published": "2020-02-12T00:00:00+00:00",
            "id": "ade63673-a44f-4df3-a1ff-919ee8fb3552",
            "visibility": "PUBLIC",
            "visibleTo": null,
            "unlisted": true
        }
    ]
}
```

***
<a name="create-post"></a>
**Description:** Create a post. NOTE: No way to specify author at the moment. Author is randomly selected.

**Method:** `PUT` or `POST`

**Body:** JSON containing the post to be created.

**Example Body:** 

```
{
    "title": "Post to be created",
    "description": "I POSTed to /api/posts to create this",
    "contentType": "text/plain",
    "content": "Post Content",
    "categories": [],
    "visibility": "PRIVATE",
    "unlisted": true
}
``` 

**Response:** JSON of the post which you created (after being inserted into the database, so it has more fields than the request body).

**Example Response:**

```
{
    "title": "POST post creation",
    "source": "POST HAS NO ATTRIBUTE SOURCE",
    "origin": "POST HAS NO ATTRIBUTE ORIGIN",
    "description": "I posted to /api/posts to create this",
    "contentType": "text/plain",
    "content": "POST HAS NO ATTRIBUTE CONTENT",
    "author": {
        "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
        "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
        "host": "http://localhost",
        "displayName": "wfenton",
        "github": "http://github.com/willfenton"
    },
    "categories": [
        "web",
        "tutorial"
    ],
    "count": 0,
    "size": "IMPLEMENT PAGINATION",
    "next": "IMPLEMENT PAGINATION",
    "comments": [],
    "published": "2020-03-09T20:17:13.748",
    "id": "4ca6f90b-1403-45f9-a262-6d6705cb4272",
    "visibility": "PRIVATE",
    "visibleTo": null,
    "unlisted": true
}
```

***
<a name="/api/posts/<uuid:post_id>"></a>
## `/api/posts/<uuid:post_id>`
***

<a name="get-specific-post"></a>
**Description:** Get one specific post on our node.

**Method:** `GET`

**Body:** None

**Response:** JSON of the post specified. 404 if that post doesn't exist.

**Example Response:**

```
{
    "query": "posts",
    "post": {
        "title": "test_title",
        "source": "POST HAS NO ATTRIBUTE SOURCE",
        "origin": "POST HAS NO ATTRIBUTE ORIGIN",
        "description": "test_description",
        "contentType": "text/plain",
        "content": "POST HAS NO ATTRIBUTE CONTENT",
        "author": {
            "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
            "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
            "host": "http://localhost",
            "displayName": "wfenton",
            "github": "http://github.com/willfenton"
        },
        "categories": [
            "web",
            "tutorial"
        ],
        "count": 1,
        "size": "IMPLEMENT PAGINATION",
        "next": "IMPLEMENT PAGINATION",
        "comments": [
            {
                "author": {
                    "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                    "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                    "host": "http://localhost",
                    "displayName": "wfenton",
                    "github": "http://github.com/willfenton"
                },
                "comment": "This is a nice post!",
                "contentType": "text/plain",
                "published": "2020-03-08T19:12:37.182Z",
                "id": "a5701158-ff9a-4c8f-8ddc-48e58733c938"
            }
        ],
        "published": "2020-02-12T00:00:00+00:00",
        "id": "069de153-f00e-42f8-9597-dd71b50d53b5",
        "visibility": "PUBLIC",
        "visibleTo": "n/a",
        "unlisted": true
    }
}
```

***

<a name="update-specific-post"></a>
**Description:** Update one specific post on our node.

**Method:** `PUT`

**Body:** JSON of the new post details.

**Example Body:**

```
{
    "title": "Updated Post Title",
    "description": "Updated Post Description",
    "contentType": "text/plain",
    "content" : "Post Content",
    "categories": [
        "web",
        "tutorial"
    ],
    "published": "2020-01-13T00:00:00Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

**Response:** JSON of the specified post, after updating. 

**Example Response:**

```
{
    "title": "Updated Post Title",
    "source": "POST HAS NO ATTRIBUTE SOURCE",
    "origin": "POST HAS NO ATTRIBUTE ORIGIN",
    "description": "Updated Post Description",
    "contentType": "text/plain",
    "content": "POST HAS NO ATTRIBUTE CONTENT",
    "author": {
        "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
        "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
        "host": "http://localhost",
        "displayName": "wfenton",
        "github": "http://github.com/willfenton"
    },
    "categories": [
        "web",
        "tutorial"
    ],
    "count": 0,
    "size": "IMPLEMENT PAGINATION",
    "next": "IMPLEMENT PAGINATION",
    "comments": [],
    "published": "2020-01-13T00:00:00Z",
    "id": "f266b0ca-bf27-47c3-9108-01d29d728f57",
    "visibility": "PUBLIC",
    "visibleTo": null,
    "unlisted": false
}
```

***
<a name="delete-specific-post"></a>
**Description:** Delete one specific post on our node.

**Method:** `DELETE`

**Body:** None

**Response:** "Post deleted"

***
<a name="/api/posts/<uuid:post_id>/comments"></a>
## `/api/posts/<uuid:post_id>/comments`
***

<a name="get-post-comments"></a>
**Description:** Get the comments of a post on our node.

**Method:** `GET`

**Body:** None

**Response:** JSON containing the comments of the specified post. 404 if post doesn't exist.

**Example Response:**

```
{
    "query": "comments",
    "count": 1,
    "size": "IMPLEMENT PAGINATION",
    "next": "IMPLEMENT PAGINATION",
    "previous": "IMPLEMENT PAGINATION",
    "comments": [
        {
            "author": {
                "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "host": "http://localhost",
                "displayName": "wfenton",
                "github": "http://github.com/willfenton"
            },
            "comment": "This is a nice post!",
            "contentType": "text/plain",
            "published": "2020-03-08T19:12:37.182Z",
            "id": "a5701158-ff9a-4c8f-8ddc-48e58733c938"
        }
    ]
}
```

***
<a name="/api/author/<uuid:author_id>/posts"></a>
## `/api/author/<uuid:author_id>/posts`
***

<a name="get_specific_author_posts"></a>
**Description:** Get publicly visible posts from one author on our node.

**Method:** `GET`

**Body:** None

**Response:** JSON containing public posts by the specified author. 404 if author doesn't exist.

**Example Response:**

```
{
    "query": "posts",
    "count": 1,
    "size": "IMPLEMENT PAGINATION",
    "next": "IMPLEMENT PAGINATION",
    "previous": "IMPLEMENT PAGINATION",
    "posts": [
        {
            "title": "test_title",
            "source": "POST HAS NO ATTRIBUTE SOURCE",
            "origin": "POST HAS NO ATTRIBUTE ORIGIN",
            "description": "test_description",
            "contentType": "text/plain",
            "content": "POST HAS NO ATTRIBUTE CONTENT",
            "author": {
                "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                "host": "http://localhost",
                "displayName": "wfenton",
                "github": "http://github.com/willfenton"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 1,
            "size": "IMPLEMENT PAGINATION",
            "next": "IMPLEMENT PAGINATION",
            "comments": [
                {
                    "author": {
                        "id": "d2727f89-dcd4-40ef-b269-155202a3dbcc",
                        "url": "http://localhost/author/d2727f89-dcd4-40ef-b269-155202a3dbcc",
                        "host": "http://localhost",
                        "displayName": "wfenton",
                        "github": "http://github.com/willfenton"
                    },
                    "comment": "This is a nice post!",
                    "contentType": "text/plain",
                    "published": "2020-03-08T19:12:37.182Z",
                    "id": "a5701158-ff9a-4c8f-8ddc-48e58733c938"
                }
            ],
            "published": "2020-02-12T00:00:00Z",
            "id": "069de153-f00e-42f8-9597-dd71b50d53b5",
            "visibility": "PUBLIC",
            "visibleTo": "n/a",
            "unlisted": true
        }
    ]
}
```

***
<a name="/api/author/posts"></a>
## `/api/author/posts`
***

<a name="get_author_posts"></a>
**Description:** Get posts that are visible to the currently authenticated user.

**Method:** `GET`

**Body:** None