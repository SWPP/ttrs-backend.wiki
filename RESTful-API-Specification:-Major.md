Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
name | The name of the major
college | The college which the major belongs to
department | The department which the major belongs to

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/majors/
```
## Permissions
**Authenticated** user only

## GET
Returns a list of all majors

### Request & Response Example
**Success**
```json
GET /ttrs/majors/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 54,
        "college": 26,
        "name": "연합전공 정보문화학",
        "department": 103
    },
    {
        "id": 55,
        "college": 26,
        "name": "외교학전공",
        "department": 105
    },
    {
        "id": 56,
        "college": 27,
        "name": "연합전공 벤처경영학",
        "department": 106
    },
    ...
]
```

-------------------------------------------------------------------------------------------------------------------
# Instance Resource

```
/ttrs/majors/<int:major_id>/
```

## Permissions
**Authenticated** user only

## GET
Returns the major

### Request & Response Example
**Success**
```json
GET /ttrs/majors/78/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 78,
    "college": 28,
    "name": "연합전공 계산과학",
    "department": 111
}
```
