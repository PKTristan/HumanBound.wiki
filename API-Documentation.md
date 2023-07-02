## Session Endpoints

* `POST /api/session` - user login
  * headers: `application/json`
  * body: `{ 'credentials': email or username, 'password': password}`


* `DELETE /api/session` - user logout
  * headers: n/a
  * body: n/a


* `POST /api/users` - creates a new user and logs them in
  * headers: `application/json`
  * body: `{ 'username': demouser, 'email': demo@aa.io, 'firstName': Demo, 'lastName': User, 'password': password }`


## Book Endpoints

* `GET /api/books` - gets all books in database
  * headers: n/a
  * body: n/a
    * `querys could be set up like this: /books/?title=book#title?author=author#name`
      * note the `?` before every query parameter and `#` for every space

* `GET /api/books/:bookId` - gets book by id
  * headers: n/a
  * body: n/a

* `POST /api/books` - creates a new book
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": ['author one', 'author two'], "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `PUT /api/books/:bookId` - sends a request to update the book by id
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": ['author one', 'author two'], "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `DELETE /api/books/:bookId` - sends request for deletion of book by id
  * headers: n/a
  * body: n/a


## Approval Endpoints

* `GET /api/approvals` - produces a list of approvals`
  * headers: n/a
  * body: n/a
    * `a pending approval with all empty fields means a deletion, reminder that approvals do not have the same constraints as the books table themselves so admin must make sure all fields are okay before approving, although frontend precautions and errors should be present to assist.`

* `POST /api/approvals` - makes a request to approve the update of book information
  * headers: n/a
  * body: n/a
    * `{ "title": book title, "subtitle": optional, "authors": 'author one, author two', "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' 


* `PUT /api/approvals/:appId/approve` - admin approves the new information for books
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": 'author one, author two', "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `PUT /api/approvals/:appId/deny` - admin denies the new information for the books
  * headers: n/a
  * body: n/a

* `PUT /api/approvals/:appId/delete` - approves a delete request
  * headers: n/a
  * body: n/a

## Circle Endpoints

* `GET /api/circles` - gets a list of all the circles
  * headers: n/a
  * body: n/a

* `GET /api/circles/mine` - gets a list of all circles user is a part of

* `GET /api/circles/:circleId` - gets a circle details by id plus all its members, and previous books, and messages
  * headers: n/a
  * body: n/a

* `POST /api/circles` - create a new circle
  * headers: `application/json`
  * body: `{ "name": circle name, "currentBook": select }`

* `PUT /api/circles/:circleId` - update name or current book
  * headers: `application/json`
  * body: `{ "name": circle name, "currentBook": select }`

* `DELETE /api/circles/:circleId` - deletes a circle
  * headers: n/a
  * body: n/a


## Review Endpoints

* `GET /api/books/:bookId/reviews` - gets all reviews of a certain book
  * headers: n/a
  * body: n/a

* `GET /api/review/:reviewId` - gets a review and their replies
  * headers: n/a
  * body: n/a

* `POST /api/books/:bookId/reviews` - creates a new review for book
  * headers: `application/json`
  * body: `{ "review": 'this is my review' }`

* `PUT /api/reviews/:reviewId` - edits your review
  * headers: `application/json`
  * body: `{ "review": 'this is my review' }`

* `DELETE /api/reviews/:reviewId` - deletes a review by id
  * headers: n/a
  * body: n/a

## Replies Endpoints

* `POST /api/reviews/:reviewId/replies` - creates a new reply to a review
  * headers: `application/json`
  * body: `{ "reply": 'this is my reply' }`

* `PUT /api/replies/:replyId` - edits a reply to a review
  * headers: `application/json`
  * body: `{ "reply": 'this is my reply' }`

* `DELETE /api/replies/:replyId` - deletes a reply to a review
  * headers: n/a
  * body: n/a

## Messages Endpoints 

* `POST /api/circle/:circleId/messages` - creates a new message in the circle
  * headers: `application/json`
  * body: `{ "message": 'this is the message im sending. hi chat.' }`

* `PUT /api/messages/:messageId` - edits a message you sent
  * headers: `application/json`
  * body: `{ "message": 'hi im editing' }`

* `DELETE /api/messages/:messageId` - deletes a message you sent/ owner can delete messages too
  * headers: n/a
  * body: n/a

## Members Endpoints 

* `POST /api/circles/:circleId/members` - requests membership to a group
  * headers: `application/json`
  * body: n/a

* `PUT /api/members/:memberId` - owner approves request or gives host permissions
  * headers: `application/json`
  * body: `{ "status": 'member'/'host' }`

* `DELETE /api/members/:memberId` - owner denies the request
  * headers: n/a
  * body: n/a


## PrevBooks Endpoints

* `DELETE /api/prev/:prevId` - deletes a previously read book from circle
  * headers: n/a
  * body: n/a




