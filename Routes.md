## Rides

There are four endpoints defined for rides routes, /rides and /rides/:id GET endpoints, /rides POST endpoint and /rides/:id DELETE endpoint. **/rides GET** endpoint returns all rides from the database. **/rides/:id** endpoint returns all rides for the specified user. **/rides POST** endpoint creates a new ride. It takes the body out of the request and parses it to JSON with keys being keywords, then takes data required for further functions out of that JSON. After successfully created ride, the response is being parsed to JSON and sent back. **/rides/:id DELETE** endpoint deletes a ride with provided ID.

![RideRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/178175e1-f59a-4286-ae87-5a812c0796df)

![Ride](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/0119484b-11dd-4371-8399-0e6f2998af53)

Function _cast-string-to-timestamp-without-time-zone_ converts provided string to sql timestamp. I have used joda-time library for that.

## Reservations

There are three endpoints defined for reservations routes, /reservations POST endpoint and /reservations/:id GET and POST endpoints. **/reservations POST** endpoint calls create-reservation function, which takes space and space left in its call, which is going to be explained below. **/reservations/:id** DELETE endpoint deletes a reservation with provided ID, which also takes ride_id and space as input. That is because the space of the ride, that the reservation was made upon, has to be updated. **/reservations/:id** GET endpoint returns all reservations made by provided user.

![ReservationRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/ef540bd2-6b97-4431-936a-76cb458a9656)

_Create-reservation_ function takes space and space left as inputs. Space refers to the amount of space the reservations is taking, space left is amount of available space left after that reservation has been made. That is why it is needed to update the ride first and then create the reservation.

_Delete-reservation_ function firstly updates the ride, adds back the space that the reservation has been taking, and then it deletes the reservation.

![Reservation](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/b294d392-fefa-4547-b757-7e577be27b27)

## Auth

There are two endpoints defined for auth routes, **/registration** and **/login**. Both endpoints accept **POST** requests. In both endpoints the body is being taken out of the request and parsed to JSON. Additionally, as keys should remain keywords so that destructuring can be used and keys extracted by :keys feature. _:key-fn keyword_ parameter is provided. Afterwards the appropriate function is being called with acquired data. In the end, the response from the functions that are being called is parsed back to JSON.

![AuthRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/1f4bf8fa-c85a-470c-a700-8940e16d7df7)

_Handle-registration_ function first validates the given input (values provided by user). Validation is being done with _validate-user_ function that checks first of all if fields are empty. Afterwards is being checked if first name and last name are strings, if email is valid email and if password length is at least 6 characters and matches with password confirmation.
After that, _handle-registration_ function checks if user with provided email address already exists. If all checks are passed, a new user is created.
Response body represents created user mapped with user-to-session function, because the password should not be sent back.

_Handle-login_ function finds the user with provided email in the database, checks if provided password matches encrypted password from the user. Response body represents found user mapped with _user-to-session_ function, again because the password should not be sent back.

![Auth](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/4861510c-b3bc-4d8f-84e0-382b434dbbfb)

![Validation](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d33273e7-1d9f-4589-8582-fbc3653b1b5a)

![UserToSession](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d61424d7-9ce9-4144-8866-b59a091538cb)
