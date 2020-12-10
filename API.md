The application provides a read-only RESTful api for accessing COVID data.  The structure of the api is described below

## `/api/v1`

### `GET /api/v1`, `GET /api/v1/latest`

Returns the latest data entry

Example:
```json

{
  "date": "2020-12-10",
  "dateFriendly": "December 10th, 2020",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": {
    "cases": 36,
    "hospitalization": 0
  },
  "facultyStaff": {
    "cases": 6,
    "hospitalization": 0
  }
}
```

### `GET /api/v1/cases`

Returns the number of active cases for a given date range.  Defaults to the latest record.  Ranges may be selected with `from` and `to` parameters, which are inclusive and accept dates in `yyyymmdd` format.  Sort by using `sort` by either `ascending` or `descending`.

Example:
```json
{
  "date": "2020-12-10",
  "dateFriendly": "December 10th, 2020",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": 36,
  "facultyStaff": 6
}
```

### `GET /api/v1/hospitalization`

Returns the number of hospitalized patients for a given date range.  Defaults to the latest record.  Ranges may be selected with `from` and `to` parameters, which are inclusive and accept dates in `yyyymmdd` format.  Sort by using `sort` by either `ascending` or `descending`.

Example:
```json
{
  "date": "2020-12-10",
  "dateFriendly": "December 10th, 2020",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": 0,
  "facultyStaff": 0
}
```

### `GET /api/v1/entries`
Returns a complete entry for a particular date range.  Defaults to the latest record.  Ranges may be selected with `from` and `to` parameters, which are inclusive and accept dates in `yyyymmdd` format.  Sort by using `sort` by either `ascending` or `descending`.

Example:
```json

{
  "date": "2020-12-10",
  "dateFriendly": "December 10th, 2020",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": {
    "cases": 36,
    "hospitalization": 0
  },
  "facultyStaff": {
    "cases": 6,
    "hospitalization": 0
  }
}
```

### `GET /api/v1/entries/:date`

Returns a complete entry for a particular date.  Date should be formatted as `yyyymmdd`.  For example, `GET /api/v1/entries/20201210`.

Example:
```json

{
  "date": "2020-12-10",
  "dateFriendly": "December 10th, 2020",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": {
    "cases": 36,
    "hospitalization": 0
  },
  "facultyStaff": {
    "cases": 6,
    "hospitalization": 0
  }
}
```