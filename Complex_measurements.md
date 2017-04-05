# **/sensors/{sensor_id}/complex-measurements**

API endpoint to manage complex (aggregated and/or filtered) measurements taken by a single sensor. Only for logged users.

Available oprations:

- GET
- POST
- PUT
- DELETE

----------

## **GET /sensors/{sensor_id}/complex-measurements**
Returns a list of complex measurements for a sensor with ID = {sensor_id}. Does not contain the measurement data.

### Resource URL
http://*host_address*/sensors/{sensor_id}/complex-measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	Yes

### Parameters

- **sensor_id**: ID of sensor to take measurements from

### Example Request
GET http://*host_address*/sensors/1/complex-measurements

### Example Response

```json
[
	{
		"id": 1,
		"name": "CPU on 1st January",
		"begin": "1.1.2017 00:00",
		"end": "1.1.2017 23:59",
		"frequency": "60"
	}
]
```

----------

## **POST /sensors/{sensor_id}/complex-measurements**
Add new complex measurement to sensor with ID = {sensor_id}. After creation, the server processes the data.

### Resource URL
http://*host_address*/sensors/{sebsor_id}/complex-measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	Yes

### Parameters

- **sensor_id**: ID of the sensor to collect measurements from
- **name**: custom name of the measurement
- **begin**: beginning of the time window
- **end**: end of the time window
- **frequency**: frequency of data calculation

### Example Request
POST http://*host_address*/sensors/1/complex-measurements
```json
{
	"name": "CPU on 1st January",
	"begin": "1.1.2017 00:00",
	"end": "1.1.2017 23:59",
	"frequency": "60"
}
```

### Example Response

```json
{
	"id": 1,
	"name": "CPU on 1st January",
	"begin": "1.1.2017 00:00",
	"end": "1.1.2017 23:59",
	"frequency": "60"
}
```

----------

## **PUT /sensors/{sensor_id}/complex-measurements**
Allows to change a complex measurement to sensor with ID = {sensor_id}. After the update, the server processes the data.

### Resource URL
http://*host_address*/sensors/{sensor_id}/complex-measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	Yes

### Parameters

- **sensor_id**: ID of the sensor to collect measurements from
- **id**: ID of updated measurement
- **name**: custom name of the measurement
- **begin**: beginning of the time window
- **end**: end of the time window
- **frequency**: frequency of data calculation

### Example Request
PUT http://*host_address*/sensors/1/complex-measurements
```json
{
	"id": 1,
	"name": "CPU on 2nd January",
	"begin": "2.1.2017 00:00",
	"end": "2.1.2017 23:59",
	"frequency": "60"
}
```

### Example Response

```json
{
	"id": 1,
	"name": "CPU on 2nd January",
	"begin": "2.1.2017 00:00",
	"end": "2.1.2017 23:59",
	"frequency": "60"
}
```

----------

## **DELETE /sensors/{sensor_id}/complex-measurements**
Remove given measurement from the sensor with ID = {sensor_id}. 

### Resource URL
http://*host_address*/sensors/{sensor_id}/complex-measurements

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	Yes

### Parameters

- **sensor_id**: ID of host
- **id**: ID of measurement to delete


### Example Request
DELETE http://*host_address*/sensors/1/complex-measurements
```json
{
	"id": 1
}
```

### Example Response

```
204 No Content
```



