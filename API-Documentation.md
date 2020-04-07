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

[`/api/author/<uuid:author_uuid>/friends`](#/api/author/<uuid:author_uuid>/friends) - Author's friends endpoint.
* [Get a list of all author's friends](#get-author-friends)
* [Check if anyone in a list is an author's friend](#post-author-friends)

[`/api/author/<uuid:author_uuid>/friends/<path:author_friend_url>`](#/api/author/<uuid:author_uuid>/friends/<path:author_friend_url>) - Author's friend verification endpoint.
* [Get author's friend status with another author](#get-author-friends-with-author)

[`/api/friendrequest`](#/api/friendrequest) - Friend requests endpoint.
* [Make a friend request](#post-friendrequest)

[`/api/author/<uuid:authorid>`](#/api/author/<uuid:authorid>) - Author profile endpoint.
* [Get the user profile](#get_author_profile)

[`/api/author/github`](#/api/author/github) - Author's GitHub posts endpoint.
* [Get the author's github activites](#get_author_github_posts)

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

**Response:** JSON containing all the posts that are visible to the currently authenticated user. 405 if method isn't GET.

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
            "title": "my",
            "source": "POST HAS NO ATTRIBUTE SOURCE",
            "origin": "POST HAS NO ATTRIBUTE ORIGIN",
            "description": "",
            "contentType": "text/plain",
            "content": "",
            "author": {
                "id": "139fee93-a1fd-44be-bfa5-eff3added7fd",
                "url": "/author/139fee93-a1fd-44be-bfa5-eff3added7fd",
                "host": "",
                "displayName": "",
                "firstName": "Test",
                "lastName": "Amber",
                "email": "amber@test.com"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": "IMPLEMENT PAGINATION",
            "next": "IMPLEMENT PAGINATION",
            "comments": [],
            "published": "2020-01-01T00:00:00+00:00",
            "id": "54074a8a-6933-4297-82c0-d464a3c8b43d",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false
        },
        {
            "title": "hi",
            "source": "POST HAS NO ATTRIBUTE SOURCE",
            "origin": "POST HAS NO ATTRIBUTE ORIGIN",
            "description": "",
            "contentType": "image/png;base64",
            "content": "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",
            "author": {
                "id": "67552447-907c-469f-b9ba-5360d2e68496",
                "url": "/author/67552447-907c-469f-b9ba-5360d2e68496",
                "host": "",
                "displayName": "",
                "firstName": "Amber",
                "lastName": "Huang",
                "email": "heyue@ualberta.ca"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "count": 0,
            "size": "IMPLEMENT PAGINATION",
            "next": "IMPLEMENT PAGINATION",
            "comments": [],
            "published": "2020-01-01T00:00:00+00:00",
            "id": "ba80cb27-f58c-4527-a7bd-b122001ac763",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false
        }
    ]
}
```

***
<a name="/api/author/<uuid:author_uuid>/friends"></a>
## `api/author/<uuid:author_uuid>/friends`
***

<a name="get-author-friends"></a>
**Description:** Get a list of all author's friends.

**Method:** `GET`
```
GET http://127.0.0.1:8000/api/author/c100baab-1620-4ed6-aade-4ba31b158ac6/friends
```

**Body:** None

**Response:** JSON containing a list of author's friends.


**Example Response:**

```
{
    "query": "friends",
    "authors": [
        "http://127.0.0.1//author/4b57b8f7-45c8-4ce3-a784-77be8e28be1a",
        "http://127.0.0.1//author/d9ad413e-54a3-4892-934f-4dff2220aa9f"
    ]
}
```

***

<a name="post-author-friends"></a>
**Description:** Check if anyone in a list is an author's friends.

**Method:** `POST`
```
POST http://127.0.0.1:8000/api/author/c100baab-1620-4ed6-aade-4ba31b158ac6/friends
```

**Example Body:**
```
{
    "query":"friends",
    "author": "http://127.0.0.1:8000/author/c100baab-1620-4ed6-aade-4ba31b158ac6",
    "authors": [
        "http://127.0.0.1//author/d9ad413e-54a3-4892-934f-4dff2220aa9f",
        "http://127.0.0.1//author/5c320c1f-40c7-4f8d-bc3e-f79575b3c2e1",
        "http://127.0.0.1//author/bbc2bc2d-c555-4023-be1f-acd863a4cd2a",
        "http://127.0.0.1//author/0f7bea5f-5619-4987-bea0-0e753b6e5c09",
        "http://127.0.0.1//author/4b57b8f7-45c8-4ce3-a784-77be8e28be1a"
    ]

}
```

**Response:** JSON containing a list of author's friends from the original list sent.

**Example Response:**

```
{
    "query": "friends",
    "author": "http://127.0.0.1:8000/author/c100baab-1620-4ed6-aade-4ba31b158ac6",
    "authors": [
        "http://127.0.0.1//author/d9ad413e-54a3-4892-934f-4dff2220aa9f",
        "http://127.0.0.1//author/4b57b8f7-45c8-4ce3-a784-77be8e28be1a"
    ]
}
```

***
<a name="/api/author/<uuid:author_uuid>/friends/<path:author_friend_url>"></a>
### `/api/author/<uuid:author_uuid>/friends/<path:author_friend_url>`
***

<a name="get-author-friends-with-author"></a>
**Description:** Get author's friend status with another author; true or false.

**Method:** `GET`
```
GET http://127.0.0.1:8000/api/author/c100baab-1620-4ed6-aade-4ba31b158ac6/friends/127.0.0.1%2F%2Fauthor%2F0f7bea5f-5619-4987-bea0-0e753b6e5c09
```

**Body:** None

**Response:** JSON containing a list of author's friends and whether author is friends with the given author (true or false)


**Example Response:**

```
{
    "query": "friends",
    "authors": [
        "http://127.0.0.1//author/4b57b8f7-45c8-4ce3-a784-77be8e28be1a",
        "http://127.0.0.1//author/d9ad413e-54a3-4892-934f-4dff2220aa9f"
    ],
    "friends": false
}
```

***
<a name="/api/friendrequest"></a>
## `/api/friendrequest`
***

<a name="post-friendrequest"></a>
**Description:** Make a friend request.

**Method:** `POST`

**Body:** JSON of the new friend request.

**Example Body:**

```
{
	"query":"friendrequest",
	"author": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Greg Johnson"
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	},
	"friend": {
		"id":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
		"host":"http://127.0.0.1:5454/",
		"displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",

	}
}
```

**Response:** None.



***
<a name="/api/author/<uuid:authorid>"></a>
## `/api/author/<uuid:authorid>`
***

<a name="get_author_profile"></a>
**Description:** Get the user profile.

**Method:** `GET`

**Body:** None.

**Example Response:**

```
{
        "id": "18f396a9-b40f-4a57-b93f-3e970df35ef8", 
        "url": "/author/18f396a9-b40f-4a57-b93f-3e970df35ef8", 
        "host": "", 
        "displayName": "", 
        "firstName": "test", 
        "lastName": "user", 
        "email": "test@user.com", 
        "friends": []
}
```

**Response:** Json containing public author profile.

***
<a name="/api/author/github"></a>
## `/api/author/github`
***

<a name="get_author_github_posts"></a>
**Description:** Get the author's GitHub activities.

**Method:** `GET`

**Body:** None.

**Response:** None.
