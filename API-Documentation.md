## Session Endpoints

* `POST /login` - user login
  * headers: `application/json`
  * body: `{ 'credentials': email or username, 'password': password}`


* `DELETE /logout` - user logout
  * headers: n/a
  * body: n/a


* `POST /signup` - creates a new user and logs them in
  * headers: `application/json`
  * body: `{ 'username': demouser, 'email': demo@aa.io, 'firstName': Demo, 'lastName': User, 'password': password }`


## Book Endpoints

* `GET /books` - gets all books in database
  * headers: n/a
  * body: n/a
    * `querys could be set up like this: /books/?title=book#title?author=author#name`
      * note the `?` before every query parameter and `#` for every space

* `GET /books/:bookId` - gets book by id
  * headers: n/a
  * body: n/a

* `POST /books` - creates a new book
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": 'author one, author two', "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `PUT /books/:bookId` - sends a request to update the book by id
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": 'author one, author two', "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `DELETE /books/:bookId` - sends request for deletion of book by id
  * headers: n/a
  * body: n/a


## Approval Endpoints

* `GET /approvals` - produces a list of pending approvals`
  * headers: n/a
  * body: n/a
    * `a pending approval with all empty fields means a deletion, reminder that approvals do not have the same constraints as the books table themselves so admin must make sure all fields are okay before approving, although frontend precautions and errors should be present to assist.`

* `PUT /approvals/:appId/approve` - admin approves the new information for books
  * headers: `application/json`
  * body: `{ "title": book title, "subtitle": optional, "authors": 'author one, author two', "pdfLink": optional, "publishYear": 2000, "thumbnail": img.url, "pageCount": 567, "synopsis": 'this book is about the challenges the author had to endure...' }`

* `PUT /approvals/:appId/deny` - admin denies the new information for the books
  * headers: n/a
  * body: n/a

* `PUT /approvals/:appId/delete` - approves a delete request
  * headers: n/a
  * body: n/a

## Circle Endpoints

* `GET /circles` - gets a list of all the circles
  * headers: n/a
  * body: n/a

* `GET /circles/mine` - gets a list of all circles user is a part of

* `GET /circles/:circleId` - gets a circle details by id plus all its members, and previous books, and messages
  * headers: n/a
  * body: n/a

* `POST /circles` - create a new circle
  * headers: `application/json`
  * body: `{ "name": circle name, "currentBook": select }`

* `PUT /circles/:circleId` - update name or current book
  * headers: `application/json`
  * body: `{ "name": circle name, "currentBook": select }`

* `DELETE /circles/:circleId` - deletes a circle
  * headers: n/a
  * body: n/a


## Review Endpoints

* `GET /books/:bookId/reviews` - gets all reviews of a certain book
  * headers: n/a
  * body: n/a

* `GET /review/:reviewId` - gets a review and their replies
  * headers: n/a
  * body: n/a

* `POST /books/:bookId/reviews` - creates a new review for book
  * headers: `application/json`
  * body: `{ "review": 'this is my review' }`

* `PUT /reviews/:reviewId` - edits your review
  * headers: `application/json`
  * body: `{ "review": 'this is my review' }`

* `DELETE /reviews/:reviewId` - deletes a review by id
  * headers: n/a
  * body: n/a

## Replies Endpoints

* `POST /reviews/:reviewId/replies` - creates a new reply to a review
  * headers: `application/json`
  * body: `{ "reply": 'this is my reply' }`

* `PUT /replies/:replyId` - edits a reply to a review
  * headers: `application/json`
  * body: `{ "reply": 'this is my reply' }`

* `DELETE /replies/:replyId` - deletes a reply to a review
  * headers: n/a
  * body: n/a

## Messages Endpoints 

* `POST /circle/:circleId/messages` - creates a new message in the circle
  * headers: `application/json`
  * body: `{ "message": 'this is the message im sending. hi chat.' }`

* `PUT /messages/:messageId` - edits a message you sent
  * headers: `application/json`
  * body: `{ "message": 'hi im editing' }`

* `DELETE /messages/:messageId` - deletes a message you sent/ owner can delete messages too
  * headers: n/a
  * body: n/a

## Members Endpoints 

* `POST /circles/:circleId/members` - requests membership to a group
  * headers: `application/json`
  * body: n/a

* `PUT /members/:memberId` - owner approves request or gives host permissions
  * headers: `application/json`
  * body: `{ "status": 'member'/'host' }`

* `DELETE /members/:memberId` - owner denies the request
  * headers: n/a
  * body: n/a


## PrevBooks Endpoints

* `DELETE /prev/:prevId` - deletes a previously read book from circle
  * headers: n/a
  * body: n/a




