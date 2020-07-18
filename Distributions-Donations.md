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


# To create donation you should do following operation
`POST /api/v1/managers/donations/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

**Body:**

```json
{
   "donator_type": "PERSONAL",
   "donator_name": "Aibek Raiymbekov",
   "total_price": null,
   "description": "description"
}
```

**Notes:**

## `donator_type` field should be like this:

|Value to send | Value to show|
|-------------|-----------------|
|`ORGANIZATION` | `ORGANIZATION`|
|`PERSONAL` | `PERSONAL`|
|`DONOR` | `DONOR`|
|`GOVERNMENT` | `GOVERNMENT`|

If success you will get following json response:

```json
{
    "id": 3,
    "donator_name": "Aibek Raiymbekov",
    "donator_type": "PERSONAL",
    "total_price": null,
    "total_donation": null,
    "description": "description",
    "created_at": "2020-07-18T19:02:32.482395Z",
    "details": []
}
```


# GET These Donations which was created or modified by provided User(Manager)
`GET /api/v1/managers/donations/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

In response you will get following objects:

```json
{
    "count": 3,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 1,
            "donator_name": "test",
            "donator_type": "ORGANIZATION",
            "total_price": null,
            "total_donation": null,
            "description": "test",
            "created_at": "2020-04-05T23:11:00Z",
            "details": []
        },
        {
            "id": 3,
            "donator_name": "Aibek Raiymbekov",
            "donator_type": "PERSONAL",
            "total_price": null,
            "total_donation": null,
            "description": "description",
            "created_at": "2020-07-18T19:02:32.482395Z",
            "details": []
        },
        {
            "id": 4,
            "donator_name": "Aibek Raiymbekov",
            "donator_type": "PERSONAL",
            "total_price": "123.00",
            "total_donation": 123,
            "description": "description",
            "created_at": "2020-07-18T19:04:42.974458Z",
            "details": []
        }
    ]
}
```

# To create donation detail you should do following operation
`POST /api/v1/donation-details/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

**Body:**

```json
{
   "need_type_id": 1,
   "amount": 12,
   "donation_id": 1,
   "total_cost": 123
}
```

**Notes:**

### Before creating you should get id one of need_types object: 

If success you will get following json response:

```json
{
    "id": 1,
    "amount": 12,
    "need_type": {
        "id": 1,
        "name": "test",
        "measure": {
            "id": 1,
            "name": "test"
        }
    },
    "total_cost": "123.00"
}
```

