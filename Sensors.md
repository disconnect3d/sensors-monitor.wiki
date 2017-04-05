# **/sensors/**

API endpoint to manage the collection of sensors.

Available oprations:

- GET
- POST
- PUT

----------

## **GET /sensors/**
Returns list of registered sensors.

### Resource URL
http://*host_address*/sensors/

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters
None

### Example Request
GET http://*host_address*/sensors/

### Example Response

```json
[
	{
		"id": 1,
		"hostname": "hostname",
		"kind": "CPU",
		"registered": "1.1.2017"
	},
	{
		"id": 2,
		"hostname": "hostname",
		"kind": "MEM",
		"registered": "1.1.2017"
	}
]
```

----------

## **POST /sensors/**
Register a sensor.

### Resource URL
http://*host_address*/sensors/

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **hostname**: host name
- **kind**: type of sensor


### Example Request
POST http://*host_address*/sensors/
```json
{
	"hostname": "hostname",
	"kind": "CPU"
}
```

### Example Response

```json
{
	"id": 1,
	"hostname": "hostname",
	"kind": "CPU",
	"registered": "1.1.2017",
	"api_token": "<uuid token>"
}
```

----------

## **PUT /sensors/**
Edit a sensor -- e.g. change its hostname. Creates a new sensor if it does not exist. Returns full object just like POST.

### Resource URL
http://*host_address*/sensors/

### Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

### Parameters

- **id**: ID of changed host
- **hostname**: host name
- **kind**: type of sensor


### Example Request
PUT http://*host_address*/sensors/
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
