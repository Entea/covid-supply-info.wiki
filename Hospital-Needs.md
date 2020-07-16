# GET Hospital Needs
`GET /api/v1/hospital_needs/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|


```json
{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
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
            "created_at": "2020-07-16T16:50:08.321308Z"
        },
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
        },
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
                "id": 2,
                "name": "test",
                "full_location": {
                    "lat": 42.8689414,
                    "lng": 74.5875663
                },
                "code": "123",
                "search_locality_id": 1,
                "search_district_id": 1,
                "search_region_id": 1,
                "indicator": 27.27
            },
            "reserve_amount": 3,
            "request_amount": 8,
            "created_at": "2020-07-16T02:55:23.082431Z"
        }
    ]
}

```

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

# Need Type Creation
`POST /api/v1/need_types/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|


**Body:**

if user has selected measure from list you should send following DTO with `measure_id`:

```json
{
	"name": "test need tye",
	"measure_id": 1
}
```

if user has not selected measure from list you should send following DTO:

```json
{
	"name": "test need tye",
	"measure_id": null
}
```

**Note: If you have noticed, `measure_id` is required field**

if success:

```json
{
    "id": 4,
    "name": "test need tye",
    "measure": null
}
```

# GET Measures
`GET /api/v1/measures/` 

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
            "name": "test"
        },
        {
            "id": 2,
            "name": "test"
        }
    ]
}

```

# Create Measure
`POST /api/v1/measures/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

**Body:**

```json
{
  "name": "Test measure"
}

```


if success:

```json
{
   "id": 1,
   "name": "Test measure"
}

```