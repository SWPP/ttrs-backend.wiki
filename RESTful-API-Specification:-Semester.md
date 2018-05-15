Property | Description | Note
----------- | -------------- | ------------------------------
year | The year of lectures
semester | The semester of lectures

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/semesters/
```
## Permissions
**Allow Any** user

## GET
Returns a list of year, semester pairs

### Request & Response Example
**Success**
```json
GET /ttrs/semesters/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "year": 2017,
        "semester": "1학기"
    },
    {
        "year": 2017,
        "semester": "여름학기"
    },
    {
        "year": 2017,
        "semester": "2학기"
    },
    {
        "year": 2017,
        "semester": "겨울학기"
    },
    {
        "year": 2018,
        "semester": "1학기"
    },
    {
        "year": 2018,
        "semester": "여름학기"
    }
]
```
