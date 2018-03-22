Type | Endpoint | User
-----|----------|-----
GET  | [/api/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-) | Public
POST | [/api/login/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#post-login) | Public
GET  | [/api/vehicle/:regnumber/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-vehicleregnumber) | Public
GET  | [/api/admin/appointments/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-adminappointments) | Administrator
GET  | [/api/admin/appointment/:id/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-adminappointmentid) | Administrator
POST | [/api/admin/appointment/:id/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#post-adminappointmentid) | Administrator
DELETE | [/api/admin/appointment/:id/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#delete-adminappointmentid) | Administrator
POST | [/api/admin/new/appointment/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#post-adminnewappointment) | Administrator
POST | [/api/admin/new/mechanic/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#post-adminnewmechanic) | Administrator
GET | [/api/mechanic/appointments/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-mechanicappointments) | Mechanic
GET | [/api/mechanic/test/:regnumber/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#get-mechanictestregnumber) | Mechanic
POST | [/api/mechanic/test/:regnumber/](https://github.com/chinatsu/nct-backend/wiki/Endpoints#post-mechanictestregnumber) | Mechanic


# Public endpoints

## [GET] /api/

:warning: This endpoint changes depending on your user type.

> Fetches an array of available endpoints.

This endpoint lists all the endpoints currently available to the user. 
The expected behaviour is that the response changes depending on whether the user is logged in or not,
as well as what kind of user they are logged in as.

### Example

#### Unauthenticated

```
{
  "available_endpoints": [
    {
      "desc": "Fetches an array of available endpoints", 
      "method": "GET", 
      "uri": "/api/"
    }, 
    {
      "desc": "Sets a cookie to authenticate the user as logged in", 
      "method": "POST", 
      "uri": "/api/login/"
    }, 
    {
      "desc": "Fetches information about the vehicle with the specified regnumber", 
      "method": "GET", 
      "uri": "/api/vehicle/:regnumber/"
    }
  ], 
  "docs": "https://github.com/eazye-dit/nct-backend/wiki/Endpoints", 
  "status": 200
}
```

#### Administrator

```json
{
  "available_endpoints": [
    {
      "desc": "Fetches an array of available endpoints", 
      "method": "GET", 
      "uri": "/api/"
    }, 
    {
      "desc": "Sets a cookie to authenticate the user as logged in", 
      "method": "POST", 
      "uri": "/api/login/"
    }, 
    {
      "desc": "Fetches information about the vehicle with the specified regnumber", 
      "method": "GET", 
      "uri": "/api/vehicle/:regnumber/"
    }, 
    {
      "desc": "Logs the user out", 
      "method": "GET", 
      "uri": "/logout/"
    }, 
    {
      "desc": "Returns an array of appointments, sorted by date, from the current date", 
      "method": "GET", 
      "uri": "/api/admin/appointments/"
    }, 
    {
      "desc": "Returns the appointment with the associated ID", 
      "method": "GET", 
      "uri": "/api/admin/appointment/:id/"
    }, 
    {
      "desc": "Makes changes to the appointment with the associated ID", 
      "method": "POST", 
      "uri": "/api/admin/appointment/:id/"
    }, 
    {
      "desc": "Deletes the appointment with the associated ID", 
      "method": "DELETE", 
      "uri": "/api/admin/appointment/:id/"
    }, 
    {
      "desc": "Adds an appointment to the database", 
      "method": "POST", 
      "uri": "/api/admin/new/appointment/"
    }, 
    {
      "desc": "Adds a mechanic to the database", 
      "method": "POST", 
      "uri": "/api/admin/new/mechanic/"
    }
  ], 
  "docs": "https://github.com/eazye-dit/nct-backend/wiki/Endpoints", 
  "status": 200
}
```

#### Mechanic

```json
{
  "available_endpoints": [
    {
      "desc": "Fetches an array of available endpoints", 
      "method": "GET", 
      "uri": "/api/"
    }, 
    {
      "desc": "Sets a cookie to authenticate the user as logged in", 
      "method": "POST", 
      "uri": "/api/login/"
    }, 
    {
      "desc": "Fetches information about the vehicle with the specified regnumber", 
      "method": "GET", 
      "uri": "/api/vehicle/:regnumber/"
    }, 
    {
      "desc": "Logs the user out", 
      "method": "GET", 
      "uri": "/logout/"
    }, 
    {
      "desc": "Fetches an array of appointments assigned to the currently logged in mechanic, sorted by date, from the current date.", 
      "method": "GET", 
      "uri": "/api/mechanic/appointments/"
    }, 
    {
      "desc": "Returns a JSON object with the appropriate tests for the vehicle with the specified regnumber.", 
      "method": "GET", 
      "uri": "/api/mechanic/test/:regnumber/"
    }, 
    {
      "desc": "Puts a finished test to the server to store.", 
      "method": "POST", 
      "uri": "/api/mechanic/test/:regnumber/"
    }
  ], 
  "docs": "https://github.com/eazye-dit/nct-backend/wiki/Endpoints", 
  "status": 200
}
```

## [POST] /api/login/

> Sets a cookie to authenticate the user as logged in.

```
POST payload fields

  username:   string
  password:   string
```

## [GET] /api/vehicle/:regnumber/

:warning: This endpoint changes depending on your user type.

> Fetches information about the vehicle with the specified `regnumber`.

### Example

> GET /api/vehicle/10D5454/

#### Public

```json
{
  "status": 200,
  "vehicle": {
    "registration": "10D5454",
    "make": "FIAT",
    "model": "GRANDE PUNTO",
    "year": 2010,
    "colour": "WHITE",
  }
}
```

### Administrator

**TODO:** Either provide the exact same output as one does with the public, or add more fields.

```json
{
  "status": 200,
  "vehicle": {
    "owner": "Lastname",
    "registration": "10D5454",
    "make": "FIAT",
    "model": "GRANDE PUNTO",
    "year": 2010,
    "colour": "WHITE",
  }
}
```

#### Mechanic

The mechanic's output provides all information about the vehicle.

**TODO:** Add more fields

**Note:**  `low_rpm` and `diesel_turbo` should probably be in another JSON object, to gather all the "weird" attributes cars can have.

```json

{
  "status": 200,
  "vehicle": {
    "owner": "Lastname",
    "vin": "LJCPCBLCX11000237",
    "registration": "10D5454",
    "make": "FIAT",
    "model": "GRANDE PUNTO",
    "year": 2010,
    "colour": "WHITE",
    "fuel_type": "DIESEL",
    "engine_size": 1248,
    "low_rpm": false,  
    "diesel_turbo": false
  }
}
```

# Admin endpoints

## [GET] /api/admin/appointments/

> Returns an array of appointments, sorted by date, from the current date.

```
Request params

  date:     string
            the starting date, formatted YYYY-MM-DD, e.g. 2018-03-12, defaults to current date if omitted
  ahead:    integer
            the number of days ahead of `date` to return, defaults to 5 if omitted
  mechanic: integer
            a mechanic's ID. If set, only appointments assigned to that mechanic is returned
```

### Example

> GET /admin/appointments/?date=2018-03-12&ahead=3&mechanic=3

```
TODO: Provide return value from example
```

## [GET] /api/admin/appointment/:id/

> Returns the appointment with the associated ID.

### Example

> GET /api/admin/appointment/4/

```
TODO: Provide return value from example
```


## [POST] /api/admin/appointment/:id/

> Makes changes to the appointment with the associated ID.

### Example

> POST /api/admin/appointment/4/

```
TODO: Create request params
```

## [DELETE] /api/admin/appointment/:id/

> Deletes the appointment with the associated ID.

### Example

> DELETE /api/admin/appointment/4/

```
Returns HTTP code 202 on success 
Returns HTTP code 404 if the ID is not present
```

## [POST] /api/admin/new/appointment/

> Adds an appointment to the database

```
Request params

  reg_number: string (required)
              The vehicle's registration number
  date:       string (required)
              The date for the appointment, formatted YYYY-MM-DD, e.g. 2018-03-12
  time:       string (required)
              The time for the appointment, formatted HH:MM, e.g. 12:00.
  timezone:   string
              The timezone used for the time field. 
              The name must be according to the [tz database](https://www.iana.org/time-zones), 
              e.g. Europe/Dublin. Europe/Dublin will be used if omitted.

TODO: Other fields are required here, owner name/contact info might be grabbed from the vehicle registry?
```

### Example

> POST /api/admin/new/appointment?reg_number=135-D-11341&date=2018-05-17&time=14:30

```
TODO: Provide example response from example
```


## [POST] /api/admin/new/mechanic/

> Adds a mechanic to the database

```
TODO: Add parameters and example
```

## [GET] /api/mechanic/appointments/

> Fetches an array of appointments assigned to the currently logged in mechanic, sorted by date, from the current date.

```
Request params

  date:     string
            the starting date, formatted YYYY-MM-DD, e.g. 2018-0312, defaults to current date if omitted
  ahead:    integer
            the number of days ahead of `date` to return, defaults to 5 if omitted
```

### Example

> GET /api/mechanic/appointments/?date=2018-0312&ahead=3

```
TODO: Provide return value from example
```

## [GET] /api/mechanic/test/:regnumber/

> Returns a JSON object with the appropriate tests for the vehicle with the specified `regnumber`.

### Example

> GET /api/mechanic/test/10D5454/

```
TODO: Provide return value from example.
For instance, a diesel car might have different tests than a petrol or an electric car.
```

## [POST] /api/mechanic/test/:regnumber/

> Puts a finished test to the server to store.

### Example

> POST /api/mechanic/test/10D5454/

```
POST payload

TODO: Provide an example payload
```