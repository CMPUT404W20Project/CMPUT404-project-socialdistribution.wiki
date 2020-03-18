<details>

  <summary>
    Meeting 1 [2020-02-05] - Determining logistics, understanding requirements and delegating tasks
  </summary>

  <hr>

  **Agenda**:
  1. Warm up :boom:
      * Get our communication set-up; [slack](cmput404w20.slack.com)
  2. Decide Weekly Meeting time (we will do weekly scrum meeting since next week :tada:.) During the meeting we will start with asking the 3 scrum questions)
      * **Every Wednesday from 4-5 pm, and as necessary.**
      * Every meeting will start off the the 3 scrum questions:
          1. What did you accomplish since the last meeting? 
          2. What are you working on until the next meeting? 
          3. What is getting in your way or keeping you from doing your job?
      * Ensure that all our code is integrating properly.
  3. Walk through main concepts and map the user stories to the main concepts.
    
    Author
        - makes posts
        - makes friends
        - befriends other authors
        
        - functionality :
            - As an author I want to make posts.
            - As an author I want to edit posts.
            - As an author, posts I create can link to images.?
            - As an author, I want to delete my own posts.
            - As an author, I want to befriend local authors
            - As an author, I want to befriend remote authors
            - As an author, I want un-befriend local and remote authors
            - As an author, I want to be able to use my web-browser to manage my profile
            - As an author, I want to be able to use my web-browser to manage/author my posts
            - As an author, I want to comment on posts that I can access
            - As an author, my server will know about my friends
            - As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
            - As an author, I want to know if I have friend requests.
            - As an author I should be able to browse the public posts of everyone

        - permissions:
            - As an author, posts I create be private to me
            - As an author, posts I create be private to another author
            - As an author, posts I create be private to my friends
            - As an author, posts I create be private to friends of friends
            - As an author, posts I create be private to only friends on my host
            - As an author, posts I create can be public
            - As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
            - As an author, other authors cannot modify my data
            - As an author I should be able to browse the posts of others depending on my status
            - As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)

        - format/rendering:
           - As an author, posts I make can be in simple plain text
           - As an author, posts I make can be in markdown (commonMark is good)

        - others
            - As an author, I want a consistent identity per server?
            - As an author, I want to pull in my github activity to my “stream”
            - As an author, I want to post posts to my “stream”

    Server Admin
        - manages a node
        - allows people to sign up
        - responsible for private data :(

        - As a server admin, images can be hosted on my server.
        - As a server admin, I want to host multiple authors on my server

        - As a server admin, I want to share or not share posts with users on other servers.
        - As a server admin, I want to share or not share images with users on other servers.

        - As a server admin, I want to be able add, modify, and remove authors.

        - As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server

        - As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
            - another sites url and pull posts from that?

        - As a server admin, I want a restful interface for most operations

        - As a server admin, I want to be able to add nodes to share with
        - As a server admin, I want to be able to remove nodes and stop sharing with them.
        - As a server admin, I can limit nodes connecting to me via authentication.
            - develop as we go
        - As a server admin, node to node connections can be authenticated with HTTP Basic Auth
        - As a server admin, I can disable the node to node interfaces for connections that are not authenticated!

    Follow
        - Friend another author without an accepted friend request
    Friend
        - Friend another author and they accept the friend request
    Server
        - a host that hosts authors and vouches for them
    Restful service
        - The model of the service and its API
    UI
        - The HTML/CSS/JS coated version user interface
    FOAF
        - Friend of a friend

  4. Assign/Take task
      - [ ] Setup django - **Umer**
      - [ ] Can we deploy the server? We should focus on this in later weeks - **Umer**
      - [ ] Setup models by the end of this weekend (Feb 09 2020) - **Umer, Charlotte**
      - [ ] Use [prototyping mockup tools](https://blog.prototypr.io/top-20-prototyping-tools-for-ui-and-ux-designers-2017-46d59be0b3a9) to develop initial UI mockup for web application - **Amber**
      - [ ] Read up on Django REST framework and update the team next meeting - **Greg**
  5. Discuss coding-practice and development workflow
      * Work on separate branches;
      * Issue pull requests once a specific task has been completed;
      * Wait 24 hrs for code review before merging to the `master` branch; if urgent, OKAY to merge right away;
      * Everyone should be keeping an eye out for pull requests and is responsible for doing code review;
      * Commit and make pull requests often;
  6. Set up timeline. 
      * Not enough time to discuss; follow up next meeting.

</hr>
</details>

<details>

  <summary>
    Meeting 2 [2020-02-12] - Discussing Refactoring of Models and Project Apps
  </summary>

  <hr>

  **Agenda**:
  
  1. Current Tasks
      - [ ] Can we deploy the server? We should focus on this in later weeks - **Umer**
      - [ ] Refactoring models for next meeting (Feb 19 2020) - **Umer, Charlotte**
      - [ ] Use [prototyping mockup tools] to develop initial UI mockup for web application - **Amber**
      - [ ] Read up on Django REST framework and update the team next meeting - **Greg**
  2. Timeline. 
      * Not enough time to discuss; follow up next meeting.
      * Decided to meet one day during reading week. Those that cannot make it can phone in.

</hr>

Agenda:

        What did you accomplish since the last meeting?
        -Implemented models.
        -Found a tool to mock webpage setups.
        What are you working on until the next meeting?
        -Still mocking webpages.
        -Refactoring apps so that all models are in the same file.
        -Reading up on and implementing Django Rest framework.
        What is getting in your way or keeping you from doing your job?
        -Nothing at the moment.
</detail>
</details>

<details>

  <summary>
    Meeting 3 [2020-02-26] - Discussing Tasks Assignments and Task 
  </summary>

  <hr>

  **Agenda**:
  
  1. Current Tasks
      - [ ] Use [prototyping mockup tools] to develop initial UI mockup for web application - **Charlotte**
      - [ ] Read up on Django REST framework and update the team next meeting - **Will**
      - [ ] Implementing registration, authentication, and login - **Greg**
      - [ ] Implementing image upload and saving - **Amber**
      - [ ] Make a model for friend status / friend requests - **Umar**
  2. 

</hr>

Agenda:

        What did you accomplish since the last meeting?
        -Implemented viewing posts, commenting on posts.
        What are you working on until the next meeting?
        -Implementing registration, authentication, and login.
</details>


<details>

  <summary>
    Meeting 3 [2020-03-18] - Discussing Tasks Assignments and Task 
  </summary>

  <hr>

  **Agenda**:
  
  1. Current Tasks

      - [ ] Friend querying and foaf - Muhammad
      - [ ] Posts are missing some fields, need to add to model, require that for complying to specs (ex. source and origin), refer to issue - Muhammad
      - [ ] HTTP basic auth - username and password for api that is shareable with other groups and is passed along with requests that is validated - Amber/Greg
      - [ ] Pagination - Will
      - [ ] Documentation for api endpoints - A bit of everyone
          - [ ] "author/posts" (Amber),
          - [ ] "author/<uuid:author_id>" (Greg),
          - [ ] "friendrequest" (Charlotte)
          - [ ] "friendquerying" (Muhammad)
          - [ ] "foaf" (Muhammad)
          - [ ] old ones (Will)
      - [ ] Everyone take some issues (~3/4 issues)
      - [ ] Heroku - Charlotte
      - [ ] VisibleTo, whitelist - Charlotte
      - [ ] Github on your stream - Charlotte


</hr>

Agenda:

        What did you accomplish since the last meeting?
        -Implemented viewing posts, commenting on posts.
        What are you working on until the next meeting?
        -Implementing registration, authentication, and login.
</details>




