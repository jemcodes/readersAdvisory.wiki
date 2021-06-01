## Readers

### A logged-out Reader should be able to:

* See a landing page where they can log in or start the sign-up quiz: `GET/`

* See the sign-up quiz: `GET/reader-quiz`

### A logged-in Reader should be able to:

* See their existing preferences: `GET/preferences`

* See a form to update their existing preferences: `GET/preferences/update`

* See a form to delete their existing preferences: `GET/preferences/update`

* See a form to delete their existing account: `GET/preferences/update`

## Advisors

### A logged-out Advisor should be able to

* See a landing page where they can log in: `GET/`

### A logged-in Advisor should be able to:

* See a list of all orders assigned to them: `GET/orders/`

* See a list of products from which to curate orders: `GET/products`

* See a list of orders for a single user: `GET/readers/:id/orders`

* See a form to create a new order: `GET/orders/new`

* See a form to update an existing order: `GET/orders/:id/edit`

* See a form to delete an existing order: `GET/orders/:id/edit`

## Messages

### A logged-out user should be able to:
* See a list of all their messages: `GET/messages`

* See a form to create a new message: `GET/messages/new`

* See a form to update an existing message: `GET/messages/:id/edit`

* See a form to delete a single message: `GET/messages/:id/edit`