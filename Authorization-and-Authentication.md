1. Authorization

```
curl -i -X POST \
        -H "Content-Type: application/json" \
        -d '{"username": "", "password": ""}' https://antivirus.el.kg/api/v1/auth/login/
```


2. Get Hospitals managed by User

```
curl -XGET -H "Authorization: Token ${token}" \
           -H "Content-Type: application/json" https://antivirus.el.kg/api/v1/managers/hospitals/
```

# Logout
`POST /api/v1/logout/` 

**Headers:**

|Name | Value|
|-------------|-----------------|
|`content-type` | `application/json`|
|`Authorization` | `Token {token}`|

if success:

```json
{
   "message": "Successfully logged out"
}

```