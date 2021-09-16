# Services

## auth
Everything related to user signup/sign in/sign out

## tickets
Ticket creation/editing. Knows whether a ticket can be updated

## orders
Order creation/editing

## expiration
Watches for orders to be created, cancels them after 15 minutes

## payments
Handles credit card payments. Cancels orders if payments fails, completes if payment succeeds