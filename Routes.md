## Rides

I have defined four endpoints for rides routes, /rides and /rides/:id GET endpoints, /rides POST endpoint and /rides/:id DELETE endpoint. **/rides GET** endpoint returns all rides from the database. **/rides/:id** endpoint returns all rides for specified user. **/rides POST** endpoint creates new ride. It takes the body out of the request and parses it to JSON with keys being keywords, then takes data required for further functions out of that JSON. After successful creation of a ride, response is parsed to JSON and sent back. **/rides/:id DELETE** endpoint deletes a ride with provided ID.

![RideRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/178175e1-f59a-4286-ae87-5a812c0796df)

![Ride](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/0119484b-11dd-4371-8399-0e6f2998af53)

Function _cast-string-to-timestamp-without-time-zone_ converts provided string to sql timestamp. I used joda-time library for that.

## Reservations

I have defined three endpoints for reservations routes, /reservations POST endpoint and /reservations/:id GET and POST endpoints. **/reservations POST** endpoint calls create-reservation function, which takes space and space left in its call, but that will be explained in a bit. **/reservations/:id** DELETE endpoint deletes a reservation with provided ID, it also takes ride_id and space as an input, that is because space of the ride that the reservation was made upon has to be updated. **/reservations/:id** GET endpoint returns all reservations made by provided user.

![ReservationRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/ef540bd2-6b97-4431-936a-76cb458a9656)

_Create-reservation_ function takes space and space left as inputs, space is referring to the amount of space the reservations is taking, space left is amount of available space left after that reservation has been made. That is why I need to update the ride and then create the reservation.

_Delete-reservation_ function firstly updates the ride, adds back the space that the reservation has been taking, and then it deletes the reservation.

![Reservation](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/b294d392-fefa-4547-b757-7e577be27b27)

## Auth

I have defined two endpoints for auth routes, **/registration** and **/login**, both endpoints accept **POST** requests. In both endpoints I am taking body out of the request and parsing it to JSON with small addition that I want keys to remain keywords so I can use destructuring and extract keys that I require with :keys feature. After that I am calling according function with data that I acquired. In the end, the response from the functions that are being called is parsed back to JSON.

![AuthRoutes](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/1f4bf8fa-c85a-470c-a700-8940e16d7df7)

_Handle-registration_ function first validates the given input, values that the user provided. Validation is done with _validate-user_ function that checks if first name and last name are strings and that they are not empty, checks if email is valid email and also that it is not empty and checks if password length is at least 6 characters and matches with password confirmation.
After that, _handle-registration_ function checks if user with provided email already exists. If all checks are passed, new user is created.
Response body is created user mapped with user-to-session function, cause I do not want to send the password back.

_Handle-login_ function finds user with provided email in the database, then I check if password provided matches encrypted password from the user. Response body is found user mapped with _user-to-session_ function, again because I do not want to send the password back.

![Auth](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/4861510c-b3bc-4d8f-84e0-382b434dbbfb)

![Validation](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d33273e7-1d9f-4589-8582-fbc3653b1b5a)

![UserToSession](https://github.com/Bejn0/Carpooling_WebApp_BE/assets/90055500/d61424d7-9ce9-4144-8866-b59a091538cb)
