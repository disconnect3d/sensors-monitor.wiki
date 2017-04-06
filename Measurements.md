# **/sensors/{id}/measurements**

API endpoint to manage measurements taken by a single sensor.

Available oprations:

- GET
- POST
- DELETE

----------

## **GET /sensors/{id}/measurements**
Returns a list of measurements taken by a sensor with ID = {id}.

### Resource URL
http://*host_address*/sensors/{id}/measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of sensor to take measurements from

### Example Request
GET http://*host_address*/sensors/1/measurements

### Example Response

```json
[
	{
		"id": 1,
		"value": 0.87,
		"measurement_time": "1.1.2017 00:01",
		"upload_time": "1.1.2017 01:00"
	},
	{
		"id": 2,
		"value": 0.83,
		"measurement_time": "1.1.2017 00:02",
		"upload_time": "1.1.2017 01:00"
	}
]
```

----------

## **POST /sensors/{id}/measurements**
Add new measurement to sensor with ID = {id}. Secured with token.

### Resource URL
http://*host_address*/sensors/{id}/measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of changed host
- **measurement_time**: date and time of measurement
- **token**: UUID token; must match given sensor's token

### Example Request
POST http://*host_address*/sensors/1/measurements
```json
{
	"value": 0.92,
	"measurement_time": "1.1.2017 01:01",
	"token": "<uuid token>"
}
```

### Example Response

```json
{
	"id": 3,
	"value": 0.92,
	"measurement_time": "1.1.2017 01:01",
	"upload_time": "1.1.2017 01:02"
}
```

----------

## **DELETE /sensors/{id}/measurements**
Remove all measurements of the sensor with ID = {id}. Secured with token.

### Resource URL
http://*host_address*/sensors/{id}/measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of changed host
- **token**: UUID token; must match given sensor's token


### Example Request
DELETE http://*host_address*/sensors/1/measurements
```json
{
	"token": "<uuid_token>"
}
```

### Example Response

```
204 No Content
```


