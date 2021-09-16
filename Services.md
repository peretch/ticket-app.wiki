# Diagram
<img width="800" alt="Screen Shot 2021-09-16 at 19 46 43" src="https://user-images.githubusercontent.com/44510623/133695262-7fa12da1-4ceb-4686-ba02-4d39469b82e6.png">

# List of services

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
