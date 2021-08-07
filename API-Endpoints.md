**GET** `/api/v1/terms`

Response:
```yaml
{
  "objects": [
    <term object 1>,
    <term object 2>,
    ...,
    <term object n>
  ]
}
```

---

**GET** `/api/v1/courses/`

**Query Parameters**\
`term`: Term ID (e.g. 1770) to get courses for

Response:

```yaml
{
  "objects": [
    <course object 1>,
    <course object 2>,
    ...,
    <course object n>
  ]
}
```

Example: `/api/v1/courses/?term=1770`

---

**GET** `/api/v1/gen-schedules/`

**Query Parameters**\
`term`: Term ID (e.g. 1770) to get courses for\
`courses`: Array of course IDs\
`prefs`: Array indicating the desired preferences for schedule ranking.

The preferences array takes the following form:\
index `0`: Evening classes considered (1) or not (0)\
index `1`: Online classes considered (1) or not (0)\
index `2`: Preferred start time for classes, e.g. `10:00 AM`\
index `3`: Preferred hours of class before a break, e.g. `2`\
index `4`: Number of schedules to display, e.g. `30`

Response:

```yaml
{
  "objects": {
    "aliases": {
      alias_key_1: [
        [
          <class id>,
          <class component>
        ],
        <alias tuple 2>,
        ...,
        <alias tuple n>
      ]
      <alias 2>,
      ...,
      <alias n>
    }
    "schedules": [
      [
        <class object>,
        <class object>,
        ...,
        <class object>
      ],
      <schedule array 2>,
      ...,
      <schedule array n>
    ]
  }
}
```

Example: `/api/v1/gen-schedules/?term=1770&courses=[011487,106431,096650]&prefs=[1,1,10:00%20AM,2,30]`

*Please note that the way that aliasing information is provided will be changed in the future.*
