Social Distribution URLs
==============

This document is meant to be a reference for our eventual url scheme (satisfying the project requirements).

All URLs here are relative (append them to `http://our-domain.com`)

Client Side
=================

`/` - home page (should this be the same page as `/author/posts`?)

`/register` - registration page

`/login` - login / authentication page

`/logout` - sign out currently authenticated user and redirect to `/`

`/author/<userid>` - profile for the user with id `<userid>`

`/author/posts` - posts that are visible to the currently authenticated user

`/author/<userid>/posts` - all posts made by the user with id `<userid>` visible to the currently authenticated user

`/posts/<postid>` - view the post with id `<postid>`

API
=================

**NOTE**: REST API calls may be prefixed. ie. `http://service_address/api/author/<userid>/posts/`

`/friends/<userid>` - friend querying via POSTs

`/author/<userid>/friends/<userid>` - friend2friend querying via GETs

`/posts/<postid>` - post API
* PUT should insert / update a post
* POST should insert the post
* GET with a postfixed `<postid>` should return the post
* GET without a postfixed `<postid>` should return a list of all "PUBLIC" visibility posts on our node

`/friendrequest` - friend requests made by POSTs
