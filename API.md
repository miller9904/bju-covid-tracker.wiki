The application provides a read-only RESTful api for accessing COVID data.  The structure of the api is described below

## `/api`

### `GET /api`, `GET /api/latest`

Returns the latest data entry

Response:
```json

{
  "date": "2020-12-10",
  "retrieved": "2020-12-12 12:42:05 PM",
  "students": {
    "active": 36,
    "hospitalization": 0
  },
  "facultyStaff": {
    "active": 6,
    "hospitalization": 0
  }
}
```