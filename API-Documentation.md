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

## 