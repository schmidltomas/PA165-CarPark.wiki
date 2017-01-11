### Admin/Employee resources collection 

"admin" can be exchanged for "employee"

Return admins collection <br />
Request: `GET /pa165/rest/admin/getAll` <br />

Request: `GET /pa165/rest/admin/getByName?firstName={firstName}&lastName={lastName}` <br />
Http Code: 200 OK

Return admin resource <br />
Request: `GET /pa165/rest/admin/getById?id={id}` <br />
Http Code: 200 OK

Create new admin resource <br />
Request: `POST /pa165/rest/admin/create/` <br />
Http Code: 200 OK

Delete admin resource <br />
Request: `DELETE /pa165/rest/admin/remove/{id}` <br />
Http Code: 200 OK

Update admin resource <br />
Request: `PUT /pa165/rest/admin/update/` <br />
Http Code: 200 OK

### Car resources collection 

Return cars collection <br />
Request: `GET /pa165/rest/car/getAll` <br />

Request: ` GET /pa165/rest/car/getByLocation?location={location}` <br />

Return car resource <br />
Request: `GET /pa165/rest/car/getById?id={id}` <br />

Request: `GET /pa165/rest/car/getBySpz?spz={spz}` <br />

Create new car resource <br />
Request: `POST /pa165/rest/car/create/` <br />

Remove car resource <br />
Request: `DELETE /pa165/rest/car/remove/{id}` <br />

Uprate car resource <br />
Request: `PUT /pa165/rest/car/update/` <br />

### Reservation resources collection

Return reservations collection <br />
Request: `GET /pa165/rest/reservation/getAll` <br />

Return reservation resource <br />
Request: `GET /pa165/rest/reservation/getById?id={id}` <br />

Create new reservation resource <br />
Request: `POST /pa165/rest/reservation/create/` <br />

Remove reservation resource <br />
Request: `DELETE /pa165/rest/reservation/remove/{id}` <br />

Uprate reservation resource <br />
Request: `PUT /pa165/rest/reservation/update/` <br />