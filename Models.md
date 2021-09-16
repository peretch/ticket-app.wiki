# Models

## User

- `email`: string
- `password`: string

## Ticket

- `title`: string
- `price`: number
- `userId`: Ref to `User`
- `orderId`: Ref to `Order`

## Order

_Represents the **intent** to purchase a ticket_

- `userId`: Ref to `User`
- `status`: string (_Created_ | _Cancelled_ | _AwaitingPayment_ | _Completed_)
- `ticketId`: Ref to `Ticket`
- `expiresAt`: Date

## Charge

_Represents the intent to create a charge with card information_

- `orderId`: Ref to `Order`
- `status`: string (_Created_ | _Failed_ | _Completed_)
- `amount`: number
- `stripeId`: string
- `stripeRefoundId`: string
