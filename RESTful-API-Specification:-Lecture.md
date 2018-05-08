Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
year | The year of the lecture
semester | The semester of the lecture | One of '1학기', '여름학기', '2학기', '겨울학기'
number | The unique identifier among the lectures of the semester
instructor | The name of the instructor of the lecture
note | The note text of the lecture
course | The course of the lecture
time_slots | The time slots which the classes of the lecture take | Can be an empty list

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/ttrs/lectures/
```
## Permissions
**Authenticated** user only

## GET
Returns a list of lectures

### Request & Response Example
**Success** with no params
```json
GET /ttrs/lectures/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 1,
        "year": 2018,
        "semester": "1학기",
        "number": "001",
        "instructor": "강정호",
        "note": "",
        "course": 1,
        "time_slots": [
            1
        ]
    },
    {
        "id": 2,
        "year": 2018,
        "semester": "1학기",
        "number": "001",
        "instructor": "김승근",
        "note": "®",
        "course": 2,
        "time_slots": []
    },
    ...
]
```

**Success** with a param
```json
GET /ttrs/lectures/?number=100
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 594,
        "year": 2018,
        "semester": "1학기",
        "number": "100",
        "instructor": "한승현",
        "note": "자연대 생명과학부 학생 수강 불가",
        "course": 490,
        "time_slots": [
            818,
            819
        ]
    }
]
```

**Success** with multiple params
```json
GET /ttrs/lectures/?year=2018&instructor__contains=지우&note__startswith=초안지
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

[
    {
        "id": 22,
        "year": 2018,
        "semester": "1학기",
        "number": "001",
        "instructor": "송지우",
        "note": "초안지 관련 공지는 정치학전공 홈페이지를 통해 확인할 것",
        "course": 22,
        "time_slots": [
            28
        ]
    },
    {
        "id": 3091,
        "year": 2018,
        "semester": "1학기",
        "number": "001",
        "instructor": "송지우",
        "note": "초안지 관련 공지는 정치학전공 홈페이지를 통해 확인할 것",
        "course": 22,
        "time_slots": [
            4609
        ]
    }
]
```

**Error**: Invalid params
```json
GET /ttrs/lectures/?year=ef&instructor__asdf=가나다라&note__starts_with=@
```
```json
HTTP 400 Bad Request
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "instructor__asdf=가나다라": [
        "Unsupported lookup 'asdf' for CharField or join on the field not permitted."
    ],
    "year=ef": [
        "invalid literal for int() with base 10: 'ef'"
    ],
    "note__starts_with=@": [
        "Unsupported lookup 'starts_with' for TextField or join on the field not permitted."
    ]
}
```

-------------------------------------------------------------------------------------------------------------------
# Instance Resource

```
/ttrs/lectures/<int:lecture_id>/
```

## Permissions
**Authenticated** user only

## GET
Returns the lecture

### Request & Response Example
**Success**
```json
GET /ttrs/lectures/3091/
```
```json
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": 3091,
    "year": 2018,
    "semester": "1학기",
    "number": "001",
    "instructor": "송지우",
    "note": "초안지 관련 공지는 정치학전공 홈페이지를 통해 확인할 것",
    "course": 22,
    "time_slots": [
        4609
    ]
}
```
