# **GET /sensors/**
Returns list of registered sensors.

## Resource URL
http://*host_address*/sensors/

## Resource Information
- **Response formats**: 	JSON
- **Requires authentication?** 	No

## Parameters
None

## Example Request
GET http://*host_address*/sensors/

## Example Response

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