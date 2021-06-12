## Readers

### A logged-out Reader should be able to:

* See a landing page with a navigation menu: `GET/`

* See a sign-up form: `GET/sign-up`

* See a login form: `GET/login`


### A logged-in Reader should be able to:

* See a form to create preferences: `GET/reader-quiz`

* See their existing preferences: `GET/readers/:reader_id/preferences`

* See a form to update their existing preferences: `GET/readers/:reader_id/preferences/update`

* See a button to delete their existing preferences: `GET/readers/:reader_id/preferences/update`

* See a button to delete their existing account: `GET/readers/:reader_id/preferences`

## Advisors

### A logged-out Advisor should be able to

* See a landing page with a navigation menu: `GET/`

* See a login form: `GET/advisor-login`

### A logged-in Advisor should be able to:

* See a list of all readers assigned to them: `GET/my-readers`

----

## Future Routes

### A logged-in Advisor should be able to:

* See a list of all orders assigned to them: `GET/orders/`

* See a list of products from which to curate orders: `GET/products`

* See a list of orders for a single user: `GET/readers/:id/orders`

* See a form to create a new order: `GET/orders/new`

* See a form to update an existing order: `GET/orders/:id/edit`

* See a form to delete an existing order: `GET/orders/:id/edit`

## Messages

### A logged-in Reader or Advisor should be able to:

* See a list of all their messages: `GET/messages`

* See a form to create a new message: `GET/messages/new`

* See a form to update an existing message: `GET/messages/:id/edit`

* See a form to delete a single message: `GET/messages/:id/edit`