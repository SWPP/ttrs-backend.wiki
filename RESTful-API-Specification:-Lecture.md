Property | Description | Note
----------- | -------------- | ------------------------------
id | The default Django unique identifier
course | The course of the lecture
year | The year of the lecture
semester | The semester of the lecture | One of '1학기', '여름학기', '2학기', '겨울학기'
number | The unique identifier among the lectures of the semester | Represented in plain text
instructor | The name of the instructor of the lecture
note | The note text of the lecture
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
        "course": {
            "id": 1,
            "code": "031.001",
            "name": "글쓰기의 기초",
            "type": "교양",
            "field": "학문의 기초-사고와 표현",
            "grade": 1,
            "credit": 3,
            "college": 1,
            "department": 1,
            "major": null
        },
        "time_slots": [
            {
                "id": 1,
                "classroom": {
                    "id": 1,
                    "building": "001",
                    "room_no": "102"
                },
                "day_of_week": "월",
                "start_time": "15:00",
                "end_time": "17:50"
            },
            {
                "id": 2,
                "classroom": {
                    "id": 1,
                    "building": "001",
                    "room_no": "102"
                },
                "day_of_week": "수",
                "start_time": "15:00",
                "end_time": "17:50"
            },
            {
                "id": 3,
                "classroom": {
                    "id": 1,
                    "building": "001",
                    "room_no": "102"
                },
                "day_of_week": "금",
                "start_time": "15:00",
                "end_time": "17:50"
            }
        ],
        "year": 2018,
        "semester": "여름학기",
        "number": "001",
        "instructor": "",
        "note": ""
    },
    {
        "id": 2,
        "course": {
            "id": 1,
            "code": "031.001",
            "name": "글쓰기의 기초",
            "type": "교양",
            "field": "학문의 기초-사고와 표현",
            "grade": 1,
            "credit": 3,
            "college": 1,
            "department": 1,
            "major": null
        },
        "time_slots": [
            {
                "id": 4,
                "classroom": {
                    "id": 2,
                    "building": "001",
                    "room_no": "210"
                },
                "day_of_week": "월",
                "start_time": "09:00",
                "end_time": "11:50"
            },
            {
                "id": 5,
                "classroom": {
                    "id": 2,
                    "building": "001",
                    "room_no": "210"
                },
                "day_of_week": "수",
                "start_time": "09:00",
                "end_time": "11:50"
            },
            {
                "id": 6,
                "classroom": {
                    "id": 2,
                    "building": "001",
                    "room_no": "210"
                },
                "day_of_week": "금",
                "start_time": "09:00",
                "end_time": "11:50"
            }
        ],
        "year": 2018,
        "semester": "여름학기",
        "number": "002",
        "instructor": "",
        "note": ""
    },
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
        "id": 3219,
        "course": {
            "id": 169,
            "code": "3346.403",
            "name": "면역학",
            "type": "전선",
            "field": "",
            "grade": 4,
            "credit": 3,
            "college": 3,
            "department": 14,
            "major": null
        },
        "time_slots": [
            {
                "id": 5335,
                "classroom": {
                    "id": 502,
                    "building": "086",
                    "room_no": "103"
                },
                "day_of_week": "목",
                "start_time": "09:30",
                "end_time": "10:45"
            },
            {
                "id": 5336,
                "classroom": {
                    "id": 502,
                    "building": "086",
                    "room_no": "103"
                },
                "day_of_week": "목",
                "start_time": "11:00",
                "end_time": "12:15"
            }
        ],
        "year": 2018,
        "semester": "1학기",
        "number": "100",
        "instructor": "한승현",
        "note": "자연대 생명과학부 학생 수강 불가"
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
        "id": 2584,
        "course": {
            "id": 1052,
            "code": "M1320.000600",
            "name": "법과 민주주의",
            "type": "전선",
            "field": "",
            "grade": 3,
            "credit": 3,
            "college": 6,
            "department": 22,
            "major": null
        },
        "time_slots": [
            {
                "id": 4462,
                "classroom": {
                    "id": 239,
                    "building": "016",
                    "room_no": "111"
                },
                "day_of_week": "수",
                "start_time": "14:00",
                "end_time": "16:50"
            }
        ],
        "year": 2018,
        "semester": "1학기",
        "number": "001",
        "instructor": "송지우",
        "note": "초안지 관련 공지는 정치학전공 홈페이지를 통해 확인할 것"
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
# Detail Resource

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
    "course": {
        "id": 1463,
        "code": "212.469",
        "name": "경제학연습 1",
        "type": "전선",
        "field": "",
        "grade": 3,
        "credit": 3,
        "college": 6,
        "department": 23,
        "major": null
    },
    "time_slots": [
        {
            "id": 5150,
            "classroom": {
                "id": 109,
                "building": "083",
                "room_no": "401"
            },
            "day_of_week": "화",
            "start_time": "14:00",
            "end_time": "15:15"
        },
        {
            "id": 5151,
            "classroom": {
                "id": 109,
                "building": "083",
                "room_no": "401"
            },
            "day_of_week": "목",
            "start_time": "14:00",
            "end_time": "15:15"
        }
    ],
    "year": 2018,
    "semester": "1학기",
    "number": "003",
    "instructor": "이정민",
    "note": "®타과생수강불허(자유전공(경제학주전공)예외)"
}
```
