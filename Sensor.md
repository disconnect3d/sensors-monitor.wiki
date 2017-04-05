# **/sensors/{id}**

API endpoint to manage a single sensor.

Available oprations:

- GET
- PUT
- DELETE

----------

## **GET /sensors/{id}**
Returns a registered sensor with given id.

### Resource URL
http://*host_address*/sensors/{id}

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of a sensor to retrieve

### Example Request
GET http://*host_address*/sensors/1

### Example Response

```json
{
	"id": 1,
	"hostname": "hostname",
	"kind": "CPU",
	"registered": "1.1.2017"
}
```

----------

## **PUT /sensors/{id}**
Edit a sensor -- e.g. change its hostname. Returns full object just like POST. Error when ID in request body does not equal {id}.

### Resource URL
http://*host_address*/sensors/{id}

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of changed host


### Example Request
PUT http://*host_address*/sensors/1
```json
{
	"id": 1,
	"hostname": "new_hostname",
	"kind": "CPU"
}
```

### Example Response

```json
{
	"id": 1,
	"hostname": "new_hostname",
	"kind": "CPU",
	"registered": "1.1.2017",
	"api_token": "<uuid token>"
}
```

----------

## **DELETE /sensors/{id}**
Unregister a sensor. 

### Resource URL
http://*host_address*/sensors/{id}

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of changed host
- **delete**: boolean *true*/*false* -- states if all measurements taken by this sensor should also be deleted


### Example Request
DELETE http://*host_address*/sensors/1
```json
{
	"delete": true
}
```

### Example Response

```
204 No Content
```

