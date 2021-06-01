## Readers

### Reader Authentication

* Log a user in: POST/api/login

* Log a user out: GET/api/logout

* Sign a user up: POST/api/signup

### Reader CRUD
* Submit quiz answers to create a new account: POST/api/readers

* Get a list of readers: GET/api/readers

* Get a single reader: GET/api/readers/:id

* Get a single reader's preferences: GET/api/readers/:id/preferences

* Update a single reader's preferences: PUT/api/readers/:id/preferences

* Delete a single reader's preferences: DELETE/api/readers/:id/preferences

* Delete a single reader's account: DELETE/api/readers/:id

## Advisors

### Advisor Authentication

* Log a user in: POST/api/login

* Log a user out: GET/api/logout


### Advisor CRUD

* Get a list of all orders assigned to them: GET/api/orders/

* Get a lit of products from which to curate orders: GET/api/products

* Get a list of orders for a single user: GET/api/readers/:id/orders

* Submit a form to create an order: POST/api/readers/:id/orders/

* Submit a form to update an existing order: PUT/api/readers/:id/orders/:id

* Delete a single order: DELETE/api/readers/:id/orders/:id

## Messages

### Reader & Advisor CRUD

* Get a list of all their messages: GET/api/messages

* Submit a form to create a new message: POST/api/messages/:id

* Submit a form to update an existing message: PUT/api/messages/:id

* Delete a single message: DELETE/api/messages/:id