### Admin/Employee resources collection 

Note: To access employee resources `admin` can be exchanged for `employee`.

Return admins collection <br />
Request: `GET /pa165/rest/admin/getAll` <br />

Request: `GET /pa165/rest/admin/getByName?firstName={firstName}&lastName={lastName}` <br />

Return admin resource <br />
Request: `GET /pa165/rest/admin/getById?id={id}` <br />

Create new admin resource <br />
Request: `POST /pa165/rest/admin/create/` <br />
Rqeuest body:
```
{ 
    "username": "tschmidl", 
    "password": "admin", 
    "email": "admin@company.com", 
    "firstName": "Tomáš", 
    "secondName": "Schmidl", 
    "userRole": "ROLE_ADMIN"
}
```

Delete admin resource <br />
Request: `DELETE /pa165/rest/admin/remove/{id}` <br />

Update admin resource <br />
Request: `PUT /pa165/rest/admin/update/` <br />
Request body 
```
{
    "id" : "1",
    "username": "tschmidl", 
    "password": "admin", 
    "email": "admin@company.com", 
    "firstName": "Tomáš", 
    "secondName": "Schmidl", 
    "userRole": "ROLE_ADMIN"
}
```

### Car resources collection 

Return cars collection <br />
Request: `GET /pa165/rest/car/getAll` <br />

Request: ` GET /pa165/rest/car/getByLocation?location={location}` <br />

Return car resource <br />
Request: `GET /pa165/rest/car/getById?id={id}` <br />

Request: `GET /pa165/rest/car/getBySpz?spz={spz}` <br />

Create new car resource <br />
Request: `POST /pa165/rest/car/create/` <br />
Request body: 
```
{
    "brand": "BMW",
    "model": "330d",
    "seats": 5,
    "evidenceNumber": "2B38206", 
    "fuelType": "diesel", 
    "fuelConsumption": 6.7, 
    "homeLocation": "Brno", 
    "currentLocation": "Brno"
}
```

Remove car resource <br />
Request: `DELETE /pa165/rest/car/remove/{id}` <br />

Uprate car resource <br />
Request: `PUT /pa165/rest/car/update/` <br />
Request body:
```
{
    "id": "1",
    "brand": "BMW",
    "model": "330d",
    "seats": 5,
    "evidenceNumber": "2B38206", 
    "fuelType": "diesel", 
    "fuelConsumption": 6.7, 
    "homeLocation": "Brno", 
    "currentLocation": "Brno"
}
```


### Reservation resources collection

Return reservations collection <br />
Request: `GET /pa165/rest/reservation/getAll` <br />

Return reservation resource <br />
Request: `GET /pa165/rest/reservation/getById?id={id}` <br />

Create new reservation resource <br />
Request: `POST /pa165/rest/reservation/create/` <br />
Request body:
```
{
	"employee": { EmployeeDTO },
	"car": { CarDTO },
	"startDate": "2017-01-01",
	"endDate": "2017-01-02",
	"distance": 120,
	"purpose": "Business meeting"
}
```

Remove reservation resource <br />
Request: `DELETE /pa165/rest/reservation/remove/{id}` <br />

Uprate reservation resource <br />
Request: `PUT /pa165/rest/reservation/update/` <br />
```
{
	"id": 1,
	"employee": { EmployeeDTO },
	"car": { CarDTO },
	"startDate": "2017-01-01",
	"endDate": "2017-01-02",
	"distance": 120,
	"purpose": "Business meeting"
}
```