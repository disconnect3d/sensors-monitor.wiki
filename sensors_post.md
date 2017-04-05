# **POST /sensors/**
Register a sensor.

## Resource URL
http://*host_address*/sensors/

## Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

## Parameters

- **hostname**: host name
- **kind**: type of sensor


## Example Request
POST http://*host_address*/sensors/
```json
{
	"hostname": "hostname",
	"kind": "CPU"
}
```

## Example Response

```json
{
	"id": 1,
	"hostname": "hostname",
	"kind": "CPU",
	"registered": "1.1.2017",
	"api_token": "<uuid token>"
}
```
