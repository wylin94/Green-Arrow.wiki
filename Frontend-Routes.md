# User-facing routes

## `/login`
### Log in page
This page display a log in form
* `GET/login`
* `POST/login`

## `/signup`
### Sign up page
This page displays a sign up form
* `GET/signup`
* `POST/signup`

## `/`
### Home page
This page displays the spots by location/cities
 - guest user have/can:
   - navigation bar: login/signup button, search bar
 - logged in user have/can:
   - navigation bar: profile button(host/reservation/logout), search bar
   - footer: developers info(linkedIn/github)
* `GET/`

## `/my-spots`
### View user spots
This page displays all the spots user created
* `GET /my-spots/`
(modal within /my-spots page to edit and delete spot)

## `/my-reservations`
### View user reservations
this page display all the user reservations
* `GET /my-reservations`
(modal within /my-reservations page to edit and delete reservation)

## `/spots/spotId`
### Individual spot page
This page display a single spot with reviews and the booking function
* `GET /spots/spotId`

## Search