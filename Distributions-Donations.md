# GET These Distributions which was assigned the provided User(Manager)
`GET /api/v1/managers/distributions/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

In response you will get following objects:

```json
{
    "count": 1,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 3,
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
            "sender": "test",
            "receiver": "test",
            "distributed_at": "2020-07-16",
            "status": "ready_to_sent",
            "created_at": "2020-07-16T14:46:24.045287Z",
            "delivered_at": "2020-07-16"
        }
    ]
}
```

# To create distribution you should do following operation
`POST /api/v1/managers/distributions/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

**Body:**

```json
{
   "donation_id": 1,
   "hospital_id": 1,
   "sender": "string",
   "receiver": "string",
   "distributed_at": "YYYY-MM-DD",
   "delivered_at": "YYYY-MM-DD",
   "status": "ready_to_sent"
}
```

**Notes:**

## Before creating distribution you should create donation and donation details, this endpoints was described below.
## And `status` field should be like this:

|Value to send | Value to show|
|-------------|-----------------|
|`ready_to_sent` | `Подготовлено`|
|`sent` | `Отправлено`|
|`delivered` | `Доставлено`|

If success you will get following json response:

```json
{
    "id": 5,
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
    "sender": "string",
    "receiver": "string",
    "distributed_at": "2020-08-30",
    "status": "ready_to_sent",
    "created_at": "2020-07-18T18:57:10.086622Z",
    "delivered_at": "2020-08-30"
}
```

