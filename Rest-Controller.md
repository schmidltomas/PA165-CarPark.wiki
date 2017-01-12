### Admin/Employee resources collection 

"admin" can be exchanged for "employee"

Return admins collection <br />
Request: `GET /pa165/rest/admin/getAll` <br />

Request: `GET /pa165/rest/admin/getByName?firstName={firstName}&lastName={lastName}` <br />

Return admin resource <br />
Request: `GET /pa165/rest/admin/getById?id={id}` <br />

Create new admin resource <br />
Request: `POST /pa165/rest/admin/create/` <br />
REQUEST BODY: AdminDTO (example: { "username": "tschmidl", "password": "admin", "email": "schmidltomas@gmail.com", "firstName": "Tomáš", "secondName": "Schmidl", "userRole": "ROLE_ADMIN"
}

Delete admin resource <br />
Request: `DELETE /pa165/rest/admin/remove/{id}` <br />

Update admin resource <br />
Request: `PUT /pa165/rest/admin/update/` <br />
REQUEST BODY: AdminDTO (example: { "id" : "1" "username": "tschmidl", "password": "admin", "email": "schmidltomas@gmail.com", "firstName": "Tomáš", "secondName": "Schmidl", "userRole": "ROLE_ADMIN"
}

### Car resources collection 

Return cars collection <br />
Request: `GET /pa165/rest/car/getAll` <br />

Request: ` GET /pa165/rest/car/getByLocation?location={location}` <br />

Return car resource <br />
Request: `GET /pa165/rest/car/getById?id={id}` <br />

Request: `GET /pa165/rest/car/getBySpz?spz={spz}` <br />

Create new car resource <br />
Request: `POST /pa165/rest/car/create/` <br />
REQUEST BODY: CarDTO { "brand": "BMW", "seats": 5, "evidence_number": "2B38206", "fuel_type": "diesel", "fuel_consumption": 6.7, "home_location": "Brno", "current_location": "Brno"}

Remove car resource <br />
Request: `DELETE /pa165/rest/car/remove/{id}` <br />

Uprate car resource <br />
Request: `PUT /pa165/rest/car/update/` <br />
REQUEST BODY: CarDTO { "id" : "1" "brand": "BMW", "seats": 5, "evidence_number": "2B38206", "fuel_type": "diesel", "fuel_consumption": 6.7, "home_location": "Brno", "current_location": "Brno"}


### Reservation resources collection

Return reservations collection <br />
Request: `GET /pa165/rest/reservation/getAll` <br />

Return reservation resource <br />
Request: `GET /pa165/rest/reservation/getById?id={id}` <br />

Create new reservation resource <br />
Request: `POST /pa165/rest/reservation/create/` <br />
REQUEST BODY: ReservationDTO

Remove reservation resource <br />
Request: `DELETE /pa165/rest/reservation/remove/{id}` <br />

Uprate reservation resource <br />
Request: `PUT /pa165/rest/reservation/update/` <br />
REQUEST BODY: ReservationDTO