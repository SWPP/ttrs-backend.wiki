**Table View** provide a shortcut tool to delete all instances for all existing models.

----------------------------------------------------------------------------------------------------------------
# List Resource
```
/manager/tables/
```
## Permissions
**Authenticated Admin** user only

## GET
Returns a list of all tables(models) with the number of instances of each model.

### Response Example
**Success**
```json
HTTP 200 OK
[
    {
        "table_name": "Student",
        "count": 0
    },
    {
        "table_name": "Course",
        "count": 213
    },
    {
        "table_name": "Lecture",
        "count": 552
    },
    {
        "table_name": "Evaluation",
        "count": 0
    },
    {
        "table_name": "TimeTable",
        "count": 0
    },
    {
        "table_name": "TimeSlot",
        "count": 744
    },
    {
        "table_name": "Classroom",
        "count": 133
    },
    {
        "table_name": "College",
        "count": 14
    },
    {
        "table_name": "Department",
        "count": 53
    },
    {
        "table_name": "Major",
        "count": 25
    },
    {
        "table_name": "Crawler",
        "count": 7
    }
]
```

## POST
Delete all instances for each given table and returns new(updated) statuses.

**Note**: Be careful for the cascading deletions.

### Params
Param | Description | Required | Note
-- | -- | -- | --
tables | Names of tables of which you want to delete all instances | O | Can be null or empty list, but it will be meaningless request.

### Request & Response Example
**Success**
```json
{
    "tables": [
        "Lecture"
    ]
}
```
```json
HTTP 200 OK
[
    {
        "table_name": "Student",
        "count": 0
    },
    {
        "table_name": "Course",
        "count": 213
    },
    {
        "table_name": "Lecture",
        "count": 0
    },
    {
        "table_name": "Evaluation",
        "count": 0
    },
    {
        "table_name": "TimeTable",
        "count": 0
    },
    {
        "table_name": "TimeSlot",
        "count": 744
    },
    {
        "table_name": "Classroom",
        "count": 133
    },
    {
        "table_name": "College",
        "count": 14
    },
    {
        "table_name": "Department",
        "count": 53
    },
    {
        "table_name": "Major",
        "count": 25
    },
    {
        "table_name": "Crawler",
        "count": 7
    }
]
```
