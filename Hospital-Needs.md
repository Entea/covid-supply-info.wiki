# Hospital need creation
`POST /api/v1/hospital_needs/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|


**Body:**

```json
{
	"hospital_id": 1,
	"need_type_id": 1,
	"reserve_amount": 123,
	"request_amount": 321,
	"request_amount_month": 2
}
```

**if success:**

```json
{
    "need_type": {
        "id": 1,
        "name": "test",
        "measure": {
            "id": 1,
            "name": "test"
        }
    },
    "hospital": {
        "id": 1,
        "name": "Test hospital",
        "full_location": {
            "lat": 42.8689621,
            "lng": 74.5875711
        },
        "code": "123123",
        "search_locality_id": 1,
        "search_district_id": 1,
        "search_region_id": 1,
        "indicator": 27.7
    },
    "reserve_amount": 123,
    "request_amount": 321,
    "created_at": "2020-07-16T16:50:21.383437Z"
}
```

# GET Need Types
`GET /api/v1/need_types/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|


```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "test",
            "measure": {
                "id": 1,
                "name": "test"
            }
        },
        {
            "id": 1,
            "name": "test",
            "measure": null
        }
    ]
}

```

