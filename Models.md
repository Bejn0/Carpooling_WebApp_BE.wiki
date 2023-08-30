# Models 

In all of the models below I am importing defined database as db and clojure.java.jdbc namespace as sql for sql statements.

## User

Here I have two sql statements, one **SELECT** where we are extracting a user with provided email and one **INSERT** where we are creating/registering a new user.

![ModelUser](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/1539b4fd-05cf-42c1-8187-98c82ef88048)

## Ride

Here I have five sql statements, two SELECTs and one INSERT, DELETE, and UPDATE. First **SELECT** returns all the rides and the second one returns rides for the provided user. **INSERT** creates a new ride, **UPDATE** updates the specified column for the specified ride and **DELETE** deletes the ride that has the provided ID.

![ModelRide](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/50cc9aed-b59e-4168-8fa0-c9e7260ae6df)

## Reservation

Here I have three sql statements, SELECT, INSERT and DELETE. **SELECT** returns all the reservations for the specified user. **INSERT** creates a new reservation.
**DELETE** deletes the reservation that has the provided ID.

![ModelReservation](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/e1fdd6c0-29ea-456f-83df-9bc8428609c7)